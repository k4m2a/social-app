# CoSeeker native app (iOS + Android) - end-to-end analysis

Status: analysis only, no code changed. First written 2026-10-02, re-checked
and updated 2026-12-04. Branch: `analysis/mobile-app` (fork base = upstream
`bluesky-social/social-app` v1.127.0, Expo SDK 54, RN 0.81.5).

**What changed in the 2026-12-04 re-check:** k4m2a `main` has had no new
commits since 2026-08-11, so every file/line reference below is still valid.
What moved is outside the repo: Apple has now **confirmed** that from April
2027 every App Store upload must be built with Xcode 27 / the iOS 27 SDK, which
Expo 54 cannot do. That makes **Android the clear first platform** (new
section 1). Also updated: Play deadlines that have now passed, Android
developer verification, upstream drift (now 1,080 commits / Expo 58) and the
phase plan.

How this was produced: repo code reading, a real `expo prebuild` dry-run of
the `coseeker` brand in a scratch copy, live checks against coseeker.org /
coseeker.app / Bluesky endpoints, atproto source code, official Apple / Google /
Expo docs, and a review of other projects that shipped social-app forks
(Blacksky, Eurosky "mu", Gander, Graysky). Claims are marked **verified** where
they were checked against code, live endpoints or primary docs, and
**inferred** otherwise.

---

## TL;DR

- **Start with Android, then iOS** (section 1). Android can be built, run on
  an emulator and sideloaded onto real phones from this Mac today, with no
  paid account. iOS from the current code base can only be built in the cloud
  with Xcode 26, and Apple stops accepting Xcode 26 builds in April 2027, so
  an iOS app needs the upstream sync (Expo 57+) first.
- **Yes, we can ship our own CoSeeker iOS and Android apps from this repo.**
  Bluesky's own App Store / Play apps are built from exactly this codebase
  (Expo + React Native). Our fork's brand system was designed for this:
  `EXPO_PUBLIC_BRAND=coseeker` selects CoSeeker's name, scheme, bundle id,
  colors, PDS, feeds, etc. at build time.
- **But the native side of the brand system was never finished.** A
  CoSeeker build today generates fine (verified), yet it is not shippable:
  - it carries Bluesky's App Group (`group.app.bsky`), Apple Team ID
    (`B3LX46C5HS`), EAS project, App Store app id, App Clip and Bluesky+
    alternate icons;
  - it polls **Bluesky's** OTA update server and trusts **Bluesky's**
    update-signing certificate;
  - it registers push tokens **with Bluesky** under Bluesky's app id
    (`xyz.blueskyweb.app`) - push can never arrive;
  - it sends analytics, feature flags, IP geolocation and (if used) phone
    contacts to Bluesky by default;
  - `coseeker://` and `https://coseeker.app` links open the app but do not
    navigate; the iOS share extension and Android "share to" are broken
    (Android hands shared content to the Bluesky app or crashes);
  - it ships Bluesky's icon, splash, landing illustration and a UI icon set
    that Bluesky's license does **not** extend to forks;
  - Android `targetSdkVersion` is 35, but Google Play has required 36 since
    2026-08-31, so Play would reject it. The Android manifest also carries
    Play-restricted photo/video permissions;
  - every EAS cloud build would fail at dependency install (cloud images ship
    pnpm 10, our lockfile needs pnpm 11) until `eas.json` pins pnpm.
- **Push notifications:** Bluesky does not send pushes for third-party apps.
  To get push we must run our own small push service (open-source options
  exist). DM push is not realistically possible. Recommended: ship v1
  **without** push, add push in v1.1.
- **The rest is accounts, assets and compliance:** Apple Developer Program +
  Google Play Console (organization accounts need a D-U-N-S number, up to 30
  days), an Expo (EAS) account, CoSeeker artwork, a moderation process,
  privacy-policy updates, a child-safety page, a demo account for reviewers.
- **Builds:** this Mac runs macOS 27, which cannot run Xcode 26, and Expo 54
  apps crash when built with Xcode 27 - so iOS builds from the current base
  *must* use EAS cloud (pinned Xcode 26 image), and only until April 2027.
  Android builds locally (Android Studio + JDK 17) or on EAS.
- **Rough size:** Android v1 ~2.5-3 weeks of engineering for one developer
  (the UI icon-set swap alone is >3 days), in parallel with ~1-5 weeks of
  account lead time. Upstream sync to Expo 58 ~2-3 weeks (inferred). iOS v1
  on the synced base ~1 more week plus Apple review. Push is another ~1-1.5
  weeks. Details and phases in section 12.
- **What is needed from K4M2A:** see the next section.

---

## What is needed from K4M2A (summary)

Full detail in section 13 (decisions) and section 8 (store items). Grouped by
who / when:

**A. Start now (long lead times)**
1. Confirm K4M2A Foundation's legal entity: exact legal name, country,
   authorized signatory. Get (or confirm) its **D-U-N-S number** (free, up to
   30 days; name must match exactly). Both stores need it for an
   organization account.
2. Create a **Google Play Console organization account** ($25 once; it also
   covers Android developer verification), then a GCP service account with
   Play release rights (JSON key) for `eas submit`. Android development does
   not wait for this: local builds and sideloaded test APKs need no account.
3. Enroll **Apple Developer Program as an organization** ($99/yr; needs a
   public org website + domain email). Not needed until the iOS phase (after
   the upstream sync), but enrolling early reserves the app name. Then: the
   **Team ID**, an Admin Apple ID (2FA) for the first EAS build, and later an
   **App Store Connect API key** (Issuer ID, Key ID, .p8).
4. Create an **Expo (EAS) organization** and share its name. Choose Free or
   Starter ($19/mo; Free is meant for non-commercial projects).
5. Check the name **"CoSeeker"** is available in App Store Connect / Play
   (app names are globally unique) and do a basic trademark check.
6. Brief a designer: app icon, splash, landing illustration, notification
   glyph, QR logo, store screenshots/feature graphic (list in section 8.4).
   Confirm the license of the earth-globe artwork.

**B. Decisions (answer when you can; recommended answer in brackets)**
1. Identifiers - permanent: [`app.coseeker`, App Group `group.app.coseeker`,
   scheme `coseeker`].
2. Push in v1 [no; push gateway in v1.1; DM push not supported].
3. OTA updates [EAS Update, unsigned].
4. Analytics / Bluesky feature flags [off], find contacts + device location
   [off].
5. Minimum age [18+ everywhere]; disable adult content incl. the web toggle
   [yes].
6. Texas age law / US launch [legal opinion needed: cherry-pick upstream
   age-range support, or skip the US at launch].
7. Moderation [email + PDS takedowns for v1, own Ozone labeler soon] and the
   named moderation / child-safety contact person.
8. Share extension + Android share target in v1 [yes]; App Clip [drop].
9. Ship from the current 1.127 base [yes] vs sync upstream first; version
   1.127.0 vs 1.0.0.
10. UI icons [swap to an open set like Phosphor] vs buying an Iconists license.
11. Other brands (k4m2a, maanav) as separate store apps later [not from the
    same account].

**C. Access and test data**
1. Admin on GitHub `k4m2a/social-app` (disable upstream workflows, add
   secrets).
2. Access to the coseeker.org PDS env and Coolify (SMTP check, blob limit,
   email-link setting, did.json, AASA/assetlinks and /download deploys), and
   confirm whether Coolify sets `EXPO_PUBLIC_METRICS_API_HOST` for web.
3. **One invite code** now (to test email, account deletion and video upload
   on coseeker.app), and later a review demo account (confirmed email, no
   2FA, seeded posts/follows/DM) + 3 unused invite codes.
4. Test devices: an Android 16 phone and an older Android phone now; a
   physical iPhone for the iOS phase. Tester emails (or a Google Group) for
   Play internal testing, later for TestFlight.

**D. Policy / content (non-dev)**
1. One monitored support email (contact@ vs support@) and one canonical
   coseeker.org host for all URLs.
2. Privacy policy update (name Bluesky Social PBC as processor, list data
   types), ToS "no tolerance for objectionable content" clause, a web
   account-deletion page, a child-safety (CSAE) page, fix the guidelines'
   report-categories claim.
3. Moderation SOP (<24h), PDS takedown runbook, CSAM runbook.
4. Store listing copy (name, subtitle, description, keywords) and App Review
   contact details.

---

## 1. Which platform first: Android

**Recommendation: Android v1 from the current base, then the upstream sync,
then iOS v1 from the synced base.**

| | Android first | iOS first |
| --- | --- | --- |
| Build on this Mac (macOS 27) | Yes: Android Studio + JDK 17, emulator | No: Xcode 26 doesn't run on macOS 27; cloud (EAS) only |
| Test on a real phone before any paid account | Yes: sideload a release APK (ADB or file) | No: installing on an iPhone needs the $99 Apple account |
| How long the current base (Expo 54) can ship | Until Play's next target-API bump (API 37, expected 2027-08-31, inferred) | **Only until April 2027** (Apple then requires Xcode 27 / iOS 27 SDK; Expo 54 apps built with Xcode 27 crash at launch, no backport found) |
| Store cost | $25 once | $99 / year |
| Getting builds to testers | Play internal track: minutes, no review | TestFlight: internal fast, external needs Beta App Review |
| Platform-only work items | 13, 26, 35, 39 (all S or smaller) | 3, 4, 5, 6, 10, 36 (App Clip, App Group, Team ID, extensions, Xcode pin) |

Why not iOS first: with 1-5 weeks of account lead time plus ~3 weeks of
engineering, an iOS v1 from the current base would land around February 2027
and could be updated for only ~2 months before it needs the sync anyway. Doing
the sync first and then iOS avoids doing the iOS native work twice. After the
sync, Xcode 27 runs on this Mac, so local iOS simulator work becomes possible
too (inferred until tried).

Android notes:
- **Sideloading:** Google's developer verification started on 2026-09-30 for
  certified devices in Brazil, Indonesia, Singapore and Thailand only; it rolls
  out globally "in 2027 and beyond" with no India date yet. Until then a
  sideloaded test APK installs normally in India; ADB installs keep working
  either way. The Play organization account covers verification.
- If most CoSeeker users are in India, Android is also the large majority of
  their phones (inferred; check the coseeker.app web analytics if available).

**Scope split of the section 4 work list.** iOS-only: 3, 4, 5, 6, 10, 36 (and
the iOS halves of 8, 9, 25). Android-only: 13, 26, 35, 39 (and the Android
halves of 8, 9, 16, 23, 25). Everything else is shared and is done once in the
Android phase, including the Bluesky+ dynamic icons (item 7 bundles Android
icons too). Decisions that only matter for iOS (App Clip, Apple Team ID, App
Group) can wait.

---

## 2. How the pieces fit together today

```
                   EXPO_PUBLIC_BRAND=coseeker
                              |
        +---------------------+----------------------+
        | native build time (Node)                   | runtime (JS bundle)
        v                                            v
  brands/coseeker/brand.js                    brands/coseeker/brand.ts
  (name, scheme, bundleId, appGroup,          (PDS, AppView, feeds, links,
   splash colors, webHost, extensions)         palette, logo, feature flags)
        |                                            |
  app.config.js  --- expo prebuild --->  ios/ + android/ (generated, gitignored)
        |                                            |
  eas build (cloud) ---> .ipa / .aab ---> eas submit ---> App Store / Play
```

- Web is multi-tenant (one bskyweb Go server serves coseeker.app, k4m2a.app,
  maanav.net by hostname). Native is one binary per brand: own bundle id,
  icons, signing, push credentials.
- `ios/` and `android/` are generated by `expo prebuild` (Continuous Native
  Generation) and are gitignored. All native customization lives in
  `app.config.js`, `plugins/` (config plugins) and `modules/` (native code).
- `app.config.js` defaults the brand to `bluesky`, while the JS runtime
  defaults to `coseeker` (`src/brand/registry.ts:24`). No `eas.json` profile
  sets `EXPO_PUBLIC_BRAND`. A build that forgets the variable gets Bluesky's
  native identity (bundle id, scheme, applinks) with CoSeeker's JS; an
  `eas update` that forgets it keeps CoSeeker JS but evaluates the bluesky app
  config (Bluesky's EAS project), so it fails or targets the wrong project.
  **Every CoSeeker build and OTA must set `EXPO_PUBLIC_BRAND=coseeker`**;
  ideally `app.config.js` throws when it is unset on EAS. (`brands/README.md`
  and `BRAND_SYSTEM.md` still say the runtime default is bluesky - stale since
  commit 61a2d7f54.)

### What a CoSeeker native app talks to

| Service | Operator | Works for CoSeeker native? | Notes |
| --- | --- | --- | --- |
| PDS `coseeker.org` (accounts, posts, blobs, email) | K4M2A | Yes | Invite-only. SMTP must work (email verification, account deletion). Blob limit 100 MB vs client 300 MB video. |
| AppView `api.bsky.app` (feeds, profiles, notifications list) | Bluesky | Yes | Same as CoSeeker web today. |
| Chat / DMs `api.bsky.chat` | Bluesky | Yes | Off-protocol, Bluesky-run. No DM push for us. |
| Video `video.bsky.app`, GIFs `gifs.bsky.app`, link cards `cardyb.bsky.app`, embeds | Bluesky | Yes (verified live) | No published third-party usage terms for some. |
| Moderation (labeler, reports, appeals) | Bluesky | Partly | Reports reach Bluesky; **CoSeeker never sees them**. Not sufficient alone for store policy. |
| Push (`registerPush` -> Bluesky "courier") | Bluesky | **No** | Courier only holds Bluesky's APNs/FCM credentials. |
| OTA updates `updates.bsky.app` ("denis") | Bluesky | **No / dangerous** | Closed source; we cannot publish to it. Must be replaced or disabled. |
| Analytics `events.bsky.app`, GrowthBook flags | Bluesky | Works, but should not | Sends device/session ids + DID to Bluesky; Bluesky's flags toggle our features. Same code runs on web, so coseeker.app web probably already sends this unless Coolify sets `EXPO_PUBLIC_METRICS_API_HOST` (unchecked) - the privacy-policy gap may already be live. |
| Geolocation `ip.bsky.app`, app-config / live-events workers | Bluesky | Yes | IP shared with Bluesky on each launch; disclose or replace. |
| Find contacts (phone + contact upload) | Bluesky | Works, but should not | Should be disabled for CoSeeker. |
| Age assurance (KWS) | Bluesky | Yes, with caveats | Redirect returns to bsky.app; only in regulated regions. |

---

## 3. What a CoSeeker build looks like today (verified dry-run)

`EXPO_PUBLIC_BRAND=coseeker expo prebuild --clean --no-install` was run in a
scratch copy (Node 22 via `./node_modules/.bin/expo`; `npx expo` refuses
because `package.json` `devEngines` requires Node 24). It exits 0 for both
platforms. The generated projects contain:

- Xcode targets: `CoSeeker`, `BlueskyNSE`, `Share-with-Bluesky`, `BlueskyClip`
  (same as Bluesky).
- Bundle ids `TODO.coseeker.app`, `TODO.coseeker.app.BlueskyNSE`, ... and
  Android `applicationId`/namespace `TODO.coseeker.app`.
- App Group `group.app.bsky` on every target (the plugins overwrite
  `brand.iosAppGroup`, which `app.config.js:132` also passes as a string
  instead of an array). App Group ids are unique across Apple teams, so our
  team cannot register Bluesky's.
- `DEVELOPMENT_TEAM = B3LX46C5HS` (Bluesky's Apple team) on the extension
  targets.
- **Bug specific to non-Bluesky brands:** because the App Clip target dir
  `BlueskyClip` sorts alphabetically before `CoSeeker`, Expo picks the wrong
  iOS source root. The main app's entitlements and notification sound land in
  `ios/BlueskyClip/` (Xcode would fail on a missing `CoSeeker/dm.*` resource -
  inferred). Gating the App Clip plugin off fixes it (verified).
- EAS credential mapping (simulated with the same function EAS uses): the brand
  declares `Share-with-CoSeeker`, which is never generated ->
  `Could not find target 'Share-with-CoSeeker'`; `BlueskyNSE` and
  `BlueskyClip` get no provisioning profiles. **An EAS iOS build fails today.**
- `EXUpdatesURL = https://updates.bsky.app/manifest` with Bluesky's
  code-signing certificate, enabled in production/testflight builds.
- 11 Bluesky+ alternate app icons; Bluesky butterfly app icon; Bluesky blue
  notification color `#1185fe`; NSE named "Bluesky Notifications".
- Android: `targetSdk 35` (Play needs 36); `google-services.json` from the
  example still has `package_name xyz.blueskyweb.app` (Gradle's
  google-services plugin rejects a mismatched package - inferred).

Everything brand-driven already works: app name `CoSeeker`, scheme
`coseeker`, Android autoVerify host `coseeker.app`, permission strings, share
intent filters, notification channels.

---

## 4. Required changes (the work list)

Effort: XS < 2h, S < 1 day, M 1-3 days, L > 3 days. "Block" = must be done
before a v1 store submission.

### 4.1 Native identity, iOS targets, signing (code + config)

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 1 | Fill CoSeeker identity: `owner` (Expo org), `bundleId`/`androidPackage` (proposed `app.coseeker`), `iosAppGroup` (`group.app.coseeker`), `associatedDomains: ['applinks:coseeker.app']`. Identifiers are **permanent** after first upload. | `brands/coseeker/brand.js` | XS | Yes |
| 2 | Add `easProjectId` to `BrandConfig`; bluesky keeps `55bd077a-...`; `app.config.js:454` reads `brand.easProjectId`. Create the EAS project with `EXPO_PUBLIC_BRAND=coseeker npx eas-cli init` and paste the id (dynamic config can't be auto-written). | `brands/types.d.ts`, `brands/*/brand.js`, `app.config.js` | S | Yes |
| 3 | App Clip: apply `withStarterPackAppClip` only for the bluesky brand (it is a WebView of bsky.app; also causes the wrong-source-root bug). Gate it **inside the plugin file**, not by wrapping `app.config.js:303` - upstream deleted the neighbouring lines, so wrapping there creates a merge conflict (verified by trial merge). | `plugins/starterPackAppClipExtension/withStarterPackAppClip.js` | XS | Yes |
| 4 | App Group: pass `brand.iosAppGroup` into the share / NSE / clip plugins instead of the literal; fix `app.config.js:132` to an array; write an `AppGroupIdentifier` Info.plist key and read it in Swift in the 5 places that hardcode `group.app.bsky` (NSE, share extension, background-notification handler, SharedPrefs x2). Partial replacement silently breaks app<->extension data sharing (Eurosky hit this). | `plugins/*/withAppEntitlements.js`, `withExtensionEntitlements.js`, `modules/**.swift` | S | Yes |
| 5 | Team ID: replace `B3LX46C5HS` with `config.ios.appleTeamId` (from `EXPO_APPLE_TEAM_ID`, set in the `production-coseeker` profile env), omit when unset. All three sites per file, including the `addTargetAttribute` call with no target argument (it stamps the main app target). | `plugins/*/withXcodeTarget.js` | XS | Yes |
| 6 | Extension list must match generated targets. Minimal-diff (Eurosky-proven): keep internal target names, set coseeker `appExtensions` to `Share-with-Bluesky` (+ `BlueskyNSE` only if push ships). Cleaner alternative: make plugin target name brand-driven and decouple it from the `modules/<name>` source dir. Include the NSE plugin only when the brand has push. | `brands/coseeker/brand.js`, `app.config.js:310-311`, plugins | S | Yes |
| 7 | Bluesky+ dynamic app icons: include `@bsky.app/expo-dynamic-app-icon` only for bluesky (it bundles 11 Bluesky icons into the binary). The settings entry is already internal-only (`IS_INTERNAL`), so store users never see it. | `app.config.js:357-418` | XS | Yes |
| 8 | Notification accent color from brand (`#1185fe` today); NSE display name `${name} Notifications`. | `app.config.js:292`, `plugins/notificationsExtension/withExtensionInfoPlist.js:24` | XS | No |
| 9 | Android settings intent uses `xyz.blueskyweb.app` -> `Application.applicationId`; iOS notification-settings callback opens `bluesky://` -> read scheme from Info.plist. | `src/screens/Settings/NotificationSettings/index.tsx:107`, `modules/expo-bluesky-swiss-army/ios/NotificationSettings/*.swift:33` | XS | No |
| 10 | MMKV: no action needed. Nothing pins MMKV today (it floats via `>= 1.3.3`). MMKVCore 2.4.1 failed to compile on Xcode 26 (Blacksky hit it), but 2.4.2 (2026-08-21) fixed it and is what a fresh `pod install` resolves. Optional guard: add both `MMKV` and `MMKVCore` to `extraPods`. | `app.config.js:272-279` | - | No |

### 4.2 Links, sharing, deep links

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 11 | Linking prefixes: add `${brand.scheme}://` and `https://${brand.webHost}` (today only bsky://, bluesky://, https://bsky.app - React Navigation ignores URLs with no matching prefix, verified). | `src/Navigation.tsx:782` | XS | Yes |
| 12 | `parseLinkingUrl` only fixes up `bluesky://`; generalize to any custom scheme. Without it `coseeker://intent/compose` (iOS share extension), chat invites, verify-email and age-assurance intents are dropped (verified with WHATWG URL parsing). Update the unit test. | `src/lib/parseLinkingUrl.ts` | XS | Yes |
| 13 | Android "share to CoSeeker" re-dispatches an implicit `bluesky://intent/compose` -> goes to the Bluesky app if installed, else uncaught `ActivityNotFoundException`. Make the intent explicit to our own package (`setPackage`) and read the scheme from manifest meta-data. | `modules/expo-receive-android-intents/.../ExpoReceiveAndroidIntentsModule.kt:66,138,189` | S | Yes |
| 14 | Hardcoded `https://bsky.app` in share/copy URLs: invite-friends QR/share, invite scanner, chat-invite copy, search share, contacts invite text. Use `BSKY_APP_HOST` (already = `https://coseeker.app`). | `src/features/inviteFriends/urls.ts:21`, `InviteScannerScreen.tsx:46`, `dms/ChatInvite/Root.tsx:98`, `screens/Search/Shell.tsx:489`, `contacts/screens/ViewMatches.tsx:578` | S | Should |
| 15 | Starter-pack sharing shortens via `go.bsky.app` which redirects to bsky.app. For non-bluesky brands return the long `https://coseeker.app/start/...` link. | `src/state/queries/shorten-link.ts` | XS | Should |
| 16 | Serve brand-aware `/.well-known/apple-app-site-association` (`<TEAMID>.app.coseeker`) and `/.well-known/assetlinks.json` (package + Play App Signing SHA-256 + upload-key SHA-256) from bskyweb for host `coseeker.app`. Today both 404 live, and bskyweb only serves Bluesky's files behind `BSKY_CANONICAL_INSTANCE` (**never enable that flag on Coolify**). Not a store blocker; needed for links to open the app. | `bskyweb/cmd/bskyweb/server.go:263-271`, `brand.go` | S | No |
| 17 | `coseeker.app/download` 302s to **Bluesky's** App Store / Play listing (verified live); `brand.links.download` is bsky.app. Make brand-aware once store ids exist. | `bskyweb/cmd/bskyweb/server.go:514-525`, `brands/coseeker/brand.ts:245` | S | Should |
| 18 | PDS confirmation emails contain a `https://bsky.app/intent/verify-email` button (stock template), which opens Bluesky, not CoSeeker - and unconfirmed coseeker.org accounts cannot post, so every new user hits this. Set `PDS_EMAIL_DISABLE_CONFIRMATION_LINK=true` on coseeker.org (users type the code) or patch the template to coseeker.app. | coseeker.org PDS env | XS | Should (before launch) |

### 4.3 OTA updates

The binary bakes in the update URL and certificate. Today a CoSeeker
production build would poll `updates.bsky.app` (verified live: it answers
`noUpdateAvailable` with channel / build-number filtering) and accept only
bundles signed with Bluesky's private key. Bluesky's server ("denis") is closed
source; we cannot publish to it or self-host it.

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 19 | Add `updatesUrl?` / `updatesCodeSigningCertificate?` to brand config (bluesky keeps today's values). `UPDATES_ENABLED` also requires `brand.updatesUrl`. **Never ship `code-signing/certificate.pem` or updates.bsky.app in a CoSeeker binary.** | `app.config.js:36-41,229-243`, `brands/*/brand.js` | S | Yes |
| 20 | Gate the `apply-ota` deep-link intent behind `IS_INTERNAL`. | `src/lib/hooks/useIntentHandler.ts:85-93` | XS | Should |

OTA options (decide before the first store binary - a binary built with OTA
off can never be hot-fixed):

| Option | Cost | Signing | Used by |
| --- | --- | --- | --- |
| Off for v1 | 0 | n/a | Eurosky mu |
| EAS Update (Expo hosted), `https://u.expo.dev/<projectId>` | Free up to 1,000 MAU (hard cap); Starter $19/mo for 3,000 MAU | Code signing only on Production plan ($199/mo) | Graysky |
| Self-hosted xprem (ex expo-open-ota, MIT, Go) on Coolify | Server only | Own key | Blacksky |

**Recommendation:** EAS Update, unsigned, on the free/Starter plan for v1
(cheap insurance for JS hotfixes); move to self-hosted xprem if MAU > 1,000 or
signed updates are wanted. **Every `eas update` must run with
`EXPO_PUBLIC_BRAND=coseeker EXPO_PUBLIC_ENV=production`** - on SDK 54
`eas update` does not read `eas.json` build env; without the brand it
evaluates the bluesky app config (wrong EAS project / runtime). Note: Expo's
free plan is meant for pre-revenue / non-commercial projects (Acceptable Use
Policy).

### 4.4 Data flows to Bluesky, privacy, features

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 21 | Push registration: add `brand.push.serviceDid` (bluesky = `did:web:api.bsky.app`). When null, skip permission prompts and `registerPush` entirely (today CoSeeker device tokens + DIDs would be stored by Bluesky under `appId 'xyz.blueskyweb.app'`). Use `Application.applicationId` as appId. Hide push toggles when push is off. | `src/lib/notifications/notifications.ts:39-53,329-357`, `src/lib/constants.ts:253-255` | S | Yes |
| 22 | Analytics / feature flags: `METRICS_API_HOST`, `GROWTHBOOK_*` fall back with `\|\|` to Bluesky's `events.bsky.app` and client key `sdk-7gkUkGy9wguUjyFe` - an empty env var cannot turn them off. Add a real off switch per brand (skip GrowthBook init, no-op metrics) or point at our own collector. Verified effect of turning GrowthBook off: only 3 gates change for CoSeeker users - `search_v2:enable`, `advanced_search_v2:enable` and `notifications:expanded_profile_card:enable` go from true to false (old search UI). Ship those 3 as static brand defaults if we want to keep them. | `src/env/common.ts:87-103`, `src/analytics/**`, `src/App.tsx:126` | S | Yes |
| 23 | Find contacts (phone verification + contact upload to Bluesky's AppView) is enabled on native in 13 countries incl. the US. Add `brand.features.findContacts=false` for coseeker and gate the UI entry points (Settings, profile followers banner, NUX announcement). **Keep** the `expo-contacts` plugin (the native module stays linked, and removing the iOS purpose string risks an upload rejection, ITMS-90683); on Android add `READ_CONTACTS`/`WRITE_CONTACTS` to `blockedPermissions`. | `src/screens/Settings/Settings.tsx:211-222`, `src/view/com/profile/ProfileFollowers.tsx:170`, `src/components/dialogs/nuxs/FindContactsAnnouncement.tsx` | S | Yes* |
| 24 | Minimum age: CoSeeker ToS says 18+, app signup allows 13+. Add a brand minimum signup age (18). | `src/screens/Signup/StepInfo/index.tsx:81-89`, `src/ageAssurance/const.ts:11` | S | Yes |
| 25 | iOS location usage strings are generic (`expo-location` added without strings) - add purpose strings; block `WRITE_CONTACTS` (and maybe `ACCESS_FINE_LOCATION`) via `android.blockedPermissions`. | `app.config.js:425-431` | XS | Should |
| 26 | Android media permissions (verified via introspect): the manifest gets `READ_MEDIA_IMAGES/VIDEO/AUDIO`, `READ_MEDIA_VISUAL_USER_SELECTED`, `READ_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW` (from the auto-applied `expo-media-library` plugin and the Expo template). Play blocks any release with `READ_MEDIA_IMAGES/VIDEO` until a declaration is approved, and an honest declaration would be weak (the app never reads the library broadly; pickers need no permission). Fix: `android.blockedPermissions` for those 7 (keep `WRITE_EXTERNAL_STORAGE` - needed for saves on Android 7-12) **plus** JS changes in the same native build, else picking and "Save image" break on Android 13+: `usePermissions.ts` (skip media-library gates on Android), `save-image.ts` and `OpenCameraBtn.tsx` (`writeOnly: true`, `saveToLibraryAsync`), `manip.ts` (drop the Android "Bluesky" album code). Then run a device matrix (API 24-36) and check the AAB manifest with bundletool. | `app.config.js`, `src/lib/hooks/usePermissions.ts`, `src/lib/media/save-image.ts`, `src/lib/media/manip.ts`, `src/view/com/composer/photos/OpenCameraBtn.tsx` | S + test | Yes |
| 27 | Raise coseeker.org `PDS_BLOB_UPLOAD_LIMIT` to >= 300 MB (or cap video size per brand). | PDS env | XS | No |
| 28 | Signup handle check calls a Bluesky-entryway-only API on coseeker.org (401, degrades gracefully). Optional fix. | `src/state/queries/handle-availability.ts` | XS | No |

\* Items 22-24 are blocking **assuming the recommended answers** (analytics
off, contacts off, 18+). If you decide otherwise they become privacy-label and
policy disclosure work instead of code.

### 4.5 Branding, assets, licensing

Upstream added `ASSETS.md` (Aug 2026, after our fork point) stating these are
**not** covered by the MIT license and forks must replace them:

- the landing illustration (`assets/splash/illustration-mobile*.png`,
  commissioned art, exclusive license - byte-identical in our fork, rendered
  for every brand by `src/view/com/auth/SplashScreen.tsx`);
- the Central (Iconists) UI icon set (`assets/icons/`, and the same glyphs in
  `src/components/icons/*.tsx`, ~158 components);
- all Bluesky marks (app icons, splash, favicon, `logo.png`, notification
  icon, default avatar), `kawaii` art, `assets/images/`.

Bluesky's trademark policy (2026-05-15): no "Bluesky" in the product name or
icon; "built on the AT Protocol / compatible with Bluesky" statements are fine.
Apple 4.1 (copycats) also applies.

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 29 | Per-brand native assets: `app.config.js` uses fixed `./assets` paths. Add an `asset(rel)` helper that prefers `brands/<id>/assets/<rel>` (prototyped in scratch, bluesky output unchanged). For JS-bundled images (iOS JS splash, landing illustration, QR logo) add image fields to `brand.ts` (static `require`s) and read them at the call sites. **Do not edit `metro.config.js`** - upstream deleted it (now `metro.config.ts`), so any edit becomes a modify/delete conflict; also avoid further `src/Splash.tsx` edits (upstream rewrote it). | `app.config.js`, `brands/*/brand.ts` | M | Yes |
| 30 | Produce CoSeeker assets (list in section 8.4). Note the earth globe SVG is photo-realistic (6,047 paths) - fine for a full-color layer / splash, unusable for monochrome / notification icons; a flat glyph is needed. Its license/provenance must be confirmed. | `brands/coseeker/assets/` | design | Yes |
| 31 | iOS JS splash logo color is hardcoded (`#fff`/`#0F1824`) - invisible on CoSeeker's white/black splash. Android splash logo is white on a white light-mode background. | `src/Splash.tsx:187`, `app.config.js:330-356` | S | Yes |
| 32 | UI icon set: ASSETS.md says Bluesky's Central (Iconists) license does not pass to forks; any right must come from Iconists. Verified: 149 of 158 `src/components/icons/*.tsx` contain the same Central path data (~363 import sites). Buying a Central license ($79-$1,999) most likely does not allow keeping the paths in our **public** repo, so the realistic route is swapping to an openly licensed set (Phosphor - Eurosky; Lucide/Tabler - Blacksky). | `src/components/icons/**`, `assets/icons/` | L | Yes (license) |
| 33 | Replace user-visible "Bluesky" copy on screens reviewers will open (~33 strings: takedown screen "Bluesky Social Terms of Service", camera/location prompts, privacy note, delete-account FAQ link, contacts invite text, status page link). | various | M | Should |
| 34 | Add an "Open source licenses" screen (keep MIT notice "Copyright 2023-2026 Bluesky Social PBC" + third-party notices); port upstream `ASSETS.md`/`NOTICE.md`; add a guard so upstream syncs don't bring restricted assets back. | `src/screens/Settings/AboutSettings.tsx` | S | Should |

### 4.6 Android / iOS platform requirements

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 35 | `targetSdkVersion: 36`, `buildToolsVersion: '36.0.0'` (Play requirement since 2026-08-31; the extension window ended 2026-11-01, so it is now a hard block for new apps and updates). Copy upstream's exact 2-line change (PR #11576) - bumping only targetSdk creates a merge conflict. Test edge-to-edge / back on Android 16. | `app.config.js:282-283` | XS + test | Yes |
| 36 | Build iOS with **Xcode 26.x** (App Store requirement since 2026-04-28; 26.2+ if we add the age-range API). **Not Xcode 27**: Expo 54 apps crash at launch when built with it (UIScene requirement; fix only in Expo 57.0.23+, no Expo 54 backport found 2026-12-04). **Apple confirmed (2026-09-09) that from April 2027 uploads must use the iOS 27 SDK**, so this item only matters if iOS ships before the upstream sync - not the recommended path (section 1). Pin the EAS image, e.g. `macos-tahoe-26.4-xcode-26.4` (Xcode 26.4, what upstream CI used; it is the sdk-56 default alias but can be pinned explicitly). | `eas.json` | XS | Yes |

### 4.7 Build config (eas.json)

| # | Change | Effort | Block |
| --- | --- | --- | --- |
| 37 | Append fork-only profiles (don't edit upstream ones): build `production-coseeker` extends `base`, `env {EXPO_PUBLIC_BRAND: coseeker, EXPO_PUBLIC_ENV: production}`, `channel: production` (if OTA), iOS `resourceClass: medium`, pinned Xcode 26 image, `autoIncrement`; submit `production-coseeker` with CoSeeker's `ascAppId` and Android track `internal`. **pnpm (verified blocker):** sdk-54 EAS images ship pnpm 10.14/10.16, which fail on our pnpm-11 lockfile (`ERR_PNPM_BROKEN_LOCKFILE`), so every cloud build fails today. Set `"pnpm": "11.28.3"` (any >= 11.23; 11.9-11.22 have an install-never-exits hang bug) in the profile or `base`. Simulated locally with Node 24.15: frozen install succeeds, patches and build scripts run. | XS | Yes |
| 38 | Before each cloud build **and each `eas update`**: `pnpm intl:compile` (postinstall skips it on CI; output is gitignored), CoSeeker `google-services.json` and a production `.env` at repo root (`.easignore` uploads them). Don't copy `.env.example` as-is (it sets debug logging); set `EXPO_PUBLIC_RELEASE_VERSION`, `EXPO_PUBLIC_BUNDLE_IDENTIFIER` (git sha), `EXPO_PUBLIC_BUNDLE_DATE` like upstream CI does; no Bluesky Sentry / bitdrift / GCP keys. | process | Yes |

### 4.8 Additional items (from the final review)

| # | Change | Where | Effort | Block |
| --- | --- | --- | --- | --- |
| 39 | **Android 16 KB page size:** (deadline re-confirmed 2026-12-04 in Google's docs: updates that don't support 16 KB are blocked from 2027-02-01) all native libs pass (RN/Hermes from source, mmkv, reanimated, bitdrift, Sentry 7.22, ML Kit, Fresco verified) **except** `libavif_android.so`: expo-image 3.0.11 -> Glide `avif-integration` 4.16.0 -> `avif 0.11.1` (2023), very likely not 16 KB aligned. Fix: small fork-only config plugin adding `implementation 'org.aomedia.avif.android:avif:1.1.1.14d8e3c4'` to `android/app/build.gradle` (Gradle picks the higher version; confirmed working with Glide 4.16 in glide#5433). Play hard-blocks non-compliant updates from 2027-02-01 and already warns. Verify on the first AAB with `bundletool` + AOSP `check_elf_alignment.sh`. | new `plugins/withAndroidAvif16kbPlugin.js`, `app.config.js` | XS | Yes |
| 40 | (If decision B6 = cherry-pick) Texas age-range: cherry-pick upstream PR #9564 (`expo-age-range` 0.2.18 on SDK 54, Swift patch, `declared-age-range` entitlement); gate signup/launch for under-18s. Needs Xcode 26.2+ image. | upstream #9564 | S-M + device test | Conditional |
| 41 | (If decision B7 includes Ozone) add `brand.moderation.labelerDid`; append it to `AtpAgent.configure({appLabelers})` and to report targets; route takedown appeals for coseeker.org accounts to it. Plus deploying Ozone (service DID, labeler record, hosting). | `src/state/session/moderation.ts:41`, `src/components/moderation/ReportDialog/**`, `src/screens/Takendown.tsx` | S (+ ops) | Conditional |
| 42 | No way to request an invite on native: `brand.welcomeModal.requestInviteUrl` is only used by the web WelcomeModal. Add a "Request an invite" link on native signup/login so store users aren't stuck; mention it in review notes. | `src/screens/Signup/**`, `src/screens/Login/**` | S | Should |
| 43 | Gate or replace Bluesky-branded NUX announcement dialogs (`src/components/dialogs/nuxs/*`) and the bsky.social `blogUrls` in the coseeker brand. | `src/components/dialogs/nuxs/*`, `brands/coseeker/brand.ts` | S | Should |
| 44 | **Order of `eas init`:** because `app.config.js:454` hardcodes Bluesky's projectId, first land item 2 with the coseeker `easProjectId` unset (and `app.config.js` omitting `extra.eas.projectId` when unset), with `brand.owner` already set to the real Expo org; then run `EXPO_PUBLIC_BRAND=coseeker eas init` and commit the id. | `app.config.js:454` | XS | Yes |
| 45 | Web starter-pack landing hardcodes Bluesky's App Store / App Clip meta and Play link; make brand-aware once store ids exist (with item 17). | `src/screens/StarterPack/StarterPackLandingScreen.tsx:366-367`, `src/lib/strings/starter-pack.ts:69` | XS | Should |
| 46 | Before each submission: binary audit - grep the exported JS bundle for `updates.bsky.app`, `events.bsky.app`, `xyz.blueskyweb.app`, `group.app.bsky`, "Bluesky"; inspect the `.ipa` Info.plist / entitlements / extensions; `bundletool dump manifest` on the `.aab` (permissions, no `AD_ID`, package names). | process | XS | Yes |

---

## 5. Push notifications (deep dive)

**How it works today (verified in code + atproto source).** On release builds
the app gets a raw APNs / FCM device token and calls
`app.bsky.notification.registerPush` on the user's PDS with
`serviceDid = did:web:api.bsky.app`, `appId = 'xyz.blueskyweb.app'`. The PDS
forwards to Bluesky's AppView, which hands the token to **courier**, Bluesky's
private push sender. Courier can only push with Bluesky's APNs key and Firebase
project, so a CoSeeker binary (different bundle id / Firebase project) can never
receive anything. Bluesky has confirmed there is no third-party push support
(atproto discussions #1914, #4795 - still true in Sept 2026).

**What we can build.** The reference PDS already routes `registerPush` to
*any* service named in `serviceDid` (resolves its DID doc, `#bsky_notif`
service). So:

```
app --registerPush(serviceDid=did:web:push.coseeker.app, appId=app.coseeker)--> coseeker.org PDS
PDS --service-auth JWT--> push.coseeker.app (our service; stores DID -> device tokens)
Jetstream (public firehose) --likes/replies/mentions/quotes/follows/reposts--> our service
our service --APNs (.p8, topic=app.coseeker) / FCM HTTP v1--> devices
```

- Best reusable code: **DracoBlue/atproto-push-gateway** (MIT, Go, Docker):
  did:web + JWT verification, Jetstream consumer, APNs/FCM/Expo senders,
  SQLite, block suppression. Needs two small patches to match this app's
  payload contract (custom keys top-level in APNs payload; Android data-only
  `title`/`message` fields). Alternative: Graysky's `apps/push-notifs` (MIT,
  TS, uses Expo push tokens - would need app changes).
- Exact payload contract the app expects (from `modules/BlueskyNSE`,
  `useNotificationHandler.ts`, the Android background handler): iOS
  `aps.alert{title,body}`, `mutable-content:1`, top-level `reason`, `uri`,
  `subject`, `recipientDid`; Android data-only strings `title`, `message`,
  `reason`, `uri`, `subject`, `recipientDid`.
- Prefer direct APNs/FCM over Expo Push Service (Expo nests data under
  `body`, which breaks the NSE and tap routing).
- Credentials: APNs auth key (.p8, Production) from our Apple team; Firebase
  project + service account; real `google-services.json`.

**Limits.** A Jetstream-based gateway cannot see DMs (chat is Bluesky's
off-protocol service), mutes, per-reason push preferences or AppView
moderation filtering. A higher-fidelity design is possible only because we run
the PDS (a sidecar could use PDS-held account keys to call
`listNotifications` / chat `getLog` as the user) - but that means reading
users' DMs server-side; it needs a privacy review and is unverified against
Bluesky's rate limits.

**Without push (v1):** nothing breaks. The Notifications tab and unread badge
poll while the app is open; chat polls while open. App Review guideline 4.5.4
does not require push. We must still stop registering with Bluesky and not
prompt for permission (item 21).

**Effort:** no-push v1 cleanly: 0.5-1 day. Gateway push: ~1-1.5 weeks (app
changes, fork + patch gateway, deploy on Coolify with TLS and did.json, Apple
key + Firebase, device QA on TestFlight / Play internal). DM push: +1.5-3
weeks and a privacy decision. Running cost ~0 (APNs/FCM free, existing host).

---

## 6. Build and release pipeline

**How Bluesky does it (verified):** `eas build --local` on paid GitHub larger
runners (macOS 26 xlarge, Linux 32-core), `eas submit`, OTA via the private
denis server. In our fork all build/submit workflows are guarded by
`github.repository == 'bluesky-social/social-app'` and skip; **PR Comment
Trigger** (OTA deploy) and **Nightly Update Source Languages** are not
guarded (see v2).

### v1 - manual, EAS cloud, from your Mac (recommended)

Android first (section 1): run the Android half of steps 2-8 now; the iOS
half comes after the upstream sync. Before the Play account exists, test with
a locally built release APK (section 10).

No Xcode or Android SDK needed (and on macOS 27 Xcode 26 cannot run anyway);
only Node 24.15+ and pnpm >= 11.23 (e.g. 11.28.3 - consider bumping
`devEngines.packageManager` so local and EAS match).

1. Land the code/config changes from section 4.
2. `EXPO_PUBLIC_BRAND=coseeker npx eas-cli@latest init` (under the Expo org in
   `brand.owner`; see item 44 for the required order); paste the printed
   projectId into `brands/coseeker/brand.js`.
3. `pnpm install && pnpm intl:compile`; place CoSeeker `google-services.json`
   and `.env`.
4. Create the App Store Connect app record (bundle id `app.coseeker`) and the
   Play Console app (package `app.coseeker`).
5. `EXPO_PUBLIC_BRAND=coseeker npx eas-cli build -p ios --profile production-coseeker`
   - log in with the Apple ID; EAS creates the distribution certificate, the
   provisioning profiles per target, registers the App Group and syncs
   capabilities (App Groups, Associated Domains, Push, Communication
   Notifications, Increased Memory Limit, Extended Virtual Addressing).
   Verified in eas-cli source: all six are auto-synced, provided the first run
   is interactive with an Apple ID login and the App Group is one our team
   owns (item 4).
6. Same with `-p android`; EAS generates the upload keystore - **back it up**
   (`eas credentials`) and enroll in Play App Signing.
7. `eas submit -p ios --profile production-coseeker --latest` -> TestFlight
   (internal testers must be App Store Connect users; external testers need
   Beta App Review + test info) -> App Review. For non-interactive submits
   create an App Store Connect API key and upload it to EAS. Android: invite a
   GCP service account with release rights in Play Console (Users &
   permissions; enable the Play Android Developer API) and upload its JSON key
   to EAS, then `eas submit -p android ... --latest` -> internal track.
   Expo's docs (July 2026) say the first submit now works via the API (the app
   record from step 4 must exist); if Play answers "Only releases with status
   draft may be created on draft app", use `releaseStatus: draft` or upload
   the first AAB manually. Then closed test -> production.
8. OTA (if enabled): `EXPO_PUBLIC_BRAND=coseeker EXPO_PUBLIC_ENV=production npx eas-cli update --channel production --message <sha>` - JS-only changes only.

Versioning: store version = `package.json` version (CoSeeker would launch as
1.127.0 unless we add a brand override); build numbers are remote per EAS
project (start fresh). `runtimeVersion` policy is `appVersion`: **every native
change needs a version bump**, otherwise old binaries accept incompatible OTAs.

Build time risk: iOS (and Android production) build React Native from source
(required by our RN patches). Free EAS plan has a 45-min timeout on medium
workers; if hit, Starter ($19/mo, 2h timeout) is cheaper than local toolchains.

### v2 - automated (after v1 shipped once)

- Disable upstream workflows via `gh workflow disable` (no file edits, avoids
  merge conflicts): Build and Submit iOS/Android, Bundle and Deploy EAS
  Update, Nightly Build, Sync to internal repo, build-and-push-*,
  **Nightly Update Source Languages (currently fails every night in the fork:
  it pushes to protected main and to Bluesky's Crowdin)**, **PR Comment
  Trigger (unguarded, would try to OTA to updates.bsky.app)**.
- Add fork-only workflows guarded by `github.repository == 'k4m2a/social-app'`
  on ubuntu-latest: `coseeker-build.yml` (EAS build + auto-submit with an Expo
  robot `EXPO_TOKEN`) and `coseeker-ota.yml` (`eas fingerprint:compare`
  against the store build as a native-change gate, then `eas update` with the
  brand env).
- Secrets hygiene: the repo is **public**; `.gitignore` does not cover `*.pem`
  or `credentials.json`. Keep signing keys and downloaded credentials outside
  the repo.

---

## 7. Accounts, costs, lead times

| Item | Cost | Lead time | Notes |
| --- | --- | --- | --- |
| D-U-N-S number for K4M2A Foundation | Free | Up to 30 days | Needed for org accounts on both stores. |
| Apple Developer Program (organization) | $99/yr (nonprofit fee waiver possible, eligibility for India unclear) | Days to weeks | Needs legal entity, signatory, website, domain email. Seller name shown = legal entity. |
| Google Play Console (organization) | $25 once | Days | Personal accounts created after 2023-11-13 must run a 12-tester / 14-day closed test (+ up to ~7 days production-access review) and verify a device; org accounts are not subject to it (verified by the policy's scoping). Play Console identity verification also satisfies Android developer verification (rolling out globally in 2027). |
| Expo / EAS (organization + project) | Free; Starter $19/mo if needed | Minutes | Free: low-priority queue, 45-min build timeout, 1,000 update MAU. |
| Firebase project | Free (Spark) | Minutes | Optional for v1: without push, copy `google-services.json.example` with `package_name` set to our package. A real project is needed only when push ships. |
| Push gateway hosting | ~0 (existing Coolify) | - | Only when push ships. |
| Optional: Iconists Central license | Paid | - | Only if we keep Bluesky's UI icon look instead of swapping sets. |

Also declare **EU DSA trader status** in both consoles (apps without it are
removed from EU storefronts; free nonprofit app likely "non-trader" - legal
call).

---

## 8. Store submission checklist

### 8.1 Both stores - prerequisites

1. Legal entity confirmed, D-U-N-S, a single monitored support email (pages
   use both `contact@` and `support@` today - pick one).
2. Policy pages on coseeker.org (help / terms / privacy / guidelines exist and
   are mostly adequate). Gaps:
   - privacy policy must name **Bluesky Social PBC** as processor (AppView,
     DMs, video, GIFs, moderation, and analytics/geolocation if kept) and list
     device location, IP region, camera/mic/photos, push tokens, birth date,
     contacts/phone (if kept);
   - add an explicit "no tolerance for objectionable content or abusive users"
     clause;
   - publish `delete-account` page (Google requires a web deletion URL) and a
     `child-safety` (CSAE standards) page with a named contact - both are soft
     404s today;
   - guidelines claim in-app report categories mirror ours - they are
     Bluesky's.
3. Moderation operation (store policy + Bluesky's developer guidelines, which
   can cut off AppView access): monitored reports inbox, written SOP with
   <24h response target, PDS-admin takedown runbook, CSAM runbook (remove,
   preserve, report to authorities). Recommended: run our own **Ozone
   labeler** and add it as an app labeler for the coseeker brand so reports
   can reach us (today every report goes only to Bluesky; appeals of our own
   takedowns go to Bluesky too).
4. App Review demo account on coseeker.org (content, follows, a DM thread,
   non-expiring password, **confirmed email** - unconfirmed coseeker.org
   accounts cannot post) + 3 spare invite codes. Verify PDS SMTP works:
   in-app account deletion needs an emailed code (and also calls Bluesky
   chat's `deleteAccount` first - verify end to end on a test account).
   Invite-only is a low risk under guideline 3.2 (CoSeeker is a consumer
   network anyone can request an invite to); the real risk is 2.1 - no demo
   account means near-certain rejection. Login is not locked to coseeker.org,
   but a bsky.social user must pick "Custom" and type `bsky.social` (the app
   does not resolve the server from the handle) - say so in the review notes.

### 8.2 Apple

1. Enroll organization; sign Free Apps agreement; DSA trader status.
2. EAS registers bundle id + capabilities (section 6). App record "CoSeeker",
   category Social Networking.
3. Metadata: no "Bluesky" in name/subtitle/keywords/icon/screenshots;
   description may say "built on the AT Protocol". Support URL
   `https://www.coseeker.org/help.html`, privacy URL
   `https://www.coseeker.org/privacy.html` (the app's own links use
   `https://coseeker.org/...` without www - pick one canonical host
   everywhere). Also: App Review contact (name, phone, email), copyright
   line, price (free), country availability (from the Texas decision),
   release method (manual / phased).
4. App Privacy labels (final answers depend on analytics/contacts decisions):
   Contact info (email), User content (photos/videos, posts, DMs), Identifiers
   (user id; device id only if analytics kept), Usage data (if analytics),
   Coarse location, Diagnostics (only if Sentry), no tracking.
5. Age rating questionnaire (2025 system + mandatory social-media questions
   since Sept 2026): UGC, messaging, social media, unrestricted web access ->
   likely 16+; set 18+ to match ToS (note: 18+ apps are blocked in AU/BR/SG
   without adult confirmation).
6. Review notes: invite-only community on its own PDS; where report / block /
   mute / filters are; account deletion under Settings > Account; moderation
   contact; demo credentials + invite codes.
7. Screenshots: 6.9" iPhone 1320x2868 (iPad not needed: `supportsTablet:false`).

### 8.3 Google Play

1. Organization account, Play App Signing, Firebase app for the package.
2. AAB targeting API 36 -> internal -> closed -> production (staged rollout).
3. App content: privacy URL, App access (demo creds + invite code, no MFA),
   Ads: no, IARC rating, Target audience 18+, Data safety (+ deletion URL),
   Child Safety Standards declaration (CSAE URL + contact), Advertising ID: no
   (verify merged manifest), foreground service declaration for
   `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (from `@bsky.app/video`), photo/video
   permission declaration or blocked permissions (item 26).
4. Listing: 512x512 icon, 1024x500 feature graphic, >= 4 phone screenshots
   (1080x1920+), contact email and website, country availability, staged
   rollout percentage, tester list (emails or a Google Group) for internal
   testing.

### 8.4 Assets to produce (under `brands/coseeker/assets/`, mirroring `assets/` names)

1. `app-icons/ios_icon_default.icon/` - Icon Composer bundle (Xcode 26).
   `ios_icon_testflight.icon/` only if we add a CoSeeker testflight profile
   (`EXPO_PUBLIC_ENV=testflight`); the production profile doesn't use it.
2. `app-icons/ios_icon_default_next.png`, `android_icon_default_next.png` -
   1024x1024.
3. `icon-android-foreground.png` (1024, safe zone ~66%),
   `icon-android-monochrome.png` (Android 13+ themed icon).
4. `icon-android-notification.png` - 96x96 white on transparent; notification
   accent color.
5. `splash/splash.png`, `splash-dark.png` (1170x2529),
   `splash/android-splash-logo-*.png` readable on white and black.
6. `splash/illustration-mobile.png` + dark (landing art, 1414x1704).
7. `logo.png` (QR code center mark).
8. `default-avatar.png`, `kawaii.png` / `kawaii_smol.png`, and `assets/images/*`
   (NUX announcement art, onboarding, chat backgrounds, chat-invite art) -
   replace, or gate their call sites for coseeker (`src/components/dialogs/nuxs/*`,
   `src/screens/Onboarding/StepFinished/images.ts`, ...).
9. Optional: DM sounds.

Store listing: App Store 1024 icon (from the .icon), iPhone screenshots; Play
512 icon, feature graphic, phone screenshots.

---

## 9. US age-assurance laws (decision needed)

**Texas SB2420 is in effect** (injunction stayed by the Fifth Circuit;
Supreme Court refused to vacate on 2026-07-06; applies to new Texas Apple
accounts from 2026-06-04 and Play accounts created after 2026-05-28). Its
developer duties cover **every** app offered to Texas users - there is no
carve-out for 18+ apps (Apple's Q&A: even 18+ apps must check age with the
Declared Age Range API where legally required). In practice that means
Apple's Declared Age Range API on iOS and Play Age Signals on Android.
Utah and Louisiana were **postponed to 2027** (May 6 / July 1); Alabama
starts 2027-01-01.

The fork has none of this, but upstream Bluesky PR #9564 added
`expo-age-range` 0.2.18 on the **same Expo 54 / RN 0.81.5** base the day after
our last sync - it can be cherry-picked (it needs Xcode 26.2+; the
PermissionKit "significant change" part is not in any expo-age-range version
and would need custom native code). Google will not geo-target a single US
state. Options: (a) cherry-pick #9564 and block under-18s in v1 (matches our
18+ ToS), (b) exclude the whole US storefront at launch, or (c) block Texas
inside the app. Get legal confirmation either way. The law applies to Play
too, so it is not avoided by going Android first; option (b) (no US
storefront at launch) is the simplest for an Android v1 and can be lifted once
age-range support lands with the upstream sync. The latest status found on
2026-12-04 is still "in effect" (law-firm update of June 2026); re-check before
any US launch.

Also: Apple guideline 4.3(a) ("don't create multiple bundle IDs of the same
app"). Our repo has k4m2a, maanav and coseeker brands - submitting several
near-identical apps from one developer account risks spam rejection. Ship
CoSeeker first; for other communities prefer separate developer accounts per
community or a single multi-community app.

---

## 10. Local development setup on your Mac

Machine (re-checked 2026-12-04): **macOS 27.0.1**, Apple silicon, ~58 GB
free. Still no Xcode, no CocoaPods, no Android SDK, no eas-cli; Java 25 only,
Node 22, pnpm 11.9.0 - none of the setup below has been done yet. The Android
toolchain (Studio, SDK, NDK, emulator image) plus Gradle caches needs roughly
25-35 GB (inferred), so free space first if it drops much further.

**iOS: cloud only on this Mac (until the upstream sync).** Xcode 26 is not
supported on macOS 27, and Expo 54 apps crash at launch when built with Xcode
27. So iOS builds from the current base go through EAS cloud with a pinned
Xcode 26 image, and iOS testing happens on a physical iPhone via TestFlight
(or an EAS internal-distribution build). This goes away after the upstream
sync to Expo 57+ (Xcode 27 support) - one more reason to do iOS after the sync.

Always needed locally (to install deps, evaluate config, run eas-cli):
1. **Node 24**: `brew install node@24` (or `fnm use` from `.nvmrc`), then
   `pnpm install`.
2. **pnpm >= 11.23** (the installed 11.9.0 has an install-hang bug).
3. `pnpm dlx eas-cli@latest` (or `brew install eas-cli`).
4. Repo: a production `.env` with `EXPO_PUBLIC_BRAND=coseeker` (see item 38);
   `google-services.json` with `package_name` = our package.

Android builds / emulator QA (needed for the Android-first phase):
5. **JDK 17**: `brew install --cask zulu@17` and
   `export JAVA_HOME=$(/usr/libexec/java_home -v 17)` (Gradle 8.14 cannot run
   on Java 25).
6. `brew install --cask android-studio`; set `ANDROID_HOME`; install
   `platforms;android-36`, `build-tools;36.0.0`, `ndk;27.1.12297006`,
   `cmake;3.22.1`, `cmake;3.30.5`, an android-36 arm64 system image.
7. Run: `EXPO_PUBLIC_BRAND=coseeker EAS_BUILD_PLATFORM=android pnpm prebuild -p android && pnpm android`
   (`EAS_BUILD_PLATFORM` matters: without it app.config.js picks the web/PNG
   icon and the wrong DM sound). `brew install watchman` is optional.
8. Test APK for real phones before the Play account exists: create a local
   upload keystore (kept outside the repo, backed up - it can become the Play
   upload key later), then `cd android && ./gradlew assembleRelease` and
   install the APK with `adb install` or by sharing the file. Testers must
   allow "install unknown apps".

Note: push registration is skipped in dev builds; push can only be tested on
TestFlight / Play internal builds on real devices.

---

## 11. Upstream sync and technical runway

- Re-checked 2026-12-04: the fork is **1,080 commits behind** upstream main
  (was ~554 in October; merge-base b27ef2b6d, 2026-07-01, v1.127.0) and 101
  ahead. Upstream released v1.139.0 on 2026-12-03; main is 1.140.0 on
  **Expo 58, RN 0.88**, **New Architecture** (old arch removed after Expo 54),
  targetSdk 36, Xcode 27 scene fix, ASSETS.md, Metro instead of webpack for
  web. The `upstream-main` mirror branch on k4m2a still points at the fork
  base and needs refreshing before a sync.
- Expo 54 can only build with Xcode 26.x, and **Apple confirmed (developer
  news, 2026-09-09) that from April 2027 uploads must use the iOS 27 SDK**
  (Xcode 27). So any iOS release, and any iOS update after April 2027, needs
  CoSeeker on Expo 57+ (i.e. synced with upstream). Android on Expo 54 lasts
  until Play's API 37 requirement (expected 2027-08-31, inferred).
- Recommendation: ship **Android** v1 from the current 1.127 base (fewest
  moving parts; only targetSdk 36 + the 16 KB fix needed), then do the
  upstream sync as the next milestone and ship iOS from the synced base.
  Size of the sync (inferred): ~2-3 weeks for one developer - 53 conflicted
  files plus the semantic ports below and re-testing on both platforms. Adopt
  Eurosky's sync runbook: a pure
  `upstream` mirror branch, merge-commit PRs (no rebase), regenerate the
  lockfile from upstream, and a CI guard that blocks restricted assets from
  returning.
- Keep all CoSeeker build config in `brands/coseeker/*` and appended
  `eas.json` profiles so each sync only touches a handful of `app.config.js`
  lines.
- Trial merge (verified with `git merge-tree` against upstream main; 52
  conflicted files on 2026-10-02, **53 on 2026-12-04** - so 500 more upstream
  commits added almost no conflicts): conflicts come mostly from the fork's earlier
  brand/UI edits in `src/`, plus semantic ports that don't show as conflicts
  (upstream removed `@atproto/api` / `useAgent` for `@atproto/lex` /
  `usePdsClient`, which affects the fork's signup feed seeding; webpack ->
  Metro for web). The native-brand edits in section 4 add **zero** new
  conflicts if these placement rules are followed: copy upstream's exact
  targetSdk + buildTools hunk; gate the App Clip inside its plugin file; don't
  touch `metro.config.js`, the App Clip `withXcodeTarget.js` or the web-only
  referrer check at `Navigation.tsx:1001`; avoid more `src/Splash.tsx` edits;
  prefer single-line value substitutions read from `brands/<id>/brand.js`.
  Done naively they add only ~3 files / ~5 hunks. So the native work does not
  make syncing harder; enable `git rerere`.

---

## 12. Proposed plan (Android first)

**Phase 0 - decisions and accounts (start now; long lead times)**
D-U-N-S -> Play org account (Apple org enrollment can follow, see section
"What is needed" A3); Expo org; identifiers; design brief for icons/splash;
answer the questions in section 13. Android dev in phase 1 does not wait for
any of this except the identifiers.

**Phase 1 - make the brand shippable on Android (~1-1.5 weeks dev; can start now)**
Shared + Android items 1, 2, 7-9, 11-15, 19-26, 29, 31, 35, 37-39, 42, 44
(+ 40 / 41 if chosen): identity, links, Android share target, OTA config, push
off, analytics/contacts off, min age 18, targetSdk 36, Android media
permissions, 16 KB fix, asset overlay, eas profiles. Local emulator builds and
sideloaded release APKs first (section 10), then Play internal once the
account exists. Device QA script: login, invite signup with the 18+ gate,
image/video posting, Android share target, coseeker:// and
https://coseeker.app links, Android 13+ save image, account deletion, no push
prompt, DMs - on Android 16 and an older Android.

**Phase 1b - assets and licensing (parallel; ~1.5-2 weeks dev + design)**
Items 30, 32-34, 43, 45: CoSeeker artwork, UI icon set swap (149 files /
~363 import sites), "Bluesky" copy, licenses screen, NUX/blog links.

**Phase 1c - server and policy (parallel; ~1 day dev + non-dev work)**
Items 16-18, 27: bskyweb `/download`, PDS env (email link, blob limit).
assetlinks after the first Play internal upload (needs the Play App Signing
SHA-256); AASA later, with the Apple Team ID. Privacy policy update,
delete-account and child-safety pages, moderation SOP (+ Ozone if chosen),
demo account and invite codes.

**Phase 2 - Android submit (~1 week incl. review rounds)**
Binary audit (item 46), Play listing, Data safety, IARC rating, review notes
-> internal -> closed -> production (+ 14-day closed test only if the Play
account is personal).

**Phase 3 - upstream sync to Expo 58 (~2-3 weeks, inferred)**
Refresh `upstream-main`, merge with the runbook in section 11, re-run the
Android QA script, ship it as an Android update. Brings New Architecture,
Xcode 27 support (local iOS builds on macOS 27) and upstream's age-range code.

**Phase 4 - iOS v1 (~1 week dev + Apple review; needs Apple account)**
iOS-only items 3-6, 10 and the iOS halves of 8, 9, 25 on the synced base
(item 36 becomes "build with Xcode 27"); share extension; AASA; TestFlight;
App Store listing, privacy labels, age rating; App Review. Must use the iOS 27
SDK (Apple's rule from April 2027).

**Phase 5 - v1.1 (both platforms)**
Push gateway (~1-1.5 weeks), CI automation (v2 workflows), own Sentry if
wanted, OTA self-hosting if needed.

**Operating after launch (ongoing)**
- Crash visibility: with Sentry off, someone watches App Store Connect /
  Xcode Organizer crashes and Play Android vitals.
- Moderation: named on-call moderators with PDS-admin takedown access and a
  <24h SLA; a process for reports that only reach Bluesky.
- Credentials: record where the Android upload keystore backup, EAS-managed
  Apple certificates and the ASC / Play keys live and who can access them;
  set account-recovery contacts on Apple and Play.
- Compliance calendar: Apple membership renews yearly; Play raises the target
  API every August 31 (API 37 expected 2027-08-31); Xcode 27 / iOS 27 SDK
  required for uploads from April 2027 (confirmed); Play 16 KB hard block
  from 2027-02-01; never ship a native change without a
  version bump (`runtimeVersion` = app version).

---

## 13. Decisions needed

0. **Platform order:** Android v1 -> upstream sync -> iOS v1 (recommended,
   section 1)?
1. **Identifiers** (permanent): `app.coseeker` for iOS bundle id and Android
   package, `group.app.coseeker` App Group, scheme `coseeker`? (Alternative:
   `org.coseeker.app`.)
2. **Accounts:** is K4M2A Foundation a registered legal entity with a D-U-N-S
   number? Existing Apple / Google developer accounts (organization or
   personal)? Which Expo account/org should own the project?
3. **Push in v1?** Recommended: no; gateway in v1.1. DM push: accept "not
   supported"?
4. **OTA in v1?** Recommended: EAS Update unsigned (free tier) - or off.
5. **Analytics / feature flags:** turn off for CoSeeker (recommended), own
   collector, or keep Bluesky's (needs disclosure and arguably Bluesky's
   consent)?
6. **Find contacts / device location:** disable for CoSeeker (recommended)?
7. **Moderation:** run an Ozone labeler, or email + PDS takedowns for v1? Who
   is the moderation / child-safety point of contact?
8. **Countries / Texas law:** cherry-pick upstream's age-range support
   (#9564) for v1, exclude the US storefront at launch, or block Texas
   in-app? (Needs a legal opinion.)
9. **Age:** confirm 18+ everywhere (signup gate + store ratings)? Fully
   disable adult content (also on the web toggle)?
10. **Share extension + Android share target in v1** (recommended yes); App
    Clip dropped (recommended)?
11. **Base:** ship Android v1 from 1.127 (recommended) or sync upstream
    first? (iOS ships only from the synced base - see section 1.)
12. **Artwork:** who designs the icon / splash / landing illustration? What is
    the license of the earth-globe artwork? Swap UI icons to Phosphor/Lucide
    or license Central?
13. **Version:** launch as 1.127.0 (follows upstream, zero code) or 1.0.0
    (brand-level override)?
14. **Other brands (k4m2a, maanav):** separate store apps later? (4.3(a) risk
    from one account.)
15. **Access:** who has admin on `k4m2a/social-app` (disable workflows, add
    secrets) and on the coseeker.org PDS / Coolify (env changes)?

### Still unverified (cheap to check later, no further research needed now)

- **coseeker.org PDS readiness:** SMTP (email confirmation, password reset,
  account-deletion code), full in-app deletion for a never-chatted account,
  a ~150 MB video upload, and the missing `/.well-known/did.json`. Can be
  tested today on coseeker.app web with one invite code - no native build
  needed.
- **Android 16 KB page size:** analysed (item 39); confirm on the first AAB
  with `bundletool dump config` (PAGE_ALIGNMENT_16K) and AOSP
  `check_elf_alignment.sh` on a universal APK.
- Nothing has been built on Xcode or Gradle yet; first EAS builds will be the
  real test of items 4-6, 26, 37 and 39.

---

## 14. Prior art (verified)

| Project | Fork? | Stores | Push | OTA | Notes |
| --- | --- | --- | --- | --- | --- |
| Blacksky (`community.blacksky.app`) | Yes | App Store (2026-09-17) + Play | Own AppView + courier | Self-hosted expo-open-ota / xprem | Renamed all extensions + app group; replaced restricted icons the day of release. |
| Eurosky "mu" (`social.mu.app`) | Yes | Play testing; iOS pending | "Intentionally unsupported" | Disabled | Best docs to copy: `RELEASE_PROVISIONING.md`, `rebranding.md`, `upstream-sync.md`. Kept internal target names. |
| Gander (`com.gander.social`) | Yes (closed source) | App Store (18+) + Play | Unknown | Unknown | Proves a rebranded fork passes review. |
| Graysky | No (own app) | Both | Own MIT push server | EAS Update | |
| deer.social, witchsky | Yes | Web only | None | n/a | |

No public report found of a social-app fork rejected under guideline 4.3 after
full rebranding.

---

## 15. Key sources

- Bluesky: `bluesky-social/social-app` README (forking guidelines),
  `ASSETS.md`; Brand / trademark guidelines; Developer Guidelines
  (bsky-docs); atproto `packages/pds/.../registerPush.ts`,
  `packages/bsky/.../registerPush.ts`, `packages/ozone/.../createReport.ts`;
  atproto discussions #1914, #4795.
- Apple: App Store Review Guidelines (1.2, 2.1, 4.1, 4.3, 4.5.4, 5.1.1),
  developer.apple.com/news/upcoming-requirements (Xcode 26 since 2026-04-28),
  developer.apple.com/news/?id=k1mtkt1k (2026-09-09: iOS 27 SDK required
  from April 2027),
  age ratings, Declared Age Range, DSA trader requirements, program
  enrollment.
- Google: target API requirement (API 36 since 2026-08-31), account deletion
  (13327111), Child Safety Standards (14747720), UGC policy, testing
  requirements for personal accounts (14151465), Age Signals API,
  developer.android.com/16kb-page-size (2027-02-01 block),
  developer.android.com/developer-verification/guides (2026-09-30 first four
  countries, global 2027).
- Expo: build infrastructure / images, pricing, EAS Update + code signing,
  universal links / app links, environment variables, iOS capabilities.
- Prior art: blacksky-algorithms/blacksky.community,
  eurosky-social/eurosky-social-app, DracoBlue/atproto-push-gateway,
  mozzius/graysky, mercuretechnologies/xprem.
