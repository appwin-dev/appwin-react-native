# Changelog - @appwin/react-native

Versions follow [semantic versioning](https://semver.org).

Each Appwin artefact versions independently: a fix here does not move the iOS,
Android or Flutter SDK. All four numbers live in one place, `version.json` in
the monorepo, and the release script derives every manifest and every
cross-artefact pin from it.

## 1.5.1

**Native SDKs iOS 1.5.0 and Android 1.5.1.**

- Android: an image added to a Community post or comment is sent with its width and height, as on iOS, so the feed shows it at its real shape instead of cropping it to 4:3. No JavaScript API change.

## 1.5.0

**Native SDKs iOS 1.5.0 and Android 1.5.0.**

- Community and Support labels follow the `language` passed to `identify` / `updateUser` when the SDK ships it (English, French), otherwise the phone's. No JavaScript API change.
- Android: 1.4.1 pinned Android 1.3.1, which never reached Maven Central. 1.5.0 pins a published Android SDK again.

## 1.4.1

**Native SDKs iOS 1.3.1 and Android 1.3.1.**

- Community: the feed shows one comment under each post, the most liked or else the latest: like it in place, or tap it (or « Reply ») to open the post. Links in posts and comments are styled and open on tap. No JavaScript API change.

## 1.4.0

**Native SDKs iOS 1.3.0 and Android 1.3.0. Community: post from your own screen.**

- `AppwinCommunity.createPost({ text, images, groupId })` publishes a post as the current member from a screen your app draws, without opening the feed. Text is required; `images` are up to 10 local file URIs (`file://`, or `content://` on Android), as image pickers return them. Resolves to an `AppwinCommunityCreatedPost` (`id`, `status`), or `null` when the post could not be created.

## 1.3.1

**Native SDKs iOS 1.2.1 and Android 1.2.1.**

- « See more » works in the community moderation queue on iOS, and the Notifications inbox keeps its place after opening a post (iOS and Android). Nothing to do on the JavaScript side.
- The session init sends the store account country (App Store storefront; Google Play when the app ships Play Billing). Nothing to do on the JavaScript side.

## 1.3.0

**Native SDKs iOS 1.2.0 and Android 1.2.0.** iOS without CocoaPods trunk, which becomes read-only on 2 December 2026.

- The bridge takes the native iOS SDK from Swift Package Manager (`appwin-ios` on GitHub) through React Native's `spm_dependency`. Nothing to add to your Podfile; run `pod install`, and the `Appwin…` pods leave your `Podfile.lock`. Remove any `pod 'AppwinCore'` (or other `Appwin…` pod) you declared yourself.
- **React Native 0.75 or later is now required** (`spm_dependency`); below, `pod install` stops with a message that says so.
- The pod is named `AppwinReactNative` (file `AppwinReactNative.podspec`): autolinking finds it by itself.
- No TypeScript API change.

## 1.2.0

**Native SDKs iOS 1.2.0 and Android 1.2.0.** Community: the bell opens an inbox.

- The native Community screens get the inbox: the bell opens Notifications, with the sanctions to acknowledge at the top and the activity on the member's posts and comments, paginated. A tap opens the post or the reply thread.
- `initialize()` of Community normalises its result like Support: the pause rides on it the same way on iOS and Android.
- No TypeScript API change.

## 1.1.0

**Native SDKs iOS 1.1.0 and Android 1.1.0.** The pause, relayed.

- `AppwinPause` and `AppwinInitResult.pause` are new (TypeScript). While the organisation's Grow subscription is paused, Support and Community still answer `ready` and their native screens say « on hold »; the pause (`since`, `title`, `message`) rides on the init result: `initialize()` of Support and Community, `addAvailabilityListener` and `getLastResult()`. `isReady()` stays true and nothing changes in an existing app.
- On iOS the pause is refreshed with each verdict: a pause that changes alone is read at the next `initialize()`.

## 1.0.0

**Native SDKs iOS 1.0.0 and Android 1.0.0.** **Stable release.** The public API is stable from now on and follows semantic versioning: no breaking change before 2.0.0. The symbols deprecated during 0.x keep compiling and working through 1.x.

- Builds with Xcode 26.0 (Swift 6.2): the image viewers of Support and Community no longer fail with `ambiguous use of operator '/'` (the drag fade mixed `CGFloat` and `Double`; Xcode 16 and recent Xcode 26 releases picked one silently).
- Community: a post's detail refreshes in place, without going back to the feed, and the bell updates after a moderation action.
- Community: the comment bar stays above the keyboard when the SDK runs inside a Flutter app, and a post and its comments refresh without going back to the feed.

## 0.16.0

**Native SDKs iOS 0.16.0 and Android 0.16.0.** `AppwinCore.track` and consent per purpose.

- `AppwinCore.track('purchase', { value: 9.99 })` is the one way to describe what happened: it reaches Analytics, journeys and the ad networks, according to consent. The Analytics and Notifications methods still work, deprecated, and go through the same native stream, so both paths end in the same batches.
- `AppwinCore.setConsent('denied', 'marketing')`: three purposes, `analytics`, `marketing` and `advertising`, granted by default. Without a purpose it sets the three; `unknown` keeps events on the device until the answer; if no purpose is granted nothing is sent and the local queue is emptied.
- `ConsentState` replaces `AppwinAnalyticsConsent`, which stays as a deprecated type alias. A consent refused in 0.15.0 stays refused on the three purposes.
- `advertising` is a purpose of the event stream only. It is separate from `AppwinAttribution.setAdvertisingConsent`, which stays the only switch for the IDFA / GAID and the ad networks (unchanged).
- A refusal through `AppwinCore.setConsent` also purges the recorded session replay.
- Automatic events, sent by Core without the studio: `app_install`, `app_update`, `app_open`, `app_background`, `session_start` / `session_end`, `screen_view`, `install_referrer` (Android, once), `push_opt_in` and `push_opened`. `app_open`, `app_background`, `push_opt_in` and `push_opened` are reserved names: `track` ignores them with a log.
- `configure` starts the event pipeline and the lifecycle whichever products are installed: an app with only Notifications or Support now gets sessions and automatic events. There is one lifecycle observer, in Core.
- An app that had none of the old install flags (Notifications or Support only, upgraded) and whose device was already known emits `app_update`, not `app_install`. An app that already had Analytics or Attribution emits no `app_install` again.
- `push_opt_in` is now sent once per install, on iOS and Android. A device that was already opted in before the upgrade does not re-send it: journeys on `push_opt_in` won't fire for existing users. A grant through the studio's own permission prompt on an already-known device is not counted. Likewise, on a device upgraded from an earlier version, a grant seen by the React Native bridge is not counted: the flag is set silently so existing users don't fire journeys.
- Notifications no longer sends `session_start` nor observes the lifecycle. `trackEvent` with `appOpen`, `appBackground`, `sessionStart` or `pushOptIn` now sends nothing.

**Two things to tell your studios**

- A journey triggered on `session_start` now starts when the customer comes back after 30 minutes away, not on every process launch. Notifications no longer sends its own `session_start` at `start()`: sessions are real ones (30 minutes of inactivity or 24 hours of age), owned by Core.
- A custom `eventName` that does not match `^[a-z][a-z0-9_]{0,63}$` (for example `OnboardingFinished` or `level-complete`) is no longer sent by `trackEvent`: it is dropped, with a log in debug builds only. Rename the event, and the trigger of the journey that listens to it, to a `snake_case` name. Properties are now limited to 20 keys, and string values are cut at 256 characters.
- Calling both `AppwinCore.track("purchase")` and the deprecated `AppwinNotifications.trackEvent(.purchase)` counts the purchase twice: remove the old call. The SDK does not de-duplicate, each call is one event.

## 0.15.0

**Native SDKs iOS 0.15.0 and Android 0.15.0.** In-app moderation, no public API change.

- The moderation screen has two tabs, as on the dashboard: « To review » and
  « Reviewed ». Handled content stays findable with who decided and when, and
  the decision can still be changed (make public again, delete, hide).
- A moderator can reply to the author of a queued content. The reply is a
  comment under the post: the author reads it even when the post stays hidden
  from the rest of the community.
- On a member's profile, moderators and admins see the member's email and app
  user id, each with a copy button. The API sends them to no one else.

## 0.14.2

**Native SDKs iOS 0.14.2 and Android 0.14.2.** Community fix, no API change.

- The unread notification badge now clears. Opening the Community feed, or
  coming back to it (for example from a host tab), marks all of the member's
  notifications as read and the unread count drops to 0. Before, nothing marked
  them read, so a badge that appeared never went away.

## 0.14.1

**Native SDKs iOS 0.14.1 and Android 0.14.1.** Community UI polish, no API change.

- Poll creation redesigned to the Figma spec: bordered option fields, a dashed
  "add an option" row, the post text below the options, and the placeholder in
  the right grey. The option field no longer shifts height when focused.
- Poll result bars animate in; a chosen reaction shows its emoji in place of
  the heart; videos keep their sound regardless of the silent switch; a forced
  light or dark theme is now fully applied.
- A rate-limit banner appears when posting or commenting too fast (HTTP 429).
- iOS: post, reply thread, moderation, sanctions and profile use the native
  navigation bar; the profile and notifications no longer nudge the back button
  when their content loads.
- Android: the publish button no longer flickers on the first typed character;
  opening a group shows a single centred loader; the composer and profile
  editor open as bottom sheets; text is no longer letter-spaced.
- Both: heart and comment icons refreshed from Figma; the feed accent glow is
  lighter.

## 0.14.0

**Native SDKs iOS 0.14.0 and Android 0.14.0.** Profile fields managed by the app, declared on the view.

- **Breaking:** `AppwinCommunity.setOnEditProfile` is removed. The
  profile editing handlers now go on the view that shows the feed:
  props of `<AppwinCommunityView onEditProfile onEditProfilePhoto onEditProfileName />`,
  and the same handlers in `AppwinCommunity.presentCommunity({ ... })`.
- Community, profile fields managed by the app: with `onEditProfilePhoto`,
  tapping the photo in the SDK's profile editor calls your app instead of
  opening the photo library; with `onEditProfileName`, the name is read-only
  in the SDK, tapping it calls your app, and the anonymity switch is hidden.
  The bio stays editable in the SDK. `onEditProfile` still replaces the whole
  editor.
- The SDK closes its own screens (profile sheet, editor, the feed opened with
  `presentCommunity`) before calling your handler, so your screen shows on top.
  A post opened from a notification, with no view mounted, hides the fields
  your app owns instead of letting the member edit them in the SDK.
- Community, iOS: the profile opens at full width right away, and after
  posting the feed returns to its real top (or brings the new post into view
  when pinned posts sit above it).

## 0.13.0

**Native SDKs iOS 0.13.0 and Android 0.13.0.** Separate title and text fonts in Community; custom fonts on Android.

- Community, fonts: the studio sets a font for titles (the feed title and the
  member's name on their profile) separately from the font for texts. The
  title font follows the text font until the studio chooses one.
- Community, custom fonts work on Android: the name the studio gives is
  looked up in `res/font/` (Android resource naming, `Caprasimo-Regular` →
  `caprasimo_regular.ttf`) and in `assets/fonts/`. Until now Android used the
  system font whatever the studio set.
- Community, a custom font the SDK cannot find is reported once in the debug
  console (Xcode, Logcat under `Appwin`) instead of falling back silently.
- React Native: a font linked natively (`react-native-asset`, `expo-font` config
  plugin) is found on both platforms. A font loaded only at runtime with
  `useFonts` stays invisible to the native feed.
- No breaking change: update and rebuild.

## 0.12.0

**Native SDKs iOS 0.12.0 and Android 0.12.0.** Community moderation in the app, emoji reactions, sanctions; custom user attributes.

- Community, in-app moderation: moderators and admins get a flag with the
  pending count and a Moderation screen to restore, confirm, keep or hide
  reported content. From any post, comment or profile they can hide or delete
  with a reason, move a post to another group, pin it (end date and/or views
  per member), warn, shadow-ban or ban a member.
- Community, members: a new report sheet; a bell lists the sanctions they
  received (removed post or comment, warning, ban) until they tap "Got it";
  a post or comment removed by moderation as it is published shows an alert
  instead of disappearing.
- Community, reactions: 11 emojis on a long press of a post's heart or a
  comment, when the studio enables emoji reactions; the post comes forward and
  the rest of the screen dims. Heart-only communities keep the single heart.
- Community, design: admin badge on avatars, redesigned profile editing and
  anonymous banner in the composer, « ⋯ » menus that open on the dots. The
  studio's permissions for images, videos, polls and comments are applied.
- `customAttributes` on the user attributes (snake_case keys, up to 50,
  values up to 200 characters, `null` removes one), usable for push audiences.
- Notifications, iOS: push taps are tracked when another library owns the
  notification delegate, and a push received in the foreground shows the
  in-app banner.
- No breaking change in the JavaScript API.

## 0.11.2

**Native SDKs iOS 0.11.1 and Android 0.11.2.** Session replay no longer makes
the app stutter:

- iOS: a capture holds the main thread about four times less (40 ms instead of
  160 on an iPhone 15) at the same quality, and is only taken when the screen
  is still: never while a finger is down, a scroll or an animation driven by
  the main thread runs.
- Android: no capture while the window draws (an animation, a scroll, a
  transition); recording resumes as soon as the screen is still.
- A screen that never stops moving still gets a frame every 10 s.
- No API change: update and rebuild.

## 0.11.1

**Android SDK 0.11.1.** Session replay keeps the names of the React Native
text and input views it recognizes, so masking still finds them when R8
minifies the app. No API change.

## 0.11.0

**Native SDKs 0.11.0.** Session replay in Analytics (ADR-0057):

- The screen is recorded as a video (H.264, one frame per second, segments of
  10 s) and masked on the device before encoding. Off by default: switch it on
  per app on the Session replay page.
- Text fields are always masked, web views too unless unmasked. Other text and
  images follow the project settings, shown by default.
- `<AppwinMask>` and `<AppwinUnmask>` to mask or show a part of the screen.
- `AppwinAnalytics.initialize({ sessionReplay: false })` never records this
  app, whatever the dashboard says.
- Android: recording works from the first screen (it waited for the next
  resume).

## 0.10.0

**Native SDKs 0.10.0.** Crash reporting in Analytics (ADR-0056):

- `AppwinAnalytics.initialize({ crashReporting })`, default `true`. Uncaught
  JS errors are captured through `ErrorUtils`, the previous handler still runs.
  A fatal error is written to disk by a blocking native call before the app
  dies, and the native exception React Native raises right after is not
  counted twice. Unhandled promise rejections are captured on Hermes in
  release builds.
- `AppwinAnalytics.recordError(error)` for errors your code catches.
- Native crashes and ANRs are captured by the native SDKs.
- The native `initialize` now takes options: update the JS and native sides
  together (one package, nothing to do if you upgrade normally).

Also: Community reactions and in-app banner (visible on Android too), and the
iOS crash on `identify` (bridge arguments) is fixed.

## 0.9.2

**Native SDKs 0.9.2.** Support and Community screens aligned on the InApp
mockups: customizable gradient, `colorScheme` and `grayWarmth` from the
dashboard, Help Center title and welcome message, "My inbox" hidden until a
conversation exists. No API change on this side.

## 0.9.1

**Native SDKs 0.9.1.** `registerPushToken` now waits for the session before
posting and retries once with a fresh session when the bearer was rotated
meanwhile by a concurrent `identify`: the 401 a token registered right after
`configure` could get is gone. No API change on this side.

## 0.9.0

**Debug builds unlock Community without the plan.** The native SDKs mark
requests from a debug build; when the organisation's plan does not include
Community, that build gets `ready` and a console warning. Release builds still
need the plan.

**A placeholder instead of an empty view.** While Community is not ready,
`AppwinCommunityView` shows a "coming soon" screen, with a diagnosis card in
debug builds. The `unavailable` render prop takes your own UI. The view
follows the verdict live.

**Push taps reach Community when the feed is not on screen.** A tap opens the
post in the visible feed, otherwise full screen over the app.
`AppwinCommunity.setOnNotificationTap` routes it yourself (set it before
`initialize()`), and `AppwinCommunity.openPost(postId, commentId?)` opens a
post in the mounted feed or full screen.

**New.**

- `AppwinCommunity.addEventListener`: the current member's own actions
  (`postCreated`, `commentCreated`, `replyCreated`, `reactionModified`,
  `profileUpdated`), once the server accepted them.
- `AppwinCommunity.addUnreadCountListener`: the unread count,
  live.
- `AppwinCommunity.setOnEditProfile`: replaces the SDK's profile editor; push
  the result with `setUser`.
- `AppwinCommunity.getLastResult()`: the current verdict, kept live.
- `AppwinCore.addAvailabilityListener(product, listener)`: a product's
  verdict, then every change.

Every listener returns its unsubscribe function.

## 0.8.0

**Breaking: user identity now lives in Core, once.** `AppwinCore.identify`
opens the server session with the id and persists it across launches,
`AppwinCore.updateUser` sets the user attributes (email, name, avatarUrl,
language, timezone, location, plan), `AppwinCore.logout` revokes the session
and starts a fresh anonymous one. Products no longer have identity functions:
they read the session Core holds, and refresh when it changes.

| 0.7 | 0.8 |
|---|---|
| `AppwinCore.identify(externalId)` | `await AppwinCore.identify(externalId, attributes?)` |
| `AppwinSupport.loginIdentifiedUser(...)` | `await AppwinCore.identify(...)` |
| `AppwinSupport.updateUser(...)` | `await AppwinCore.updateUser(attributes)` |
| `AppwinSupport.loginUnidentifiedUser()` | nothing: Core opens the anonymous session itself |
| `AppwinCommunity.login(...)` | `await AppwinCore.identify(...)` |
| `signOut()`, `clearIdentity()`, `AppwinSupport.logout()`, `AppwinCommunity.logout()` | `await AppwinCore.logout()` |
| `bootstrapSession()` | nothing: internal now |
| `AppwinNotifications.registerPushToken(...)` | `AppwinCore.registerPushToken(...)` |

`AppwinSupportUserAttributes` becomes `AppwinUserAttributes`, in Core.

**Fixed: identifying through Support did not identify.** The id never reached
the server once a session existed, so the visitor stayed an anonymous lead.
Internal session renewals (availability, analytics re-auth) also dropped the
id, and a concurrent `identify` could be handed the anonymous session being
opened. The id is now persisted and reused by every renewal.

**Fixed: a logout kept the device attached to the user.** The next anonymous
session landed on the person who had just signed out (server-side fix, no
action needed).

**`identify` and `updateUser` now reject.** Unlike the rest of the API, they
surface failures: a sign-in that fails silently leaves the app believing its
user is identified. `logout` never rejects.

**New: `AppwinPush`.** Bridges the native push router, for apps that own their
push stack (`@react-native-firebase/messaging`): forward your callbacks to
`AppwinPush.handleTap`, `handleForeground`, `handleMessage`, and test with
`isAppwinPush`. Each resolves `true` when the push was Appwin's and is handled;
a bridge failure resolves `false`, so your own handling still runs. The payload
is parsed natively, not in JavaScript. Same names as on iOS and Android.

**`AppwinNotifications.start` takes `{ installsNotificationDelegate }`** (iOS,
ignored on Android). Pass `false` to leave the `UNUserNotificationCenter`
delegate to your push library. Left `true`, the SDK's delegate now hands every
notification that is not Appwin's to the delegate it displaced.

**The tap that launched the app is no longer lost on Android.** The bridge
forwards the launch intent once `AppwinCore.configure()` has run, and every new
intent after it. On iOS, call `AppwinNotifications.ensurePushNotificationDelegate()`
in `didFinishLaunchingWithOptions` (see the README).

Requires the native SDKs carrying `AppwinPush`: rebuild the app after updating.

## 0.4.0

**Analytics and Attribution reach React Native.** Two new modules complete
the product line:

- `AppwinAnalytics` - `initialize`, `isReady`, `track` (with the
  `{value, currency}` purchase convention), `screen`, `flush`, `setConsent`.
- `AppwinAttribution` - `initialize`, `isReady`, `setAdvertisingConsent`,
  `requestTrackingAuthorization` (ATT on iOS, resolves `true` on Android),
  `setAdSignalsDebugMode` (TikTok test events).

Both are thin bridges over the native 0.6.x SDKs and share `AppwinCore`'s
single `configure()`.

## 0.3.4

**Native SDKs 0.6.2 under the hood.** The pinned cores now report their real
version to the dashboard. No JS API change.

## 0.3.3

**Native SDKs 0.6.1 under the hood.** The pinned iOS and Android cores gain a
one-hour revalidation TTL on the availability verdict: release builds skip the
network round trip at most launches, debug builds still revalidate every time
so the toggle-relaunch-ready loop stays instant. No JS API change.

## 0.3.2

**iOS builds through CocoaPods again.** The podspec pinned the four native pods
at `~> 0.1`, unchanged since 0.1.0, while the bridge called API added in native
0.5.0. That range accepts anything below 1.0.0, so an existing `Podfile.lock`
already satisfied it, `pod install` upgraded nothing, and the build failed with
`Type 'AppwinCore' has no member 'registerPushToken'` - an error naming the
bridge rather than the version skew. The pins are now `>= 0.5.1, < 1.0.0` and
the release script stamps them from `version.json`.

The native pods were also missing from CocoaPods trunk for 0.3.0, 0.4.0 and
0.5.0, and native 0.5.0 could not compile under CocoaPods at all. Both are
fixed in iOS 0.5.1, which this release pins. No JS API change.

## 0.3.1

The Android AARs move to `0.5.0`. The bridge shipped with them pinned at
`0.3.0`, two releases behind, so a React Native app got none of the native work
of 0.4.0 or 0.5.0 - the messenger bottom sheet, the analytics pipeline, install
attribution, in-app banners. No change to the JavaScript API.

## 0.3.0

**Breaking.** `registerPushToken` moved from Support to the foundation: it is
now `AppwinCore.registerPushToken(...)`. The token is shared by Support, Community and Notifications, so it
belongs to the socle rather than to one product; it still posts to the Support
route, so registering it needs no Notifications entitlement. A product whose
`initialize()` runs without a registered token logs a warning - recommended for
Support and Community, required for Notifications - rather than refusing to
start.

- `initialize()` answered `unknown` on a first launch of an app that was
  online: the bridge asks the native foundations, and those queried a
  bearer-only endpoint before `configure` had opened the session. The
  Android and iOS SDKs this version pins (0.2.1) await it first.
- Android: `login` now waits for the server to attach the session instead of
  resolving straight away. The promise used to assume an attachment that was
  only local.
- Android: the current activity is read through the React context. Since React
  Native 0.80 the base class is Kotlin, and the inherited `currentActivity` was
  no longer reachable with property syntax: the module did not compile above
  0.79.

## 0.2.0

`AppwinSupport.initialize()`, `AppwinCommunity.initialize()` and
`AppwinNotifications.initialize()` ask the server whether the product may open,
and resolve with `{ status, reason }`. Call them after `AppwinCore.configure`
and gate your own UI on the result.

## 0.1.0

- First release: Core, Support, Community and Notifications bridges.
- Embeddable views `AppwinCommunityView` and `AppwinSupportMessengerView`.
- iOS and Android, on both the old and the new architecture for the modules.
