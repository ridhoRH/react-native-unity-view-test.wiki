## React Native App
[I followed the instruction on React Native website for the basic setup](https://reactnative.dev/docs/environment-setup)

### Android Setup (on Windows)

1. Installed Node, Python2, JDK8

2. Installed Android Studio (latest version)

3. Installed the following components in Android Studio:
     * Android SDK
     * Android SDK Platform
     * Performance (Intel ® HAXM) (See here for AMD)
     * Android Virtual Device

4. Select the "SDK Platforms" tab from within the SDK Manager, then check the box next to "Show Package Details" in the bottom right corner. 
     * Install Android SDK Platform 28 
     * Install Intel x86 Atom_64 System Image or Google APIs Intel x86 Atom System Image

5. Important to make sure the correct SDKs are set up and pointed to. Select the "SDK Tools" tab and check the box next to "Show Package Details" here as well. Look for and expand the "Android SDK Build-Tools" entry, then make sure that 28.0.3 is selected.

6. Create a new ANDROID_HOME user variable (in Environment Variables) that points to the path to your Android SDK.

7. Add platform-tools (found inside the Android SDK folder) to Path (in Environment Variables)

### Creating a new application

1. React Native has a built-in command line interface, which you can use to generate a new project. You can access it without installing anything globally using npx, which ships with Node.js

     * (to create a new project)
       `npx react-native init`

2. At this point I plugged my phone in and checked that Android Studio is detecting it. Ran the React Native app to see if it was working.

     * (to start the server)
       `npx react-native start`

     * (to run on android device)
       `npx react-native run-android`

[Found more details for running React Native on a test device](https://reactnative.dev/docs/running-on-device)

### Installing react-native-unity-view

[Followed instructions on the github readme to get unity view working in React Native](https://github.com/asmadsen/react-native-unity-view)

1. Installed yarn to get the github project

`yarn add @asmadsen/react-native-unity-view`

2. Created a new unity folder to house the UnityProject
```.
├── android
├── ios
├── unity
│   └── <Your Unity Project>    // Example: UnityProject
├── node_modules
├── package.json
└── README.md
```

3. Copied Build.cs and XCodePostBuild.cs from react-native-unity-view and placed them in unity/<Your Unity Project>/Assets/Scripts/Editor/

4. Player Settings setup in Unity:
 * **Android**
     * Scripting Backend: IL2CPP
     * Api Compatibility .Net 4.x
     * Target Architectures: ARMv7 / ARM64
     * Auto Graphics API: false
     * Graphics APIs: OpenGLES3, OpenGLES2

 * **iOS**
     * Auto Graphics API: true

5. In _C:\Projects\React\react-native-unity-view-test\ReactNativeTest\android\build.gradle_
Had to set the minimum SDK to 19 to match that of Unity (will this have consequences down the line?)

6. Export the Unity Project using `ReactNative => Export Android`

7. Replaced the App.js script with the following to get UnityView to run
```
import React from 'react';
import {
  SafeAreaView,
  StyleSheet,
  View,
  Text,
} from 'react-native';

import {Colors} from 'react-native/Libraries/NewAppScreen';
import {UnityView} from '@asmadsen/react-native-unity-view';


export default class App extends React.Component<Props, State>{
  render() {
    return (
      <View>      
        <Text style={styles.sectionTitle}>
          Welcome to React Native!
        </Text>
        <UnityView style={styles.container}/>
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    height: '100%',
  },
  sectionTitle: {
    fontSize: 24,
    fontWeight: '600',
    color: Colors.black,
  },
});
```
* **If changes are made in Unity, I had to delete the UnityExport folder and export again using `ReactNative => Export Android`.** 
* **If changes are made in App.js, rebuild the app using `npm react-native run-android`**