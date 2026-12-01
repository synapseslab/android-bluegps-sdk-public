# Changelog: `android-bluegps-sdk`

## android-bluegps-sdk
### Version 6.4.2
**01/12/2026**

#### 🐛 Apps built with the SDK support devices with 16 KB memory pages
- `androidx.datastore` goes from 1.2.0 to 1.2.1. The native library of 1.2.0,
  `libdatastore_shared_counter.so`, has a RELRO segment that is not 16 KB aligned: APK Analyzer
  reported every app built with the SDK as "Does not support 16 KB devices", and devices with
  16 KB pages showed a compatibility warning at launch. Google Play requires 16 KB support for
  apps that target Android 15 or later.
- No change to the API or to the behaviour.

### Version 6.4.1
**18/11/2026**

#### 🐛 A login right after `initSDK` finds the configuration, and a resumed session keeps its login mode
- **`guestLogin()` right after `initSDK` no longer fails with "Set guest client secret".**
  `initSDK` saved the Keycloak parameters in the background, and the logins read them back from
  storage: a login called at once (a React Native bridge that initializes on first use, for one)
  found the previous parameters, or none on a fresh install, and returned `Resource.Error(400)`
  with a correct configuration. The second attempt worked. `initSDK` now waits for the write.
- **A guest session survives a restart.** `initSDK` overwrote the saved login mode with the
  configuration, so after a restart `refreshToken()` treated a guest session as a refresh-token
  one and ended it, and `logout()` tried a server logout instead of the local guest one. `initSDK`
  now keeps the login mode of the session still on disk: guest, or the `silentLogin()`
  credentials. The configuration still wins for everything else, `username`/`password` included
  when you set them in `KeyCloakParameters`.
- The auth code login clears the credentials of an earlier `silentLogin()`.
- `guestLogin()` marks the session as guest only when it succeeds.
- Each login saves its token and its login mode together, even if the caller is cancelled in
  between.

#### ⚠️ Behaviour change
- After a first `guestLogin()` that failed (no network, for example), calling `refreshToken()` no
  longer retries the guest login, it returns `Resource.Error(400)`. Call `guestLogin()` again.

### Version 6.4.0
**16/11/2026**

#### ✨ Background session: one notification, drawn by the app
`BlueGPSLib.instance.backgroundSession` keeps the app working in the background behind one ongoing
notification whose content is entirely the app's: `start(channel, initial, updates, render)` shows
it at once and redraws it at every value of `updates`. Advertising, beacon scanning and the
location modules run under it instead of showing one notification each. Same API as the iOS SDK.
See the documentation, §4.

- **New advertising API**: `startAdvertising()` (suspend, throws `AdvertisingException` with a
  code), `stopAdvertising()`, `advertising` as a `StateFlow`. No binding, no broadcast.
- **Logout stops everything**: every logout, the one after an expired session included, stops the
  session, advertising, beacon scanning and the location modules before clearing the credentials.
  Until now advertising and the location services kept running.
- **No visible notification, foreground only**: without `POST_NOTIFICATIONS` or after the user
  removes the notification, the work pauses in the background and resumes in the foreground.
- `androidx.core` is now an `api` dependency (`NotificationCompat.Builder` is in the public API);
  `androidx.lifecycle:lifecycle-process` and `androidx.startup` are new dependencies.

#### ⚠️ `BlueGPSAdvertisingService` is deprecated
- Removed in 7.0.0. It keeps its broadcast and texts and runs on the new engine, so existing
  integrations keep working. Two differences: a tag id that is not 12 hexadecimal digits now fails
  with the "TagId is null or not hexadecimal" error instead of advertising a zero address; without
  `POST_NOTIFICATIONS`, advertising pauses when the app goes to the background and starts again when
  it comes back, with no `STOPPED`/`STARTED` in between (6.3.7 stopped it for good when Android
  stopped the service).

#### 🐛 Foreground notifications no longer ring: new notification channels
The ongoing notifications of the advertising service and the beacon scan made a sound and vibrated
every time the service started, and the beacon scan one also showed a heads-up banner. They now use
`IMPORTANCE_LOW` channels and silent notifications.

- ⚠️ **Channel ids change.** Android does not let an app lower the importance of an existing
  channel, so each service has a new channel and the old one is deleted:

  | Service | Old channel | New channel |
  |---|---|---|
  | `BlueGPSAdvertisingService` | `bluegps_foreground_service` | `bluegps_adv_service` |
  | `BGPScanBeaconService` | `BGP_Scan_Service_Channel` | `bluegps_scan_service` |

  Settings a user changed on the old channels are lost. An app that posts its own notifications on
  an old id must move to its own channel.
- Channel names in the system settings are readable and translated.
- The beacon scan notification is translated: title and Stop action no longer appear in English
  only.

### Version 6.3.8
**13/11/2026**

#### 🐛 `BlueGPSMapView`: no white page while the map loads, dark mode applied from `initMap`
- The map stays invisible from `initMap()` until `INIT_SDK_COMPLETED`, then fades in. Shown anyway
  after 15 s if the init does not complete.
- The background behind the page follows `style.darkMode` or the device night mode (`#262626` /
  `#F7F7F7`). New `setLoadingBackgroundColor(color)` to override it.
- `style.darkMode = true` passed to `initMap()` is now applied before the map is shown.
  `setDarkMode()` after `INIT_SDK_COMPLETED` is no longer needed.

#### ⚠️ Behaviour change
- The loading animation of the map page is no longer visible: the view behind the map shows until
  it is ready. `hideUntilReady = false`, set before `initMap()`, keeps the previous behaviour.

### Version 6.3.7
**12/11/2026**

#### 🐛 Advertising service: the notification exists only while advertising runs
- The foreground notification appeared as soon as the app bound `BlueGPSAdvertisingService`,
  before any `startAdv` (for example on the login screen), and stayed after `stopAdv()` (for
  example after logout) and after a failed start. An app cannot remove the notification of an SDK
  foreground service.
- The notification now appears when advertising starts (`STARTED`) and goes away with `stopAdv()`,
  with the Stop action of the notification, and with an `ERROR` that leaves advertising off. A
  `startAdv` while advertising is running keeps it.
- A service the app is still bound to stays alive, without notification.

#### ⚠️ Behaviour change
- After `stopAdv()` the service is no longer a started service: a later `startAdv` called while the
  app is in background broadcasts `ServiceStatus.ERROR`. Call `startAdv` with the app in the
  foreground, as for the first start.

### Version 6.3.6
**12/11/2026**

#### 🐛 Advertising service: no silent failures, one `STOPPED` per stop, status sent to the app only
- Every failed `startAdv` now broadcasts `ServiceStatus.ERROR`: `BLUETOOTH_ADVERTISE` not granted,
  Bluetooth turned off while the configuration was being fetched, configuration request failed with
  an exception (no network, for example), BLE advertising not available, advertising payload not
  built. Before, these only wrote a log, and some left the service flagged as running.
- `stopAdv` without `BLUETOOTH_ADVERTISE` broadcasts `ERROR` instead of nothing.
- After a start the system refuses, the service is no longer flagged as running.
- The service no longer shows a Toast.

#### ⚠️ Behaviour change
- `STOPPED` arrives once per stop, and only if advertising was running. A `startAdv` while
  advertising is running restarts it without `STOPPED`: only `STARTED` or `ERROR` arrives.
- The status broadcast is sent to the app's own package only: other apps no longer receive the
  status, tag id and configuration. Register the receiver with
  `ContextCompat.registerReceiver(..., RECEIVER_NOT_EXPORTED)`; `LocalBroadcastManager` never
  received it.

### Version 6.3.5
**12/11/2026**

#### 🐛 The logins return an incomplete configuration instead of throwing it
- `guestLogin()`, `silentLogin()` and `refreshToken()` threw `IllegalArgumentException` or
  `NullPointerException` on an incomplete configuration, crashing an app that called them from a
  coroutine without `try/catch`. A missing setting is now `Resource.Error` with code `400` and the
  message the exception carried (`"Set guest client secret"`, `"Set guest client id"`,
  `"Set client id"`, `"Set token endpoint"`); no request is made.
- Called before `initSDK`, they return `Resource.Exception(IllegalStateException)`.
- Reached from `refreshToken()`, an incomplete configuration also ends the session, since it cannot
  be renewed. A direct `guestLogin()` / `silentLogin()` call leaves the current session alone.
- `getOrCreateConfiguration()`: a response without the advertising configuration returns
  `Resource.Exception` instead of throwing.

#### 📝 OkHttp 5.1 is a requirement
- The SDK calls `HttpLoggingInterceptor.redactQueryParams()`, which exists only from OkHttp 5: an
  app that forces `okhttp` / `logging-interceptor` 4.x crashes at `initSDK` with
  `NoSuchMethodError`.

### Version 6.3.4
**09/11/2026**

#### 🐛 Without `POST_NOTIFICATIONS`, advertising and beacon scanning run in the foreground only
- On Android 13+ with notifications denied, `BlueGPSAdvertisingService` and the beacon scanning
  service used to refuse to work at all, even with the app open. They now run without a
  notification: they work while the app is in the foreground and stop when Android stops them in
  background. With the permission granted nothing changes.
- Granting the permission later takes effect on the next `startAdv` / `startTrackingUserPosition`,
  without restarting the service.
- If Android refuses the start because the app is in background, `startAdv` broadcasts
  `ServiceStatus.ERROR` and `startTrackingUserPosition` calls `onError`, instead of crashing.
- The beacon scanning notification uses the SDK notification icon instead of the app launcher icon.

#### ⚠️ Behaviour change
- `PermissionHelper.hasTrackingPermissions()` no longer includes `POST_NOTIFICATIONS`. Use
  `PermissionHelper.hasNotificationPermission()` to know whether scanning will continue in
  background.

### Version 6.3.3
**06/11/2026**

#### 🔧 Compatibility
- Consumable from Kotlin 2.1 and `compileSdk` 36. 6.3.0–6.3.2 carried Kotlin 2.3 metadata and
  required `compileSdk` 37, so an app on Kotlin 2.1 (for example React Native 0.86) could not
  build. The library is now compiled at Kotlin language level 2.1, and depends on `kotlin-stdlib`
  and `kotlin-parcelize-runtime` 2.1.20. Apps on newer Kotlin use the same artifact.
- No API or behaviour change from 6.3.2.

#### ⚠️ Upgrading from 6.0.x
- Use 6.3.3, not 6.0.7: 6.1–6.3 carry the authentication fixes and the bug fixes listed under
  6.3.2. The migration notes of 6.3.2 still apply, except that `compileSdk` 36 and Kotlin 2.1 are
  now enough.

### Version 6.3.2
**28/10/2026**

Highlights since 6.0.7:

#### ✅ New Features
- **Beacon scanning** — scanning on regions passed by the app, and the list of beacons in range.
- **Bookings** — multi-room bookings (`multiResources`, `action` on `ScheduleElement`), bookings
  awaiting approval, occupancy cards with cover image and `RESOURCE_OCCUPANCY`.
- **EV-Charge** — charging stations and instant charging.
- **Notifications** — `unregisterDevice` to stop receiving notifications.

#### 🔒 Security
- The access token and the token exchange bodies are no longer written to Logcat; the network
  log has a level and never writes credentials.
- Refresh token handling serialised: the session no longer dies when the token expires, and a
  refresh that merely failed no longer logs the user out.

#### 🐞 Bug Fixes
- A 401 that the refresh could not fix now reaches the caller as a 401.
- An error keeps its HTTP code even without a body.
- Beacon scan no longer stops receiving after 5 minutes.
- Tracking started before `initSDK` no longer reads a missing session store.
- Positions are no longer credited to a session that has ended.

#### ⚠️ Migration from 6.0.x
- The consuming app needs `compileSdk` 37: the AAR metadata require it.
- The SDK manifest declares an HTTPS App Link on `AuthenticationActivity`, so the app must set
  the `authRedirectHost` and `authRedirectPath` manifest placeholders, or the manifest merge
  fails. An app that keeps a custom-scheme `redirect_uri` sets them only to satisfy the merge
  and keeps its own intent filter.

#### ⚠️ Dependencies
- Kotlin runtime 2.3.20 (was 2.1.0): a consumer on Kotlin 2.1 fails to read the metadata; verified
  with Kotlin 2.3.20.
- `play-services-location` 21.4.0 (was 21.2.0).


### Version 6.0.7                                                                                                                 
**18/02/2026**                                                                                                                    
                                                                                                                                  
#### ✅ New Features                                                                                                               
- **BlueGPSAdvertisingService** — Added **Stop** action button to the foreground notification,                                    
  allowing the user to stop the service directly from the notification drawer.
- **Localisation** — Added translations for `no_gps_data`, `foreground_service_title` and
  `stop` strings in: Italian, German, French, Spanish, Dutch, Arabic.

#### ⚠️ Manifest Changes
- `BlueGPSAdvertisingService` now declares `android:foregroundServiceType="connectedDevice"`
  and `android:exported="false"`.
- Added `FOREGROUND_SERVICE_CONNECTED_DEVICE` permission.

#### 🐞 Bug Fixes
- **BlueGPSAdvertisingService** — Fixed `ForegroundServiceDidNotStartInTimeException`:
  `startForeground()` is now called immediately in both `onCreate()` and `onStartCommand()`,
  before any Bluetooth or permission checks.
- **BlueGPSAdvertisingService** — Fixed `IllegalArgumentException`: changed
  `foregroundServiceType` from `location` to `connectedDevice`.
- **BlueGPSAdvertisingService** — Fixed BLE advertising resource leak: `onDestroy()` now
  calls `stopAdv()`.
- **BlueGPSAdvertisingService** — Fixed `NullPointerException` in `startAdv()`: replaced
  unsafe `!!` calls with explicit null guard.
- **BlueGPSAdvertisingService** — Fixed redundant double `TagID` initialization in
  `startAdv(AndroidAdvConfiguration)`.
- **BlueGPSAdvertisingService** — Fixed thread-safety: `dfPacketAdvRunning` is now
  `AtomicBoolean`.
- **BlueGPSAdvertisingService** — Fixed `startForeground()` API version guard
  (`>= Q` instead of `> Q`).


### Version 6.0.6
**12/02/2026**

#### ✅ New Features
- Added `isBookingNearColleague` parameter to `getAgendaDay()` and `getUslots()` APIs
  to filter bookings near colleagues.

#### 🐞 Bug Fixes
- Fixed `hasChanged` initialValue moved to constructor.
- Added login retry logic on failure.


### Version 6.0.2 – 6.0.5
**23/01/2026 – 06/02/2026**

#### ⬆️ Behavior Changes
- Improved logout handling for guest users and missing parameters.
- Simplified Keycloak login: removed explicit `useCustomTabs` flag.
- Handled auth redirects and cancellation flow.


### Version 6.0.1
**23/01/2026**

#### ⬆️ Behavior Changes
- `BlueGPS` singleton introduced as a typealias for `BlueGPSLib`.
- Updated Maven repository URL.


### Version 5.2.19 – 5.2.23
**08/01/2026 – 21/01/2026**

#### ✅ New Features
- Added RFID activation API (`activateRFID()`).
- Added `bookingId` parameter to `getAgendaDay()` and booking API.
- Added tag-based position notification and config update.

#### ⬆️ Behavior Changes
- Replaced notification icon vector with webp images.
- Refactored RFID activation to use a dedicated request model.


### Version 5.2.18
**07/01/2026**

#### ✅ New Features
- Added RFID activation API support.


### Version 5.2.0
**17/12/2025**

#### ✅ New Features
- Added `ScanBeaconService` to locate users within iBeacon environments.
- Added `getAllUserSettings()` API.
- Added `getUserProperty()` API.
- Added `setUserProperty()` API.
- Added `getNearbyBookings()` API.
- Added `showResourceNear()` API to `BlueGPSMapView`.
- Added `searchByBooking()` API.
- Added `getRecurrenceMonth()` API.
- Added `swapBooking()` API.
- Added `infoBanner` attribute to `Resource` class.

#### ⚠️ API Changes
- Changed `getLanguages()` API.


### Version 5.0.0
December 18, 2025
#### ✅ New Features
- Added ScanBeacon Service to locate users within iBeacon environments.
- Add `getAllUserSettings` API to Get all the user settings.
- Add `getUserProperty` API to Get a specific user property settings.
- Add `setUserProperty` API to Update the user settings.
- Add `getNearbyBookings` API to Get booking for a specific target username.
- Add `showResourceNear` API to `BlueGPSMapView` to show the resource list near to the target resource on map.
- Add `searchByBooking` API to Find resources based/nearby on a booking element.
- Add `getRecurrenceMonth` API to Get recurrence month values.
- Add `swapBooking` API to Execute a swap booking request.
- Add `infoBanner` attribute to `Resource` class.
- Changed `getLanguages` API.

### Version 2.0.11
December 05, 2024
#### ✅ New Features
- Add `setLanguage` API to send the current language of the user's mobile device to the backend.
- Add `getNavigationPath` API to get the list of the navigation path.
- Add `gotoFloorBy` API to go to specified floor by floorId.
#### ⚠️ API Changes
#### 🐞 Bug Fixes

### Version 2.0.10
November 13, 2024
#### ✅ New Features
- Add `getCurrentMapRotationDeg()` API to BlueGPSMapView that return the actual map rotation
- Add `heading` attribute to `BGPGpsPosition` class
- Add handle of `heading` for Advertising Service
- Add handle of `heading` for BlueGPSLocationManager on core `bluegps_sdk` module
- Add `resetCompass()` API to BlueGPSMapView for reset the compass of the follow tag on the map
#### ⚠️ API Changes
- Changed `resetCompass(resetIcon: Boolean)` API to BlueGPSMapView for reset the compass of the follow tag on the map
- Changed `setCompass(deg: Double, rotateMap: Boolean = false)` API to BlueGPSMapView, add `rotateMap` parameter
#### 🐞 Bug Fixes

### Version 2.0.9
July 17, 2024
#### ✅ New Features
- Add `getCurrentPosition(tagId: String)` API that returns the current position of the tag inside the building.
#### ⚠️ API Changes
- Removed `WidgetSectionEditable` class.
#### 🐞 Bug Fixes
- Fix handle `constraints` attribute on `FilterElement` class

### Version 2.0.8
June 24, 2024
#### ✅ New Features
- Add `resetPath()` API to BlueGPSMapView for clear the draw path on the map.
- Add `resetDataAndTag()` API to BlueGPSMapView for clear all the data and the tag draw on the map.
- Add `resetAll()` API to BlueGPSMapView for clear all elements draw on the map.
- Add `setTag()` API to BlueGPSMapView for draw the tagId on the map and follow it if true, otherwise only draw the tagId.
#### 🐞 Bug Fixes
- In some cases the assigned `tagId` was not saved correctly.

### Version 2.0.7
June 10, 2024
#### ✅ New Features
- Add `updateTicketFormManager()` API save the entire form that the interface will have to build..
- Add `minStart` and `maxEnd` attributes to `ScheduleInterval`.
#### ⬆️ Behavior Changes
#### ⚠️ API Changes
- Changed `getUUID()` API, now return a `String`.
#### 🐞 Bug Fixes
- Fix a bug when save the generated `uuid`.

### Version 2.0.6
May 31, 2024
#### ⬆️ Behavior Changes
- Changed all handle SSE events with `okhttp-sse` library.
#### 🐞 Bug Fixes
- Fix a bug `startNotifyPositionChanges()`.

### Version 2.0.5
May 30, 2024
#### ✅ New Features
- add `userTagId()` API function that return the tagId assigned to the user if exist.
- add `saveUserTagId()` API function to save the tagId assigned to the user.
#### ⬆️ Behavior Changes
- `BlueGPSAdvertisingService` save only the tagId as String

### Version 2.0.4
May 22, 2024
#### ⚠️ API Changes
- Changed `findResources()` API all paramaters now are optional.

### Version 2.0.3
May 16, 2024
#### ✅ New Features
- Created new `getAvailableSlots()` API that return available time slots for the specific resource.
- Created new `keepCredentialsAuth()` API only for the PIF build SDK
- Created new `qrCodeAuth()` API that perform a login with a qrcode.
#### ⚠️ API Changes
- Changed `AuthParameters` model, removed `microsoftToken`, `basic` and `authHeader` paramaters
- Changed `searchVisitor()` API, `lastName` parameter is now optional and add optional `email` parameter
#### 🐞 Bug Fixes
- Fix an internal bug on refresh token for guest mode authentication.


### Version 2.0.2
April 19, 2024
#### ✅ New Features
- Create new `getVisitorTemplate()` API that return an AbstractComponent that represent the visitor form. Used to build the UI.
- Create new `saveVisitor()` API that save the current visitor to BlueGPS backend.
- Create new `getVisitTemplate()` API that return an AbstractComponent that represent the visit form flow. Used to build the UI.
- Create new `saveVisit()` API that save the current visitor form to BlueGPS backend.
- Create new `searchVisitor()` API that search for a visitor by last name.
- Add `direction` parameter to `NavigationStats` class that return the directions during navigation.
- Add `getWidgetRoom()` API that returns all widgets for a specific room.
- Add `startWidgetRoomIdEvent()` SSE API for stream events of room widgets.

### Version 2.0.1
April 02, 2024
#### ⬆️ Behavior Changes
- In the `ScheduleRequest` and `ScheduleElement` classes attendees parameter has changed in `typeAttendees`.
#### ✅ New Features
- Create new `getBookingUserList()` API that return a list of user to invite to booking.
- Create new `TypeAttendee` class. 
#### 🐞 Bug Fixes
- Remediation for Intent Redirection Vulnerability on `AuthenticationActivity.onNewIntent()`
#### ⚠️ API Changes
- In `deleteNotifications()` and `readNotifications()` API now accepts type parameter.
- In `deleteNotifications()` and `readNotifications()` API changed the return type to `UpdateNotificationResponse` class.
- `getWidgetHome()` API now accepts `tagId` that is assigned to the current user
- `startWidgetIdEvent()` API now is `POST` and accepts `checkTimeout` parameter.


### Version 2.0.0
March 01, 2024
#### ⬆️ Behavior Changes
Now Keycloak is used for managing authentication and authorization within your application.

- changed the `initSdk()` function
- changed `SdkEnvironment` class
- removed the old authentication system with `sdkKey` and `sdkSecret`
- changed the access point to `BlueGPSAuthManager` from `BlueGPSAuthManager.shared` to `BlueGPSAuthManager.instance`
#### ✅ New Features
- Add new `guestLogin()` function
- Add `logout()` function


### Version 1.5.3
January 16, 2024
#### ⚠️ API Changes
- `getDeviceConfiguration(tagId: String? = null)` API deprecated, use the new `getOrCreateConfiguration(tagId: String? = null)`


### Version 1.5.2
December 13, 2023
#### 🐞 Bug Fixes
- Fix on `BlueGPSAuthManager` class
- On Keycloak class some params now are optional
#### ✅ New Features
- Add Marker API
  - `activatePositionMarker()` to activate/deactivate position marker layer to the map
  - `clearPositionMarker()` clear and remove position marker
  - `getPositionMarker()` retrive position marker


### Version 1.5.1
November 10, 2023
#### ⚠️ API Changes
- Changed `startNotifyEventChanges()`. Now the function receive a `streamType`, 
`outputEvents` a list of events to be notified for the specific types of stream and a 
`tagIdList` a list of tag id to monitoring. If empty receive notifications for all tags.


### Version 1.5.0
November 8, 2023
#### 🐞 Bug Fixes
- Fixed `registerReceiver`
#### ✅ New Features
- Add `setCompass(deg: Double)` on MapView
- Add `followUserTag` callback on MapView
- Add `FollowUserTag` class
- Add `nearJump` and `nearDestination` callback on MapView
- Add Notifications API
  - `allNotifications` Returns all available notifications
  - `countNotifications` Returns the number of notifications to read
  - `deleteNotifications` Delete the notifications
  - `updateNotifications` For update the status of the notifications
  - `registerDeviceForNotifications` For register the device and the push token for receive notifications
- Add SSE for generic events
- Add onStop callback on all SSE API
#### ⚠️ API Changes
- Changed `BlueGPSAuthManager`, removed `SCHEDULE_ALARM` permission
- Removed `BlueGPSAlarmManager`


### Version 1.4.10
October 4, 2023
#### ⚠️ API Changes
- `getDeviceConfiguration(tagId: String? = null)` API now has `tagId` as an optional property


### Version 1.4.9
October 2, 2023
#### ✅ New Features
- Add `tagid` property to `AdvDeviceConfiguration` class


### Version 1.4.8
September 21, 2023
#### 🐞 Bug Fixes
- Fix `startNotifyRegionChanges()` function
#### ⬆️ Behavior Changes
- Change `getRegionListInWhichIsContained()` function that in some cases return a not valid id or a null value


### Version 1.4.7
August 29, 2023
#### 🐞 Bug Fixes
- Fix `startNotifyRegionChanges()` function


### Version 1.4.6
August 10, 2023
#### ✅ New Features
- Add Ticket API
  - `getTicketTypes()` Returns the types for tickets ("INTERNAL", "IVIVA")
  - `getTicketMy()` Return all tickets for the logged user
  - `getTicketFormManager()` Return the entire form that the interface will have to build
  - `saveTicket()` save a ticket
  - `getTicketById()` Return the ticket detail
  - `deleteTicket()` Delete a ticket
- Add `getUUID()` function that return the UUID if set, null otherwise


### Version 1.4.5
July 27, 2023
#### 🐞 Bug Fixes
- Fix on `silentLogout()`
#### ✅ New Features
- Do not disturb and Out of Office API
  - Add `getDndOooDayTime()` to get the filter to set a do not disturb or out of office element
  - Add `setDndOoo()` to set to do not disturb or out of office and element
- Add navigation resource API `getNavigationResource()`
- Add `authError` and `pathRecalculation` callback on MapView
- Add `initAuth` function on MapView
- Add `getUserProfile()` API that return all associated profiles to the logged user
- Add `getBuildingList()` API that return a list of Buildings
- Add `buildings: List<Int>` param to `ConfigurationMap` class to load the maps of the selected building


### Version 1.4.4
May 23, 2023

For a sync problem there is a jump version from 1.4.2 to 1.4.4

#### 🐞 Bug Fixes
- Minor fix on BlueGPSAuthManager if `useOAuthAuthentication` attribute is `true`
#### ✅ New Features
- Language API section
  - Add function for get all available dictionaries `getLanguages()`
  - Add function for get a dictionary for a language code `getLanguage()`
- Search Object API section
  - Add a new function `getSearchableTrackTag()` to get a searchable track tag list filtering also by NFC code [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#86-getsearchabletracktag)


### Version 1.4.2
April 26, 2023
#### 🐞 Bug Fixes
- Fix on `startNotifyRegionChanges()` that now return a map that contains a list regions where the tags are currently located. [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#62-notify-region-changes)
- Fix on `deviceConfiguration()` save the UUID in shared preferences.
#### ✅ New Features
- Booking API Section 
  - Add function `getAgendaNextMy()`
  - Add function `scheduleCheck()`
  - Add function `deleteSchedule()`
- Add Home API Section
  - Add function `getHomeMy()`
- Add Locker API section
  - Add function `unlockLocker()`
  - Add function `releaseLocker()`
- Search API Section
  - Add function `getFilterResource()`


### Version 1.4.1
March 7, 2023
#### ✅ New Features
- Add `BlueGPSLocationManager` to start and stop the system location services.
#### ⚠️ API Changes
- Changed `floorLevel` and `floorLevelPercentageConfidence` to optional attributes.


### Version 1.4.0-alpha05
February 20, 2023
#### ✅ New Features
- Add function `getFilter()` [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#86-getfilter)
- Add function `search()` [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#87-search)
- Add Booking API
  - Add function `getAgendaDay()` [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#111-getagendaday)
  - Add function `getAgendaMy()` [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#112-getagendamy)
  - Add function `schedule()` [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#114-schedule)
  - Add function `agendaFind()` [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#113-agendafind)
- Add OAuth client for keycloak authentication [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#12-oauth-client-for-keycloak-authentication)
- Add notify position changes [documentation](https://github.com/synapseslab/android-bluegps-sdk-demoapp/blob/main/documentation/bluegps_android_sdk.md#63-notify-position-changes)
#### ⚠️ API Changes
- Add `tagid` attribute to `BGPGpsPosition` class


### Version 1.3.1
February 02, 2023
#### ✅ New Features
- Add function `getAreasList()`
- Add function `getAreaListRealtimeElement()`


### Version 1.2.0
November 25, 2022
#### ✅ New Features
- Add support for Rooms and Areas
- Add function `getRoomsCoordinates()`
- Add function `getMapsList()`
- Add function `getAreasWithTagsInside()`


### Version 1.1.3
November 11, 2022
#### ✅ New Features
- Add notify region changes
- Add function `setDarkMode(darkMode: Boolean)`


### Version 1.1.1
October 27, 2022
#### ✅ New Features
- Add support for Controllable items API
- Add function `initAllBookingLayerBy(bookFilter)`


### Version 1.1.0
October 12, 2022
#### ✅ New Features
- Change Blue GPS SDK name from `bluegps_sdk-release-1.0.3.aar` to `bluegps-sdk-release-1.1.0.aar` 
check the example app (**breakpoint!!**)
- Update gradle libraries
- updated target Sdk Version to 33 (Android 13)
- updated compiled sdk version to 33 (Android 13)
- Add support for SearchObject


### Version 1.0.3
December 01, 2021
#### ✅ New Features
- Changed the name of the BlueGPS_SDK lib to `bluegps_sdk-release-1.0.3`
- Add new callback `initSDKCompleted`
- Add new network call to `findResources()`
#### ⚠️ API Changes
- Changed the home screen example `HomeActivity.kt`
- Removed deprecated plugin `kotlin-android-extensions` on demo app


### Version 1.0.2-alpha
October 29, 2021
#### ✅ New Features
- Add `changeFloor` parameter
- Add Server Sent Events diagnostic
- Add function `centerToRoom(roomId)`
- Add function `centerToPosition(mapPosition, zoom)`
- Add new callback `roomEnter` 
- Add new callback `roomExit` 
- Add new callback `floorChange`
#### ⚠️ API Changes
- Removed callback `roomClick`
- `PaylodadResponse` class is deprecated. Use the new `GenericInfo` class
  for `TypeMapCallback.SUCCESS` and `TypeMapCallback.ERROR`
- Changed the return type of `TypeMapCallback.PARK_CONF` callback from `PaylodResponse`
  to `BookingConfiguration`
- Removed the callback `TypeMapCallback.INIT_SDK_END` now the init sdk event is managed
  on `TypeMapCallback.SUCCESS` for success or in `TypeMapCallback.ERROR` otherwise


### Version 1.0.1
October 14, 2021
#### ✅ New Features
- Add function `loadGenericResource(search, type, subtype)`
- Add function `selectPoi(poi)`
- Add function `selectPoiById(poiId)`
- Add function `drawPin(position, icon)` 
- Add function `getCurrentFloor()`
- Add new callback `resource` 
- Add new callback `tagVisibility`


### Version 1.0.0
October 16, 2021
#### ✅ New Features
- updated target Sdk Version to 31 (Android 12)
- updated compiled sdk version to 31 (Android 12)
- add `BLUETOOTH_ADVERTISE` and `BLUETOOTH_CONNECT` runtime permissions for Android 12 support
- Add function `removeNavigation()` 
- Add new callback `navigation stats`
- Add new callback `navigation info`
- Add new callback `success` info 
- Add new callback `error` info
- Add show park and desk on conf object
- Add new method on MapView SDK (getStyle(), setStyle(), setStartBookingDate(), setBookingDate())
- Add Map Web View Component
- Add map view interaction
- SDK Init
- Guest Authentication
- JWT Authentication
- Advertising
#### ⚠️ API Changes
- removed `androidx.security:security-crypto` library
- Update [5. BlueGPSMapView](#5-bluegpsmapview) section with a configuration for navigation
- Update the Path model
- Update the callback from web view click (room click, map click, tag click)
- Change initSDK method