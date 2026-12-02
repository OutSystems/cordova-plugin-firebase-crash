## [3.0.0-OS24]

### 2026-12-02

- fix(android): builds with Cordova and minifyEnabled true  (#47)


## [3.0.0-OS23]

### 2026-10-23

- fix(android): keep Firebase registrars from R8


## [3.0.0-OS22]

### 2026-10-01

- fix(android): Cordova Android 15 and MABS 13 compatibility (#45)


## [3.0.0-OS21]

### 2026-08-18

- fix(android): Capacitor and MABS forward-compatibility (#44)


## [3.0.0-OS20]

### 2026-08-07

- ci: use node 24 and update action versions (#43)


## [3.0.0-OS19]

### 2026-06-19

- ci: Trigger release on push to outsystems (#42)
- ci: Release and Changelog Automation (#41)


# Changelog (old)
=========

## 3.0.0-OS18

### 2026-05-27

- Fix: Android | Avoid overwriting other plugins' `ext.postBuildExtras` Gradle configuration (https://outsystemsrd.atlassian.net/browse/RMET-5211)

## 3.0.0-OS17

### 2026-04-28

- Feat: iOS | Support Swift Package Manager and Cordova iOS 8 (https://outsystemsrd.atlassian.net/browse/RMET-5139)

## 3.0.0-OS16

### 2026-02-05

- Fix: properly set FirebaseCrashlyticsCollectionEnabled for Cordova apps (https://outsystemsrd.atlassian.net/browse/RMET-4850)

## 3.0.0-OS15

### 2026-01-20

- Chore: remove unnecessary Firebase preferences on Android and iOS (https://outsystemsrd.atlassian.net/browse/RMET-4915).

## 3.0.0-OS14

### 2026-01-07

- Fix: Fix boolean value on build action (https://outsystemsrd.atlassian.net/browse/RMET-4670).

## 3.0.0-OS13

### 2025-07-08

- Fix: Enable Crashlytics for Andorid instead of Performance Collection (https://outsystemsrd.atlassian.net/browse/RMET-4310).

## 3.0.0-OS12

### 2025-05-05

- Feat: Support for Capacitor, including build actions (https://outsystemsrd.atlassian.net/browse/RMET-3644).
- Chore: Remove depenency on `cordova-outsystems-firebase-core` (https://outsystemsrd.atlassian.net/browse/RMET-3644).
- Chore: Android | Removes dependency to `cordova-support-android-plugin` (https://outsystemsrd.atlassian.net/browse/RMET-36434.


## 3.0.0-OS11

- Feat: Android | Update dependency to Firebase Crashlytics Android library (https://outsystemsrd.atlassian.net/browse/RMET-3608).

## 3.0.0-OS10

- Chore: Update `FirebaseCrashlytics` iOS pod to version `10.23.0`. This includes the Privacy Manifest (https://outsystemsrd.atlassian.net/browse/RMET-3274).

## [3.0.0-OS9]

## 2023-08-11
- Feat: update firebase core version (https://outsystemsrd.atlassian.net/browse/RMET-2451).

## [3.0.0-OS8]

## 2022-10-31
- Replaced jcenter with more up to date mavenCentral

### 2022-11-10
- Use fixed versions (https://outsystemsrd.atlassian.net/browse/RMET-2045).

## [3.0.0-OS7]

## 2022-07-14
- Remove dependency to Firebase Analytics  [RMET-1715](https://outsystemsrd.atlassian.net/browse/RMET-1717)

## [3.0.0-OS6]

## 2022-07-12
- Firebase Analytics dependency tag updated  [RMET-1715](https://outsystemsrd.atlassian.net/browse/RMET-1715)

## 2022-07-1
- Avoid crash with try catch [RMET-1538](https://outsystemsrd.atlassian.net/browse/RMET-1691)

## [3.0.0-OS5]
## 2022-05-16
- Updated dependency to analytics plugin [RMET-1538](https://outsystemsrd.atlassian.net/browse/RMET-1538)

## [3.0.0-OS4]
## 2022-05-10
- Updated dependency to analytics plugin [RMET-1547](https://outsystemsrd.atlassian.net/browse/RMET-1547)

## [3.0.0-OS3]
## 2022-04-19
- Hook to add google services dependency to build.gradle. [RMET-1497](https://outsystemsrd.atlassian.net/browse/RMET-1497)

## 2021-11-05
- New plugin release to include metadata tag setting compatibility with MABS versions

## [3.0.0-OS2]

## 2021-11-05
- New plugin release to include metadata tag setting compatibility with MABS versions

## 2021-08-24
- Updated Firebase plugin versions to 8.6.0 on iOS and 18.2.+ on Android [RMET-732](https://outsystemsrd.atlassian.net/browse/RMET-732)

## [3.0.0-OS1]

## 2021-07-22
- Updated dependency to analytcics plugin (since analytics changed to include the Firebase Core plugin) [RMET-904](https://outsystemsrd.atlassian.net/browse/RMET-904)

## 2021-07-13
- Migrating package upload to newer Saucelabs API [RMET-761](https://outsystemsrd.atlassian.net/browse/RMET-761)

## [3.0.0-OS]

## 2021-05-05
- Fix: Fixed plugin pipeline information in configurations.json (https://outsystemsrd.atlassian.net/browse/RMET-720)

## 2021-04-08
- Chore: raise version 3.0.0-OS
- Fix: Fixed Android MABS builds for Firebase Crashlytics being used with OneSignal (https://outsystemsrd.atlassian.net/browse/RMET-580)

## 2021-03-29
- Fix: Fixed hook unzipAndCopyConfigurations

## 2021-03-19
- Feature: Added method to crash app for both in Android and iOS. (https://outsystemsrd.atlassian.net/browse/RMET-434)

## 2021-03-18
- feature: added pipelines configuration (https://outsystemsrd.atlassian.net/browse/RMET-437)

## 2021-03-04
- Fix: Fixed MABS builds for both versions of MABS and Sample App connecting to Firebase Project. (https://outsystemsrd.atlassian.net/browse/RMET-456)
