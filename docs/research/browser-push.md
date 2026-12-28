# What browser push needs, especially on phones

Research for issue #3, checked against live sources on 28 December 2026. It covers what browsers and the site require. Comparing notification platforms is issue #2.

## Summary

Cadence can send push to desktop browsers and to phones, with one large exception: **on iPhone, push works only after the person adds Cadence to their Home Screen and opens it from there.** It does not work in an ordinary Safari tab. Android has no such requirement.

- **The site must add:** HTTPS, a service worker served from our own domain, a web app manifest with icons, and a VAPID key pair (the keys that identify the sender).
- **We get few chances to ask.** Safari and Firefox accept a permission request only from a click or tap. A refusal is close to permanent, because only the person can undo it in browser settings.
- **A subscription belongs to a browser, not to a person.** On a shared browser it survives sign-out, so the next person could see someone else's notifications unless we remove it.
- **Subscriptions disappear without a reliable warning.** The app must check its subscription whenever it opens, and the sender must drop dead ones.
- **Design for a title, a short body and one link.** iPhone and Mac Safari ignore custom icons, images and action buttons.

Push should therefore be an extra channel. Nothing important should be sent by push alone.

## Constraints on our decisions

### Channel

1. **Push is never the only route.** It can be refused, revoked, expired or delayed. Always keep the in-app Notification, and use email for anything a person must not miss.
2. **Every push must show something.** Chrome and Safari do not allow silent background messages, and Safari cancels the subscription of a site that sends them. ([Apple][apple], [WebKit][wk-decl], [Chromium source][ch-src-push])
3. **Keep volume low and relevant.** Chrome removes permission from sites that send a lot and get little engagement. ([Google][ch-revoke])
4. **Give each push a lifetime.** A reminder that arrives after the event is worse than none. The sender sets this with the `TTL` header. ([RFC 8030 §5.2][rfc8030])
5. **Do not rely on replacing an old notification on Apple devices.** The `tag` option that does this has no effect there, so group before sending. ([MDN data][bcd-notification])
6. **Assume other people can read it.** Notifications appear on the Lock Screen. Leave out grades, refund amounts and private comment text. ([WebKit][wk-ios]; the content rule is our recommendation)

### UI

1. **Never ask on page load.** Ask from a button, when the benefit is obvious.
2. **Explain first, then trigger the browser prompt.** Saying "not now" to our own message costs nothing. Saying "block" to the browser is hard to undo.
3. **iPhone needs its own path:** a short guide to adding Cadence to the Home Screen, then sign-in again inside that app, then the permission button.
4. **Settings needs a push state per browser,** not one account-wide switch: unsupported, needs Home Screen (iPhone), not asked, on, off, and blocked with instructions.
5. **Keep preference and device state separate.** "I want push for replies" belongs to the person. "This browser can receive push" belongs to the browser.
6. **Phone layout becomes a real dependency.** Tapping a push opens Cadence on a phone, where the sidebar takes a fixed 224px (`w-56` in `app/components/sidebar.tsx`).

### Platform (questions to carry into issue #2)

1. Does it support standard Web Push, including iPhone Home Screen apps and Firefox, and not only Chrome?
2. Can we supply our own VAPID keys, or export theirs? A subscription is locked to the key it was created with, so **changing keys means every browser must subscribe again**. ([RFC 8292 §4.2][rfc8292])
3. Can its code run inside a service worker file on our domain, alongside our own code?
4. Can one person have many subscriptions, and can we remove a single one at sign-out?
5. Does it delete subscriptions after a 404 or 410 response, and tell us?
6. Can we set lifetime, topic and urgency, and send the Declarative Web Push format?

## Detail

### 1. What the site must provide

| Piece | Needed for | State in Cadence |
| --- | --- | --- |
| HTTPS | Everything. Service workers and push need a secure context. ([Service Workers §6.1][sw-secure], [Push API][push-tr]) | Depends on hosting |
| Service worker | Receiving and showing push in Chrome and older browsers | None |
| Web app manifest | Reliable iPhone support and a proper installed app | None |
| Icons | Home Screen icon | Only `favicon.svg` |
| VAPID key pair | Subscribing in Chrome, Edge and Safari. The public key goes to the browser and the private key stays with the sender. ([MDN][mdn-subscribe], [WebKit source][wk-src]) | None |
| Subscription storage | Endpoint and keys, linked to a person ([Apple][apple]) | None; the platform would normally hold this |

**Service worker**

- It must come from our own origin, not a vendor's CDN. It can load vendor code with `importScripts()`. ([Service Workers §6.3][sw-origin])
- Its path limits what it controls, so serve it from the root, such as `/sw.js`. ([Service Workers §6.5][sw-path])
- Files in Vite's `public/` folder are served from `/` with their names unchanged, which suits both `sw.js` and the manifest. ([Vite][vite])
- The `push` handler must pass its work to `event.waitUntil()`. Otherwise Chrome may show its own "This site has been updated in the background" message. ([web.dev][wd-events])

**Manifest**

- For an installable app, Chromium browsers need a name, 192px and 512px icons, `start_url` and `display`. An `id` is recommended. ([MDN][mdn-install])
- For iPhone, `display` should be `standalone` or `fullscreen`. ([WebKit][wk-ios])
- Since iOS 26, any site added to the Home Screen opens as a web app by default, even without a manifest. ([WebKit][wk-26]) Ship one anyway: earlier versions need it, and MDN still lists it as a condition for notifications on iOS. ([MDN data][bcd-notification])

**Declarative Web Push**

This newer format lets the browser show a notification straight from JSON, without running a service worker.

- Supported in Safari (iOS 18.4 and later) and Firefox 162. ([WebKit][wk-decl], [Firefox 162][fx162])
- MDN's data shows no Chrome support for `window.pushManager`, the part that works without a service worker. ([MDN data][bcd-window])
- The same JSON can be handled by a service worker elsewhere, so one payload can serve every browser. ([WebKit][wk-decl])

It does not remove the need for a service worker, but it makes delivery on iPhone more robust and is worth using.

### 2. What works on localhost

- Browsers may treat `localhost` and `127.0.0.1` as secure for development, so service workers can run there without HTTPS. ([Service Workers §6.1][sw-secure])
- **Tested:** in Chrome 158 on macOS with an empty profile, a page on `http://localhost` registered a worker, subscribed, and got an endpoint on `fcm.googleapis.com`. A test push was accepted with status 201.
- **Not confirmed:** that test push had not reached the service worker after two minutes. The cause is unknown, so check delivery early in the build.
- The current Push API draft tells `subscribe()` to reject any scope that is not `https`. Chrome did not enforce this in the test. Safari and Firefox on localhost are unverified. ([Push API §7.1][push-subscribe])
- **Android phone:** Chrome's port forwarding over USB lets the phone open the dev server as `localhost`. ([Chrome][ch-port])
- **iPhone:** a computer's local network address over plain HTTP is not a secure context, so plan on an HTTPS tunnel or a deployed preview.
- The browser must reach its push service, so push cannot be tested offline. Automated tests should fake the platform.

### 3. Browser support

| Where | Push works? | Notes |
| --- | --- | --- |
| Chrome, Edge (desktop) | Yes | The browser must be running, though no window needs to be open. ([caniuse][ciu], [web.dev][wd-faq]) |
| Firefox (desktop) | Yes | Same condition. ([caniuse][ciu]) |
| Safari (Mac) | Yes, Safari 16 on macOS 13 or later | No install needed. ([Apple][apple]) |
| Chrome, Firefox, Samsung Internet (Android) | Yes | No install needed. Android wakes the browser when a push arrives. ([caniuse][ciu], [web.dev][wd-faq]) |
| **iPhone and iPad, any browser tab** | **No** | The API is not available in the tab. ([MDN data][bcd-notification]) |
| **iPhone and iPad, Home Screen app** | **Yes, iOS 16.4 or later** | Added from Safari or another browser that offers it. ([WebKit][wk-ios]) |
| Web views inside other apps | No | Android WebView has no push support. On iPhone the Home Screen rule excludes them. ([MDN data][bcd-push]) |

**The iPhone rule still applies.** caniuse marks iOS 27.3 as "Requires website to first be added to the Home Screen". WebKit's feature posts for Safari 26.0 and 27.0 to 27.3 announce no change. ([caniuse][ciu], [27.0][wk-270], [27.3][wk-273])

**What an iPhone user has to do**

1. Open Cadence in the browser, tap Share, then "Add to Home Screen". We cannot trigger this: Safari supports neither `beforeinstallprompt` nor `navigator.install()`. ([MDN data][bcd-install], [Navigator data][bcd-navigator])
2. Open Cadence from the new icon.
3. Probably sign in again, because Home Screen apps keep their website data separate from Safari. ([WebKit][wk-track])
4. Tap our button, then Allow.

`matchMedia('(display-mode: standalone)')` tells us whether the page is running as an installed app. ([web.dev][wd-detect])

**A risk in our own code:** the `cadence_session` cookie in `app/lib/session.ts` has no `maxAge`, so it lasts only for the browser session. An installed app may lose the login when it is closed, and a tapped push would then open the login page. How often iOS does this is unverified.

**Android has a second permission.** From Android 13, a newly installed app's notifications are off until the person allows them. A browser is an app too, so this can block web push. ([Android][android]) If Chrome's own permission is off, Chrome's source resets the site's permission after a three-day grace period. ([Chromium source][ch-src-push])

### 4. Asking for permission

**Rules**

- Safari needs a tap or click for both `requestPermission()` and `subscribe()`. Apple says to call `subscribe()` immediately in the click handler, so do not wait on a server request first. ([Apple][apple], [WebKit source][wk-src])
- Firefox has required a user gesture since version 72, and on Android since 79. ([MDN data][bcd-notification])
- MDN lists no gesture requirement for Chrome, but Chrome advises against asking on load. ([MDN data][bcd-notification], [Chrome][ch-lighter])
- Chrome's incognito mode always denies notifications. ([Chromium source][ch-src-perm])

**Good practice**

- Ask at a relevant moment. For Cadence, that could be just after someone posts a question ("Get told when there's a reply?").
- Show our own explanation first, then the browser prompt. ([web.dev][wd-perm])
- Always offer an easy way to turn push off. Otherwise people block the site. ([web.dev][wd-perm])
- Sites with low acceptance rates get a quieter, easily missed prompt in Chrome, so poor timing affects everyone. ([Chromium][ch-quiet])

**What happens afterwards**

| Result | What we can do |
| --- | --- |
| `granted` | Subscribe now and record this browser for this person |
| `default` (closed or ignored) | We may ask again later, but should wait |
| `denied` | Asking again shows no prompt. Explain how to unblock it, and offer email. ([Permissions][perms], [web.dev][wd-sub]) |

- **Ignoring counts too.** Chrome's source blocks requests for seven days after three dismissals or four ignores. The limits are lower for the quiet prompt (one and two). ([Chromium source][ch-src-block])
- **Chrome on Android changed in version 155.** The prompt is now small and times out, returning `default`. People can accept later through Site Controls, so listen for permission changes. ([Chrome][ch-lighter])
- **That listener does not work in Safari,** where the event never fires. Check permission again whenever the app opens. ([MDN data][bcd-permstatus])
- **Permission can be taken back later.** Chrome removes it from sites with low engagement and high volume, but exempts installed web apps. ([Google][ch-revoke])

### 5. Subscriptions

#### Expiry

- A push service may expire a subscription at any time. Sending to it then returns 404, and Apple and Mozilla also use 410. Delete it on either. ([RFC 8030 §7.3][rfc8030], [Apple][apple], [Mozilla][autopush])
- `expirationTime` is often `null`, as it was in our Chrome test, so it cannot be used to plan renewals.
- The `pushsubscriptionchange` event is meant to report changes, but support is uneven: Chrome only from 138, Firefox without the old and new subscription details, and iOS not at all. ([MDN data][bcd-swgs])
- Safari removes a site's service worker after seven days of Safari use without any interaction with the site, which breaks traditional push. Home Screen apps are exempt, and Declarative Web Push keeps working. ([WebKit][wk-track], [WebKit][wk-decl])
- Firefox's source limits pushes that show nothing, and drops messages for sites no longer in the person's history. ([Firefox source][fx-src-service], [Firefox source][fx-src-record])

**So:** each time a signed-in person opens Cadence, compare `getSubscription()` with what the server holds for this browser, and repair any difference. If permission is already granted, this needs no prompt.

#### Several devices

- Each browser, browser profile and installed app has its own subscription. A person with a laptop and a phone has at least two.
- Safari keeps subscriptions separate for each profile. One iPhone can also hold several installed copies of the same site. ([WebKit][wk-dock], [WebKit][wk-ios])
- The same push will usually reach all of a person's devices. Reading it on one does not clear it on the others.

#### Shared devices

This is the main privacy risk for Cadence. The points marked *inference* follow from the specifications but are not stated in them.

- The browser ties a subscription to the site's service worker scope and knows nothing about our accounts. ([Push API §7.1][push-subscribe])
- **Signing out does not stop push.** `api.logout` only destroys the session cookie. If person A subscribes and signs out, A's notifications keep arriving. *(inference)*
- **Permission carries over.** If A clicked Allow, B is never prompted in that browser. Granted permission does not mean B agreed, so we need our own opt-in for each person and browser. *(inference)*
- **Clearing site data is not a safe substitute.** The draft requires a subscription to end with its service worker only when the scope is not the site root. Ours would be the root. ([Push API §3.4.3][push-deactivate])

Recommended handling:

1. **At sign-out,** remove this browser's subscription from the person on the server, call `unsubscribe()`, and close notifications still showing. The server step matters most.
2. **At sign-in,** link the browser to the new person only if they opted in there. One endpoint must never belong to two people.
3. **When a session simply expires,** no sign-out code runs. The same applies when the DevUI panel switches users. Reconcile at the next sign-in or user switch, and keep push text safe for others to see.
4. **When a push is tapped,** check on the server that the signed-in person may see the page. The link may open under someone else's session.
5. **Protect the subscribe endpoint against cross-site request forgery.** MDN calls this vitally important. ([MDN][mdn-push])

### 6. Limits on size and display

**Size**

- Every push service must accept 4096 bytes. After encryption that leaves at most **3993 bytes** of content. ([RFC 8030 §7.2][rfc8030], [RFC 8291 §4][rfc8291])
- Apple's limit is 4 KB. ([Apple][apple])
- Mozilla warns that messages relayed to mobile devices may be limited to 2744 bytes. ([Mozilla][autopush])
- **Aim for under 2 KB:** title, short body, link and an ID. Load everything else when the page opens.

**What can be shown** ([Notification data][bcd-notification], [service worker data][bcd-swr])

| Feature | Chrome, Edge | Firefox | Safari, iPhone |
| --- | --- | --- | --- |
| Title and body | Yes | Yes | Yes |
| Custom icon | Yes | Yes | No |
| Large image | Yes | No | No |
| Action buttons | Yes | From 152 | No |
| Replace an earlier one (`tag`) | Yes | Yes | No |
| Stay until dismissed | Yes | Windows only | No |
| Number on the app icon | Desktop only | No | Home Screen app; Mac web app |

The last row is from [MDN's Navigator data][bcd-navigator]. No browser publishes a guaranteed text length that we could find, so put the key words first and test on real phones.

**Sending**

- `Topic` replaces an earlier message that has not been delivered yet. It does not remove one already on screen. ([RFC 8030 §5.4][rfc8030])
- Apple stores an undelivered push for up to 30 days, depending on the lifetime we set. ([Apple][apple])
- Chrome limits sites it finds disruptive to 1,000 pushes a minute. Cadence is unlikely to come near that. ([Chrome][ch-rate])
- Messages are encrypted from the push service, but a platform that builds them for us can read them. ([Push API §4][push-security])

## Not verified

- **Delivery on localhost** in any browser, and whether Safari and Firefox allow subscribing there.
- **Real devices.** Nothing here was tested on a physical iPhone or Android phone.
- **iPhone reliability.** An open WebKit report from July 2026 describes pushes accepted by Apple but never shown on iOS 18.7. It is one person's report. ([WebKit bug 319865][wk-bug])
- **iOS session cookies** and whether a login survives closing the installed app.
- **iOS 26 without a manifest:** whether push works in that case.
- **Exact thresholds** for Chrome's permission removal. Google does not publish them.
- **Values read from browser source code** (Chrome's block counts and grace period, Firefox's limits). These are not documented promises and may change.

## Sources

Specifications: [Push API, W3C draft of 21 November 2026][push-tr], [Service Workers][sw-secure], [Permissions][perms], [RFC 8030][rfc8030], [RFC 8291][rfc8291], [RFC 8292][rfc8292]. Links to MDN data go to its browser compatibility dataset.

[android]: https://developer.android.com/develop/ui/views/notifications/notification-permission
[apple]: https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers
[autopush]: https://mozilla-services.github.io/autopush-rs/http.html
[bcd-install]: https://github.com/mdn/browser-compat-data/blob/main/api/BeforeInstallPromptEvent.json
[bcd-navigator]: https://github.com/mdn/browser-compat-data/blob/main/api/Navigator.json
[bcd-notification]: https://github.com/mdn/browser-compat-data/blob/main/api/Notification.json
[bcd-permstatus]: https://github.com/mdn/browser-compat-data/blob/main/api/PermissionStatus.json
[bcd-push]: https://github.com/mdn/browser-compat-data/blob/main/api/PushManager.json
[bcd-swgs]: https://github.com/mdn/browser-compat-data/blob/main/api/ServiceWorkerGlobalScope.json
[bcd-swr]: https://github.com/mdn/browser-compat-data/blob/main/api/ServiceWorkerRegistration.json
[bcd-window]: https://github.com/mdn/browser-compat-data/blob/main/api/Window.json
[ch-lighter]: https://developer.chrome.com/blog/notification-prompts-android
[ch-port]: https://developer.chrome.com/docs/devtools/remote-debugging/local-server
[ch-quiet]: https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html
[ch-rate]: https://developer.chrome.com/blog/web-push-rate-limits
[ch-revoke]: https://blog.google/chromium/automatic-notification-permission/
[ch-src-block]: https://github.com/chromium/chromium/blob/main/components/permissions/permission_decision_auto_blocker.cc
[ch-src-perm]: https://github.com/chromium/chromium/blob/main/chrome/browser/notifications/notification_permission_context.cc
[ch-src-push]: https://github.com/chromium/chromium/blob/main/chrome/browser/push_messaging/push_messaging_service_impl.cc
[ciu]: https://caniuse.com/push-api
[fx-src-record]: https://github.com/mozilla-firefox/firefox/blob/main/dom/push/PushRecord.sys.mjs
[fx-src-service]: https://github.com/mozilla-firefox/firefox/blob/main/dom/push/PushService.sys.mjs
[fx162]: https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162
[mdn-install]: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable
[mdn-push]: https://developer.mozilla.org/en-US/docs/Web/API/Push_API
[mdn-subscribe]: https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe
[perms]: https://w3c.github.io/permissions/
[push-deactivate]: https://www.w3.org/TR/push-api/#subscription-deactivation
[push-security]: https://www.w3.org/TR/push-api/#security-and-privacy-considerations
[push-subscribe]: https://www.w3.org/TR/push-api/#subscribe-method
[push-tr]: https://www.w3.org/TR/push-api/
[rfc8030]: https://www.rfc-editor.org/rfc/rfc8030
[rfc8291]: https://www.rfc-editor.org/rfc/rfc8291
[rfc8292]: https://www.rfc-editor.org/rfc/rfc8292
[sw-origin]: https://w3c.github.io/ServiceWorker/#origin-relativity
[sw-path]: https://w3c.github.io/ServiceWorker/#path-restriction
[sw-secure]: https://w3c.github.io/ServiceWorker/#secure-context
[vite]: https://vite.dev/guide/assets.html#the-public-directory
[wd-detect]: https://web.dev/learn/pwa/detection
[wd-events]: https://web.dev/articles/push-notifications-handling-messages
[wd-faq]: https://web.dev/articles/push-notifications-faq
[wd-perm]: https://web.dev/articles/push-notifications-permissions-ux
[wd-sub]: https://web.dev/articles/push-notifications-subscribing-a-user
[wk-26]: https://webkit.org/blog/17333/webkit-features-in-safari-26-0/
[wk-270]: https://webkit.org/blog/18325/webkit-features-for-safari-27-0/
[wk-273]: https://webkit.org/blog/18661/webkit-features-for-safari-27-3/
[wk-bug]: https://bugs.webkit.org/show_bug.cgi?id=319865
[wk-decl]: https://webkit.org/blog/16535/meet-declarative-web-push/
[wk-dock]: https://webkit.org/blog/14205/news-from-wwdc23-webkit-features-in-safari-17-beta/
[wk-ios]: https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/
[wk-src]: https://github.com/WebKit/WebKit/blob/main/Source/WebCore/Modules/push-api/PushManager.cpp
[wk-track]: https://webkit.org/tracking-prevention/
