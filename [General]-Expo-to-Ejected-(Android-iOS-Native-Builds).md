Note: A recent test upgrade to [Expo 37.0.0](https://github.com/expo/expo/blob/master/CHANGELOG.md) broke the current production build. Pinning to Expo 36 for now. - [@lfaivre](https://github.com/lfaivre)

# Initialize

The goal here is to ensure that the code you're working with is the most recent commit pushed to the master branch (production).

_Note: The remote URL (fetch) for `origin` should be [https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated.git](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated.git). This can be checked by running `git remote -v`._

````
cd Psyche-Cobalt-Mobile-App-Updated
git fetch origin
git checkout master
git reset --hard origin/master
git clean -dfx
yarn install
yarn start
````

Ensure that the application is working correctly. If there is any unexpected behavior, please submit an [issue](https://github.com/lfaivre/Psyche-Cobalt-Mobile-App-Updated/issues).

Note: Regarding Expo packages, there are some packages that will only work within the Expo CLI. The project may eject successfully with these packages installed and utilized in your code, but will break when trying to run natively. For instance, we're using the `ScreenOrientation` functionality from the `expo` package to simulate screen orientation locking within the CLI. This will need to be removed, and instances of it in the code, before the native version will run correctly.

# Eject

To start, check out a new git branch to keep track of all of your changes.

````
git checkout -b ejected-build
````

Run the eject command.

````
expo eject
````

Select/Enter the following:

`> Bare: I'd like a bare React Native project.`\
What should your app appear as on a user's home screen? (Psyche-Cobalt-Mobile-App-Updated) `Psyche`\
What should your Android Studio and Xcode projects be called? `Psyche`

You should get a `Ejected successfully!` message after completion.

_Note: This message is a known issue and will be fixed._

````
Warning: your app includes 1 package that requires additional setup. See the following URL for instructions.
Your app may not build/run until the additional setup for this package has been completed.

- react-native-webview: https://github.com/react-native-community/react-native-webview
````

# Run iOS

Below is more of a quick-start version for reference. Full details can be found on the [React Native website](https://facebook.github.io/react-native/docs/running-on-device).

Install CocoaPods

````
cd ios
pod install
````

Use Xcode to open up the `Psyche.xcworkspace` file located in `Psyche-Cobalt-Mobile-App-Updated/ios`.

The workspace will need to index files, wait until this is complete. Xcode will show Ready in the top bar.

On the left-hand side, click the `Psyche` project within the navigation pane and navigate to the Signing and Capabilities tab. Select a development team (you may need to create one).

Once the development team is set up, run `yarn ios` in your shell. The built application should run on an installed iOS simulator.

_Note: These messages are known issues and will be fixed._

````
error React Native CLI uses autolinking for native dependencies, but the following modules are linked manually:
  - react-native-gesture-handler (to unlink run: "react-native unlink react-native-gesture-handler")
  - react-native-reanimated (to unlink run: "react-native unlink react-native-reanimated")
  - react-native-screens (to unlink run: "react-native unlink react-native-screens")
This is likely happening when upgrading React Native from below 0.60 to 0.60 or above. Going forward, you can unlink this dependency via "react-native unlink <dependency>" and it will be included in your app automatically. If a library isn't compatible with autolinking, disregard this message and notify the library maintainers.
Read more about autolinking: https://github.com/react-native-community/cli/blob/master/docs/autolinking.md
````

````
error Could not find the following native modules: react-native-safe-area-context, react-native-webview. Did you forget to run "pod install" ?
````

# Install iOS Application on Phone (for Testing)

Below is more of a quick-start version for reference. Full details can be found on the [React Native website](https://facebook.github.io/react-native/docs/running-on-device).

Connect your iPhone to your development computer via USB.\
Choose the name of your iPhone as the build target.

On the menu bar of Xcode select Product > Scheme > Edit Scheme...\
Select Run. Change Build Configuration to Release. Close the menu.\
Run the target. It should build, install, and run the application on your phone.