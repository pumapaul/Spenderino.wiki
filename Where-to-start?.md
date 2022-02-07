You have checked out the code and don't know where to start? 

While we heavily use Kotlin Multiplatform Mobile (KMM), the entry points for both apps lie in their respective native codebases and don't differ from any other native app.

### iOS

We use the standard SwiftUI app initialization method. `SpenderinoApp.swift` contains the `SpenderinoApp` `struct`. 

In its body we initialize the `AppViewModel` (which is a class coming from KMM) and hand it over to the `MainScreen`. 

From here on out, basically everything that happens is decided in the `shared` KMM codebase, starting from the `AppViewModel`. The iOS code is SwiftUI code only, i.e. the single responsibility it has is how the state that's coming in from the `shared` layer gets displayed. This extends even towards navigation state.

### Android

For Android, the starting point is unsurprisingly the `MainActivity` where we instantiate and hold the `AppViewModel`. This `AppViewModel` holds a `TabViewModel` instance which gets handed to the `MainScreen`.

From here on out, everything is dependant on the `shared` ViewModel classes. The Jetpack Compose codebase only reacts to the `shared` layer, same as in iOS.

### Tabs and more

Both apps start with a classic iOS style tab view (with the underlying `TabViewModel`). 

Each of the tabs contains a navigation stack with its corresponding root ViewModel being a field of the `TabViewModel`.

From here on out, everything depends on a ViewModel's route: 

* When you're in the preferences tab and the `PreferencesScreen` is showing, that means that `tabViewModel.preferencesViewModel.route` is `null`.
* When you're in the preferences tab and the `AccountScreen` is showing, then `preferencesViewModel.route` is set to `PreferencesRoute.Account` with the `AccountViewModel` as its field.
* When an alert is showing, the `route` of your current Screen's `XViewModel` instance was set to `XRoute.Alert` with the alert's `AlertViewModel` as its field

This simple concept applies to the whole app. Therefore you can just look at a `ViewModel` file, find out what other ViewModels it can route to and navigate the whole app's code like a user would navigate the app!

Next up: the model layer


