# AppiumAutomation-iOS-Android
# Digital Automation Mobile Framework

## Overview

The **Digital Automation Mobile Framework** enables the execution of mobile automation tests across real devices, emulators.
It is designed for flexibility, supporting customizable configurations for multiple devices & test groups.
---

---

## 🔧 Prerequisites

Before executing the test scripts, ensure your local environment meets the following requirements:

### ☕ Java

- **Java 17 is required**
- Ensure `JAVA_HOME` points to Java 17.

### 📱 Appium

- **Appium 2.x must be installed and configured**
- Appium drivers for Android and iOS must be installed.
- The Appium server should be running with necessary plugins and dependencies.

> ✅ Proper Appium setup is mandatory for executing tests on simulators/emulators.

## 🚀 Importing the Project into IntelliJ

To begin working with the framework, follow these steps to import the project into IntelliJ:

### 🔗 Repository URL
https://github.com/SumitMishra2711/AppiumAutomation-iOS-Android

### 🛠️ Import Steps

1. Open **IntelliJ IDEA**.
2. Click **"Get from Version Control"**.
3. Paste the repo URL:
   https://github.com/SumitMishra2711/AppiumAutomation-iOS-Android


4. Choose a directory and click **Clone**.
5. On prompt, select **"Open as Project"**.
6. IntelliJ should detect it as a **Maven Project**.
7. If not automatically done, go to:
- **File > Project Structure > Project SDK** and set to **Java 17**.
- Use **View > Tool Windows > Maven** → Click **Reload Project** to resolve dependencies.

---

# 📂 App Under Test (AUT) Configuration

The mobile app to be tested must be placed in the following structured paths, based on platform and environment:

| Platform | Example Path                          |
| -------- | ------------------------------------- |
| Android  | `src/test/resources/Apps/android/qa2` |
| iOS      | `src/test/resources/Apps/iOS/qa2`     |

   * Replace qa2 with qa, prod, etc., as needed.
   * App filename and capability reference should align with what your framework expects.

# 📄 Data Dependency

   * Each feature file uses a corresponding YML file for scenario-level test data.
   * The YML filename must match the feature filename exactly.

**Example:
For sign_in.feature, use:**
`/src/test/resources/testdata/sign_in.yml`

## 🏁 Feature Execution Rule

**⚠️ Mandatory Tag**
To execute any scenario in a feature file, the tag `@start_scenarios `is required.

Without this tag, test scenarios will be skipped even if other tags like @smoke or @P1 are present.

Example:

`@start_scenarios @smoke
 Scenario: Validate login screen
 Given ...`

## 📊 Reporting

This framework supports Allure and ExtentReports for test result reporting.

## 📁 Report Output Paths

**Allure Results** → `/output/allure-results`

**Extent Reports** → `/output/report`

After test execution, open these folders to view generated reports.
Use the allure serve command to launch the Allure dashboard locally.


# 📌 Notes

Make sure IntelliJ recognizes this as a Maven project.

Reload Maven projects after any dependency or plugin changes.

Tests can run locally, on simulators/emulators, or cloud devices via LambdaTest.

Tag-based and feature-specific executions are fully supported.

### 🤝 Contributions

Feel free to open issues or submit pull requests. We welcome improvements and additional features.

## 📞 Support
For help with setup, contact on given email **"mishrasumit1107@gmail.com"**.

---

## Root Directory
```
EMUM-UMADesign-Auto[Digital Automation Mobile]/
├── .idea/
├── java/
│   └── com/
│       └── albertsons/
│           ├── mobile/
│           │   ├── MobileRunner.java
│           │   ├── TestNGGenerator.java
│           │   └── TestRunner.java
│           └── rest/
├── output/
│   ├── allure-results/
│   └── report/
├── Session_Files/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/albertsons/
│   │           ├── appium/
│   │           ├── cache/
│   │           ├── core/
│   │           ├── entities/
│   │           ├── enums/
│   │           ├── handlers/
│   │           ├── helpers/
│   │           ├── listener/
│   │           ├── manager/
│   │           ├── models/
│   │           ├── services/
│   │           └── util/
│   └── test/
│   │  └── java/
│   │       └── com/albertsons/
│   │         ├── CharlesLibrary/
│   │         ├── helpers/
│   │         ├── managers/
│   │         ├── mobile/
│   │         ├── pageelements/
│   │         ├── pages/
│   │         ├── rest/
│   │         └── steps/
│   └── resources/
│   	├── AcupickConfig/
│  		├── Apps/
│   	│	├── android/
│       │   │     └── qa2
│       │   │     │   └── androidapplicatio.apk
│       │   │     └── prod
│       │   ├── iOS/
│       │   │     └── qa2
│       │   │     │   └── iOSapplication.ipa
│       │   │     └── prod
│   	├── CommonConfig/
│  		├── data/
│  		│   		└── LoginFeature.yml
│   	├── Mobile.Login/
│   	│   		└── LoginFeature.feature
│   	├── MobileDevices/
│   	│   		├── emulator.properties
│   	│   		└── simulator.properties
│   	├── Payloads/
│   	├── TestData/
│   	├── allure.properties
│   	├── cucumber.properties
│   	├── extent.properties
│   	├── extent-config.xml
│   	├── logback.xml
│   	└── pdf-config.yaml
├── status/
├── target/
├── test-output/
├── .gitignore
├── automation.log
├── com.xk72.charles.config
├── cucumber-reporting.properties
├── Jenkinsfile
└── pom.xml

---

## 📱 Real Device Setup Guide

### 🤖 Android Real Device Setup

#### Step 1 — Enable Developer Mode
1. Go to **Settings** on the Android device.
2. Tap **About Phone** (or **About Device**).
3. Find **Build Number** and tap it **7 times** rapidly.
4. You will see a message: _"You are now a developer!"_
5. Go back to **Settings** → **Developer Options** is now visible.

#### Step 2 — Enable USB Debugging
1. Open **Settings** → **Developer Options**.
2. Toggle **USB Debugging** to **ON**.
3. Connect the device to your Mac via USB cable.
4. On the device, tap **Allow** when prompted _"Allow USB debugging?"_.
5. Check **Always allow from this computer** and tap **OK**.

#### Step 3 — Verify Device is Detected
Run the following command in terminal:
```bash
adb devices
```
You should see your device listed as `device` (not `unauthorized`).

#### Step 4 — Configure Device Properties File
Create or update `src/test/resources/MobileDevices/androidrealdevice.properties`:
```properties
udid=<device-udid-from-adb-devices>
platformname=Android
platformversion=<android-version e.g. 14>
devicename=<device-name>
appium:automationName=UiAutomator2
safewaydevice=local
```

#### Step 5 — Install Appium UIAutomator2 Driver
```bash
appium driver install uiautomator2
```

---

### 🍎 iOS Real Device Setup

#### Step 1 — Enable Developer Mode (iOS 16+)
1. Go to **Settings** → **Privacy & Security**.
2. Scroll down and tap **Developer Mode**.
3. Toggle **Developer Mode** to **ON**.
4. Tap **Restart** when prompted.
5. After restart, tap **Turn On** to confirm.

> On iOS 15 and below, Developer Mode is enabled automatically once the device is trusted.

#### Step 2 — Trust the Mac on the Device
1. Connect the iOS device to your Mac via USB.
2. On the device, tap **Trust** when prompted _"Trust This Computer?"_.
3. Enter your device passcode to confirm.

#### Step 3 — Verify Device is Detected
```bash
idevice_id -l
```
or
```bash
xcrun xctrace list devices
```
Your device UDID should appear in the list.

#### Step 4 — Set Up Apple Developer Account & Provisioning Profile for WebDriverAgent (WDA)

Appium uses **WebDriverAgent (WDA)** to control iOS real devices. WDA must be signed with a valid Apple Developer account.

1. Open **Xcode** → **Preferences** → **Accounts**.
2. Click **+** and sign in with your **Apple ID** (free account is sufficient for local testing).
3. Navigate to the WDA project:
   ```
   ~/.appium/node_modules/appium-xcuitest-driver/node_modules/WebDriverAgent/WebDriverAgent.xcodeproj
   ```
4. Open the project in Xcode.
5. In the **Project Navigator**, select the **WebDriverAgentRunner** target.
6. Go to the **Signing & Capabilities** tab.
7. Check **Automatically manage signing**.
8. Under **Team**, select your Apple Developer team.
9. Change the **Bundle Identifier** to something unique, e.g.:
   ```
   com.<yourname>.WebDriverAgentRunner
   ```
10. Repeat steps 5–9 for the **WebDriverAgentLib** target.

#### Step 5 — Build & Install WDA on Device
In terminal, run:
```bash
xcodebuild -project ~/.appium/node_modules/appium-xcuitest-driver/node_modules/WebDriverAgent/WebDriverAgent.xcodeproj \
  -scheme WebDriverAgentRunner \
  -destination "id=<device-udid>" \
  -allowProvisioningUpdates \
  test
```
You should see `ServerURLHere->http://...` once WDA launches successfully.

#### Step 6 — Trust the Developer App on Device
1. Go to **Settings** → **General** → **VPN & Device Management**.
2. Under **Developer App**, tap your Apple ID.
3. Tap **Trust "<your Apple ID>"** and confirm.

#### Step 7 — Configure Device Properties File
Create or update `src/test/resources/MobileDevices/iosrealdevice.properties`:
```properties
udid=<device-udid>
applicationName=<device-udid>
devicename=<device-name>
platformname=iOS
platformversion=<ios-version e.g. 18.0>
safewaydevice=local
```

#### Step 8 — Install Appium XCUITest Driver
```bash
appium driver install xcuitest
```

#### Step 9 — Verify Appium Server Recognises the Device
Start Appium and confirm no capability errors:
```bash
appium
```

---

### ⚙️ How `-DmobileEnv=prod_real` Works (Framework Behaviour)

When `-DmobileEnv=prod_real` is passed, the framework **skips the `setApp` capability** for both iOS and Android.

This is handled in `DesiredCapabilityBuilder.java`:

```java
// iOS
//if (!env.equalsIgnoreCase("prod_real")) {
//    xcuiTestOptions.setApp(appPath);   // skipped for prod_real
//}

// Android
//if (!env.equalsIgnoreCase("prod_real")) {
//    uiAutomator2Options.setApp(appPath);   // skipped for prod_real
//}
```

**What this means:**
- No `.ipa` / `.apk` file is required in `src/test/resources/Apps/`.
- Appium connects to the **already-installed app** on the device using:
  - **iOS** → `bundleId` (e.g., `com.safeway.j4u`) defined in the banner config.
  - **Android** → `appPackage` + `appActivity` (e.g., `com.safeway.client.android.safeway`) defined in the banner config.
- The app must be installed manually from the **App Store** (iOS) or **Play Store** (Android) before running.
- Use this mode exclusively when testing against the **production build** of the app.

> ✅ For all other environments (`qa`, `qa2`, `prod`), the framework installs the app from the local path automatically.

---

## 🚀 Running Scripts on Real Devices

### ✅ Pre-Run Checklist

Before executing any test on a real device, verify every item below:

#### Android
| # | Check | How to Verify |
|---|-------|---------------|
| 1 | Developer Mode enabled | Settings → Developer Options is visible |
| 2 | USB Debugging enabled | Settings → Developer Options → USB Debugging = ON |
| 3 | Device connected & trusted | `adb devices` → shows `device` (not `unauthorized`) |
| 4 | Appium UIAutomator2 driver installed | `appium driver list --installed` |
| 5 | Appium server running | `appium` in a separate terminal, listening on port 4723 |
| 6 | `androidrealdevice.properties` configured | UDID, platform version, device name filled in |
| 7 | App installed (for `prod_real` env) | App visible and launchable on device from Play Store |

#### iOS
| # | Check | How to Verify |
|---|-------|---------------|
| 1 | Developer Mode enabled (iOS 16+) | Settings → Privacy & Security → Developer Mode = ON |
| 2 | Device trusted on Mac | No "Trust" prompt when plugging in USB |
| 3 | Device UDID detected | `xcrun xctrace list devices` or `idevice_id -l` |
| 4 | WDA signed & installed | WDA app visible under Settings → General → VPN & Device Management |
| 5 | Apple ID trusted on device | Settings → General → VPN & Device Management → Trust confirmed |
| 6 | Appium XCUITest driver installed | `appium driver list --installed` |
| 7 | Appium server running | `appium` in a separate terminal, listening on port 4723 |
| 8 | `iosrealdevice.properties` configured | UDID, platform version filled in |
| 9 | App installed (for `prod_real` env) | App visible and launchable on device from App Store / TestFlight |

---

### ▶️ Run Commands

#### Start Appium Server (required before every run)
Open a **separate terminal** and run:
```bash
appium --relaxed-security
```
Leave this terminal open during the entire test execution.

---

#### iOS Real Device - Test App (framework installs app automatically)
```bash
mvn test \
  -Dtest=MobileRunner \
  -Dbanner=safeway \
  -DmobileDevice=iosrealdevice \
  -DmobileEnv=prod \
  -Dcucumber.features="src/test/resources/Mobile/<feature-folder>/<feature-file>.feature"
```
> App `.ipa` must exist at `src/test/resources/Apps/iOS/<env>/`.

---

#### Android Real Device — Test App (framework installs app automatically)
```bash
mvn test \
  -Dtest=MobileRunner \
  -Dbanner=safeway \
  -DmobileDevice=androidrealdevice \
  -DmobileEnv=prod \
  -Dcucumber.features="src/test/resources/Mobile/<feature-folder>/<feature-file>.feature"
```
> App `.apk` must exist at `src/test/resources/Apps/android/<env>/`.


### 🔍 Common Issues & Fixes

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| `adb devices` shows `unauthorized` | USB Debugging not trusted | Reconnect USB, tap **Allow** on device |
| `xcodebuild failed with code 65` | WDA signing issue | Re-sign WDA in Xcode with valid Apple ID team, re-install on device |
| `driver is null` NPE in test | Appium session never started | Check Appium terminal for session errors; verify pre-run checklist |
| `Could not start new session` | WDA not installed or expired | Rebuild & reinstall WDA on device (Step 5 of iOS setup) |
| Device not in `xcrun` list | Cable / trust issue | Unplug, replug, tap Trust on device |
| App not launching on `prod_real` | App not installed | Install app from App Store / Play Store manually before run |
| `SessionNotCreatedException` | Platform version mismatch | Update `platformversion` in `.properties` file to match actual device OS version |

---
