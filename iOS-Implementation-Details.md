Due to KMM only being able to interact with Objective-C instead of directly with Swift, implementing the architecture and using ViewModel instances as state providing objects for SwiftUI Views was not straightforward. On this page you'll find explanations of problems that were encountered during the initial implementation as well their solutions.

## Using Kotlin's Flow in Swift

We use StateFlows as the standard observable class in Kotlin. StateFlows can be interacted with from within coroutines and map to the observable protocol Flow. Since our ViewModel classes expose their respective State and Route values via Flows it was necessary to be able to listen to a Flow in Swift.

Flow maps to Kotlinx_coroutines_coreStateFlow which is usable in Swift. While it is generally possible to collect the emitted values, you have to jump through some hoops. The more glaring issue is that Kotlinx_coroutines_coreStateFlow does not expose any information as to what type its contained elements are. Without exposed type information it would be necessary to unsafely cast the emitted element to a type that we think it may be. Also, without any generic type information we are not able to implement generic solutions that can use any Kotlinx_coroutines_coreStateFlow object and interact with it.

### The solution

First order of business was creating a wrapper class for Flow that exposes its generic type information to Objective-C (and by extension Swift):

    class CFlow<T>(private val origin: StateFlow<T>) : StateFlow<T> by origin {
        val currentValue: T
            get() = origin.value
    
        fun watchOnMain(block: (T) -> Unit): Closeable {
            val job = Job()
    
            onEach {
                block(it)
            }.launchIn(CoroutineScope(Dispatchers.Main + job))
    
            return object : Closeable {
                override fun close() {
                    job.cancel()
                }
            }
        }
    }

Since this class does not do anything other than explicitly exposing the generic type information of the underlying StateFlow, as well as offer a function that's callable from within Swift, where observers can provide a closure that gets called on the StateFlow's emission, we're unsure why Jetbrains didn't bridge StateFlow in this way by design. 

Our abstract base ViewModel class exposes CFlow instances for its state and route properties:

    abstract class ViewModel<Action, Route, State>(
        state: State,
        route: Route? = null,
    	// ...
    ) : ViewModeling<Action, Route, State>, KoinComponent {
        override val wrappedState: CFlow<State>
            get() = mutableState.wrap()
        override val wrappedRoute: CFlow<Route?>
            get() = mutableRoute.wrap()
    	// ...
        private val mutableState = MutableStateFlow(state)
        private val mutableRoute = MutableStateFlow(route)
    	// ...
    }



The next step was providing a function that takes a CFlow and turns it into a AnyPublisher. AnyPublisher is a struct defined in the Combine framework which contains Swift's modern functional reactive components:

    func flowAsPublisher<T>(_ flow: CFlow<T>) -> AnyPublisher<T, Never> {
        return Deferred<Publishers.HandleEvents<PassthroughSubject<T, Never>>> {
            let subject = PassthroughSubject<T, Never>()
            let closable = flow.watchOnMain { next in
                if let next = next {
                    subject.send(next)
                }
            }
            return subject.handleEvents(receiveCancel: {
                closable.close()
            })
        }.eraseToAnyPublisher()
    }

The function basically just creates a transparent Subject and uses the CFlow.watchOnMain function to register a closure that emits the CFlow elements onto the created Subject. No magic here, just a pretty straightforward transformation.

We can now use this AnyPublisher which retains the generic type information in our SwiftUI Views.

## ObservableObject

SwiftUI's Views work best with state that comes in the form of a  struct. Since structs are immutable value types, a View immediately gets rerendered on any change. If you want classes to be able to provide state, there needs to be a method for the class to let the View know that its underlying properties have changed. Since the reference to the class always stays the same when its properties change values, the View is obvlivious to the change.

Enter ObservableObject: When a class implements this protocol, it can be assigned as an @ObservedObject in a SwiftUI View. The View then listens to the object's objectWillChange publisher and rerenders accordingly.

Since our ViewModel objects are reference types, we need them to implement ObservableObject to be able to use them as state providers. The following ideas were used to try to accomplish this:

- Do it in Kotlin. 
Since Combine is a pure Swift framework, it's not included / usable in KMM. Without Combine, there's no ObservableObject to implement.
--> unviable
- Add an extension in Swift. 
To be able to implement the objectWillChange publisher correctly, we would need to listen to the ViewModel's wrappedState and wrappedRoute properties. To do this, we'd need to implement the initializer since that's the point of execution where we need to set things up. Since you can't re-implement the initializer in an extension , you would need to resort to method swizzling. (Opinion:) Method swizzling, while potent, is a bad idea and you should pretty much never use it if you can avoid it. And we were not yet desperate enough.
- Implement a Swift package that exposes an ObjC umbrella header that can be imported in the KMM codebase. This package would contain a base class (implementing ObservableObject) that could then be extended in Kotlin by the base ViewModel class. 
About a day or two were spent on this endeavour and we're pretty sure that this should actually work. For some reason or another it didn't however. Also, compiling a Swift library that gets used by the Kotlin code that is then compiled again to be used in Swift code seemed a bit excessive and added substancially to the project's already long build times. 
- Implement a wrapper around any ViewModel in Swift.
To not have to implement a wrapper around every single ViewModel implementation, this would have had to be a generic solution. Unfortunately due to the ObjC intermediary during compilation the base ViewModel class, as well as the ViewModeling interface do not expose the generic type information that is necessary to accomplish this. And we didn't want non-generic wrappers around every ViewModel instance.

At that point, it was seemed that making the ViewModel an ObservableObject was apparently a bad idea. After some more trial and error and with the help of the CFlow mentioned above, it was possible to create a View that takes a CFlow and creates an ObservableObject on the fly that it can then listen to:

    public struct StateObservingView<State: AnyObject, Content>: View where Content: View {
        @ObservedObject private var state: ObservableModel<State>
    
        private let content: (State) -> Content
    
        public init(state: CFlow<State>, @ViewBuilder content: @escaping (State) -> Content) {
            let statePublisher = flowAsPublisher(state)
            self.state = ObservableModel(
            	initial: state.currentValue!, 
            	publisher: statePublisher
            )
            self.content = content
        }
    
        public var body: some View {
            content(state.observed)
        }
    }
    
    private class ObservableModel<Observed>: ObservableObject {
        @Published var observed: Observed
    
        init(initial: Observed, publisher: AnyPublisher<Observed, Never>) {
            observed = initial
    
            publisher
                .compactMap { $0 }
                .receive(on: DispatchQueue.main)
                .assign(to: &$observed)
        }
    }

StateObservingView takes a CFlow, creates an ObservableModel which maps the CFlow to a @Published variable (which automatically calls objectWillChange on any emission) and uses it as state via @ObservedObject. It also takes a @ViewBuilder closure. This closure will be called with the emitted state on any new emission.

It can be used in this way:

    struct AccountScreen: View {
    	let viewModel: AccountViewModel
    	
    	var body: some View {
    	    StateObservingView(state: viewModel.wrappedState) { state in
    	        // state.type == AccountState 
    	        // do something dependant on state
            }
    	}
    }

Since CFlow preserves the generic type information, we can pipe this information to any caller of StateObservingView and therefore use the correct state type.

The same construct exists for routes - see ConfigureRouting. It was implemented separately because of two reasons. First, to be more explicit. We now use state and route in different closures which separates and reads nicely. The second and more important reason was that while route is optional, state is not. 
