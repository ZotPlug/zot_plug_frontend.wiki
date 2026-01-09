## Getting Started

### Prerequisites

In order to run the project, you will need to have Node.js and npm installed.

* [Node.js](https://nodejs.org/) (v22.20.0+)
* [npm](https://www.npmjs.com/)  (10.9.3+)

### Installation

Setting up the project is a two step process because our frontend has both a Next.js website and an Expo mobile app.

#### Setting up Web

Navigate to the appropriate directory and install the `npm` packages.

```bash
cd web
npm install
```

#### Setting up Mobile

At this point in time, we have only tested the physical app on Android for development purposes, but our codebase is designed to be cross-platform and IOS development could be carried out via the iOS simulator.

1. Simulator approach:
    - [Android SDK Setup Guide](https://docs.expo.dev/workflow/android-studio-emulator/)
    - [iOS Simulator Setup Guide](https://docs.expo.dev/workflow/ios-simulator/)

2. Physical approach (only supported for Android):
    - Since we switched away from Expo Go, see Setting Up Local Android Debugging.

After installing the tools, copy over the `.env` file in the `./mobile` directory.

```bash
# Open .env and change it to your local IP
API_URL=http://YOUR_LOCAL_IP:4000
```

Finally, install the `npm` packages while still in the `./mobile` directory and pre-build our custom expo binary.

```bash
cd mobile
npm install
npx expo prebuild
```

Note: The first time you run `npx expo prebuild`, the next subsequent call of `npm run android` or `npm run ios` will trigger the compilation of the new binary files. This can take anywhere between 5-25 minutes, but all subsequent starts will be relatively quick.

See Common Errors below if you experience any issues in this step.

#### Setting Up Local Android Debugging

There are two options for local android debugging: the first involves a USB cable, and the second is wireless over `adb`

##### USB Cable

1. Start by enabling Developer Options: Settings -> About Phone -> Tap "Build Number" 7 times.
2. Then setup USB Debugging: Settings -> Developer Options -> USB Debugging
3. Connect phone via USB
4. Run `npx expo run:android` to install the app on your local device.

#### Wireless ADB

Note that this approach requires Android 11+, and for both the phone and the computer to be on the same Wi-Fi.

1. Enable Developer Options as described above.
2. Then setup Wireless Debugging: Settings -> Developer Options -> Wireless debugging
    - Pair the device via `adb pair <phone-ip>:<port>`.
    - Connect to it with `adb connect <phone-ip>:<port>`.
3. Run `npx expo run:android` to install the app on your local device.

### Development Workflow

Here's the general development process once the tools are installed:

1. Launch the backend:
    - Start the backend server by following the steps in our [Platform Development Workflow](https://github.com/ZotPlug/zot_plug_platform).

2. Launch the web or mobile environment:
    ```bash
    # Web Dev
    cd web
    npm run dev

    # Mobile dev
    cd mobile
    # Emulator approach
    npm run android # or: npm run ios
    # Local approach
    adb connect <phone-ip>:<port>
    npx expo run:android
    ```

### Common Errors

#### Mismatch Worklets Error
<img width="430" height="600" alt="image" src="https://github.com/user-attachments/assets/45efacb7-b6b4-4f63-93f5-8729c3482c92" />

If you encounter an issue where there's a mismatch between the JavaScript part and the native part of Worklets, that may be because you updated `node_modules` by adding new packages without rebuilding the native binaries. This can be fixed by running the following:
```bash
rm -rf node_modules
npm install
npx expo prebuild
```

#### NPM @types/react@<Version #> Error
If you run into an issue while running `npm install` due to conflicts between `@types/react@19.1` and `@types/react@19.2`, try running `npm install -D @types/react@^19.2.0` first. After that, `npm install` should work.

#### Windows Max File Length Issue
When running `npm run android` on Windows, you may experience an issue where the Expo cmake build tools complain about one of the files exceeding the 260 character limit. [Somebody posted a workaround here](https://github.com/expo/expo/issues/36274).

> I successfully fixed this issue on Windows by replacing the outdated ninja executable in the Android SDK. Here's what worked for me:
> 
> Steps:
> 
> 1. Download the latest ninja build (v1.12.1 or higher) from https://github.com/ninja-build/ninja/releases
> 2. Locate your Android SDK's cmake directory:
> 
> ```
> C:\Users\<YourUsername>\AppData\Local\Android\Sdk\cmake\3.22.1\bin\
> ```
> 
> 3. Backup and replace the old ninja.exe:
> 
> ```
> # Backup the old ninja.exe (optional)
> Copy-Item "C:\Users\<YourUsername>\AppData\Local\Android\Sdk\cmake\3.22.1\bin\ninja.exe" -Destination "C:\Users\<YourUsername>\AppData\Local\Android\Sdk\cmake\3.22.1\bin\ninja.exe.backup"
> 
> # Replace with the new ninja.exe you downloaded
> Copy-Item "path\to\downloaded\ninja.exe" -Destination "C:\Users\<YourUsername>\AppData\Local\Android\Sdk\cmake\3.22.1\bin\ninja.exe" -Force
> ```
> 
> 4. Enable Windows long paths (if not already enabled):
> 
> Run PowerShell as Administrator:
> 
> ```
> New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
> ```
> 
> Or via Registry Editor: Set `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled` to 1
> 
> 5. Clean and rebuild:
> 
> ```
> cd android
> ./gradlew clean
> cd ..
> npx expo run:android
> ```
> 
> The ninja v1.10.x bundled with Android SDK's cmake 3.22.1 doesn't properly handle Windows long paths. Ninja v1.12.1+ includes fixes for path length issues on Windows, which is essential for React Native projects with deeply nested node_modules structures.
> 
> Note: This is a permanent fix - you only need to replace ninja.exe once, and it will work for all your projects using that Android SDK installation.
> 
> Tested with:
> 
> Expo SDK 54 React Native 0.81.5 Windows 11 Node.js v22.14.0

**Note: If you have an issue running `./gradlew clean` because "the files are currently in use", try running `./gradlew --stop` first to halt the Gradlew daemon, and then run `./gradlew clean` again.**

