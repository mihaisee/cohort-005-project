# Notification platforms for Cadence

Research for [issue #2](https://github.com/mihaisee/cohort-005-project/issues/2). Checked on 2026-12-28 against live vendor docs, pricing pages, the npm registry and published package source. No accounts were created, and **no SDK was run**: statements about server rendering come from docs and from reading source. The choice itself is [issue #7](https://github.com/mihaisee/cohort-005-project/issues/7).

## Summary

- **Knock, Courier and Novu all cover the core need**: a hosted live feed, headless React 19 hooks, email through our own Postmark account, and preferences by Notification type and channel, on a free plan.
- **Knock looks strongest on fit.** Free delays run up to 365 days, per-person schedules are included, all environments and an EU region are free, and our server can archive a sent Notification. Costs: its React provider must render only in the browser, each channel counts as a separate message, and the first paid step is $250/month.
- **Courier is close behind.** It counts one send however many channels it uses, retries providers for about 24 hours, and has no monthly minimum past the free plan (11,000 sends cost $55). Costs: no documented way for our server to remove a sent Notification from someone's feed, no documented browser push setup, and EU storage is paid only.
- **Novu has the best "remove it again" API and a $30 first paid step, but its free limits bite**: 5 workflows (so 5 separately controllable Notification types), 24-hour delays, a 30-day feed, and no retry when Postmark rejects a send.
- **None of the three delivers browser push by itself.** Each needs a second service, such as Firebase Cloud Messaging (free). On iPhone and iPad, push works only once the person adds Cadence to their Home Screen.
- **Two limits sit outside the platforms.** Postmark's free plan is 100 emails a month. Firebase now calls the token API that these integrations rely on deprecated.
- **MagicBell and SuprSend send browser push themselves**, but MagicBell's free plan is 1,000 deliveries a month, and SuprSend has no preferences below $250/month.

## Comparison

|                                            | Knock                                    | Novu (Cloud)                                                             | Courier                                                               |
| ------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| Free allowance                             | 10,000 messages/month                    | 10,000 workflow runs/month                                               | 10,000 sends/month                                                    |
| In-app + email to one person counts as     | 2                                        | 1                                                                        | 1                                                                     |
| Past the free allowance                    | No hard cap; they contact you            | Docs: stops with HTTP 402. Pricing page: never stops ([conflict](#novu)) | Needs a card, which moves you to Business                             |
| First paid step                            | $250/month, 50,000 messages, then $0.005 | $30/month, 30,000 runs, then $1.20 per 1,000                             | $0.005 for every send, including the first 10,000                     |
| Notification types on free                 | No cap found                             | 5 workflows                                                              | No cap found                                                          |
| Live feed, unread and read state           | Yes                                      | Yes                                                                      | Yes                                                                   |
| React                                      | Components and hooks                     | Components and hooks                                                     | Components and one hook                                               |
| React 19 allowed by peer range             | Yes                                      | Yes                                                                      | Yes (`>=18`)                                                          |
| Server rendering                           | Render in the browser only               | Ships a server build of the main entry                                   | Safe to import; empty until the browser runs                          |
| Postmark                                   | Yes                                      | Yes                                                                      | Yes                                                                   |
| Browser push                               | Through FCM                              | Through FCM, OneSignal, Pusher Beams, Pushpad or our own webhook         | Pusher Beams has a web mode; FCM and OneSignal web use not documented |
| Preferences by type and channel            | Yes                                      | Yes                                                                      | Yes                                                                   |
| Longest delay on free                      | 365 days                                 | 24 hours                                                                 | 31 days                                                               |
| Recurring schedule per person              | Yes                                      | Not found                                                                | Schedules start an automation, not one per person                     |
| Grouping                                   | Batch, up to 90 days                     | Digest, 24 hours on free                                                 | Batch, up to 7 days; digest schedules                                 |
| Retries to the email provider              | 8 over 30 minutes                        | None                                                                     | About 24 hours                                                        |
| Duplicate protection                       | Idempotency key, 24 hours                | Idempotency key, but only once support enables it                        | Idempotency key, 25 hours, up to 1 year                               |
| Remove a sent Notification from our server | Archive by message ID                    | Delete by transaction ID                                                 | Not found; can set an expiry when sending                             |
| Browser identity                           | RS256 token we sign ourselves            | Token fetched from Novu (still rolling out)                              | Token fetched from Courier                                            |
| Environments on free                       | Unlimited                                | 2                                                                        | Production, Test and up to 18 more                                    |
| Runs without a network                     | No                                       | Only if self-hosted                                                      | No                                                                    |
| Feed kept for                              | No limit                                 | 30 days on free                                                          | 1 year                                                                |
| Logs kept for on free                      | 30 days                                  | 24 hours                                                                 | 30 days                                                               |
| EU storage on free                         | Yes                                      | Yes                                                                      | No, paid only                                                         |

Sources for each row are in the sections below.

## What applies to every platform

### Package support

From the npm registry on 2026-12-28:

| Package                                                                             | Version | React peer range        |
| ----------------------------------------------------------------------------------- | ------- | ----------------------- |
| [`@knocklabs/react`](https://registry.npmjs.org/@knocklabs/react)                   | 0.15.1  | `^17 \|\| ^18 \|\| ^19` |
| [`@knocklabs/react-core`](https://registry.npmjs.org/@knocklabs/react-core)         | 0.17.1  | `^17 \|\| ^18 \|\| ^19` |
| [`@novu/react`](https://registry.npmjs.org/@novu/react)                             | 3.23.0  | `^18 \|\| ^19`          |
| [`@trycourier/courier-react`](https://registry.npmjs.org/@trycourier/courier-react) | 9.3.13  | `>=18.0.0`              |
| [`@magicbell/react`](https://registry.npmjs.org/@magicbell/react)                   | 1.14.0  | None declared           |
| [`@suprsend/react`](https://registry.npmjs.org/@suprsend/react)                     | 1.7.0   | `>=16.8.0`              |

- None declares a peer dependency on `react-router`. `@knocklabs/react` also lists `next` and `@tanstack/react-router`, both optional.
- No vendor page we found mentions React Router 8. Compatibility there is **unverified**.
- Server packages: [`@knocklabs/node`](https://registry.npmjs.org/@knocklabs/node) 1.46.0, [`@novu/api`](https://registry.npmjs.org/@novu/api) 3.22.0, [`@trycourier/courier`](https://registry.npmjs.org/@trycourier/courier) 10.6.3. None declares a Node version that excludes Node 22.

### Postmark's own free limit

Every platform sends through our Postmark account, so Postmark's limit still applies: the free plan is 100 emails a month with no overages, and the next plan is $15/month ([Postmark pricing](https://postmarkapp.com/pricing)). This runs out long before any platform's free allowance.

### Browser push

- **Second service.** Knock, Novu and Courier pass push to a provider we set up. Firebase Cloud Messaging (FCM) is listed as no-cost ([Firebase pricing](https://firebase.google.com/pricing)).
- **Browsers.** Firebase's table marks FCM as supported on Edge 17+, Firefox, Chrome, Safari and iOS Safari ([supported environments](https://firebase.google.com/docs/web/environments-js-sdk)).
- **iPhone and iPad.** Web push needs iOS or iPadOS 16.4+, the site added to the Home Screen, and a permission request that follows a tap ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). An ordinary browser tab can't ask ([OneSignal](https://documentation.onesignal.com/docs/en/web-push-for-ios.md)). No platform removes this limit.
- **Deprecated token API.** Firebase's web guide now registers browsers with `register()` and a Firebase Installation ID, and calls the older registration-token API (`getToken()`) deprecated ([FCM web setup](https://firebase.google.com/docs/cloud-messaging/web/get-started)). The Knock, Novu and Courier FCM guides still ask for device tokens. Whether they accept Installation IDs is **unverified**.

[Issue #3](https://github.com/mihaisee/cohort-005-project/issues/3) covers push in depth.

## Knock

**Free tier and first paid step.** Free includes 10,000 messages a month and unlimited stored profiles, with Knock branding on the feed. Starter is $250/month for 50,000 messages, then $0.005 each. Free has no hard cap; Knock gets in touch if you go over ([pricing](https://knock.app/pricing)). A message is one person on one channel, so in-app plus email is two. Channels skipped by preferences don't count ([plans](https://docs.knock.app/manage-your-account/knock-plans.md)).

**In-app feed.**

- New messages arrive over a managed websocket ([feeds](https://docs.knock.app/in-app-ui/feeds/overview.md)).
- States are unseen, seen, read and archived. The default badge counts unseen, not unread ([statuses](https://docs.knock.app/integrations/in-app/feeds.md)).
- Prebuilt components, or hooks such as `useNotifications` and `useNotificationStore` for our own UI ([headless feed](https://docs.knock.app/in-app-ui/react/headless/feed.md)).

**Server rendering.** Knock says to render the feed only in the browser when the app renders on the server, because `KnockProvider` calls its API and starts timers while rendering ([feed guide](https://docs.knock.app/in-app-ui/react/feed.md)). The published source of `@knocklabs/react-core` 0.17.1 and `@knocklabs/client` 0.23.1 matches that: the provider authenticates during render, and cleanup is in an effect, which doesn't run on the server. In a long-running Node process that would repeat on every request, so we need a client-only wrapper.

**Email.** Uses our Postmark server API key and defaults to the `outbound` stream. Delivery and bounce status can come back by webhook ([Postmark](https://docs.knock.app/integrations/email/postmark.md)).

**Browser push.** The FCM integration explicitly covers web push; our server stores each browser's token with Knock ([FCM](https://docs.knock.app/integrations/push/firebase.md)). The OneSignal page describes mobile push ([OneSignal](https://docs.knock.app/integrations/push/one-signal.md)); web use there is **unverified**.

**Preferences.** Opt-outs by workflow, category, channel type or single channel, and combinations such as "this category, by email" ([preferences](https://docs.knock.app/preferences/overview.md)). There is a hook for building our own Settings screen ([headless preferences](https://docs.knock.app/in-app-ui/react/headless/preferences.md)).

**Timing, grouping, retries, duplicates.**

- Delays up to 365 days, including "relative to a timestamp in the data" ([delay](https://docs.knock.app/designing-workflows/delay-function.md)).
- One-off and recurring schedules per person, with time zones for recurring ones ([schedules](https://docs.knock.app/concepts/schedules.md)).
- Batches stay open up to 90 days and show up to 10 items in a template below Enterprise ([batch](https://docs.knock.app/designing-workflows/batch-function.md)).
- Up to 8 send attempts over 30 minutes ([delivery](https://docs.knock.app/send-notifications/delivering-notifications.md)).
- `Idempotency-Key` on workflow triggers, remembered for 24 hours ([idempotency](https://docs.knock.app/api-reference/overview/idempotent-requests.md)).

**Cancelling or removing.**

- A run can be cancelled by a key we choose, but only while it is paused in a delay, batch or similar step ([cancelling](https://docs.knock.app/send-notifications/canceling-workflows.md)).
- A sent message can't be edited. It can be archived, which hides it from the feed ([archive](https://docs.knock.app/api-reference/messages/archive.md), [batch archive](https://docs.knock.app/api-reference/messages/batch/archive.md)).
- Archiving needs message IDs. They can be looked up by workflow run or by the data sent ([list messages](https://docs.knock.app/api-reference/messages/list.md)). That lookup falls under the 30-day log limit, so archiving older items would mean storing IDs ourselves. This last point is our inference.

**Browser identity.** Our server signs a short-lived RS256 token with a private key from Knock, with no call to Knock. This is enforced only when "enhanced security mode" is on. Without it, the public key can act as any person, so it must be on in production. The SDK asks for a new token before the old one expires ([security](https://docs.knock.app/in-app-ui/security-and-authentication.md)).

**Development and testing.** Unlimited environments on every plan ([pricing](https://knock.app/pricing)), each with its own people, messages and keys ([environments](https://docs.knock.app/version-control/environments.md)). Sandbox mode renders without delivering and doesn't count towards usage, but the in-app channel doesn't support it ([sandbox](https://docs.knock.app/integrations/overview.md), [plans](https://docs.knock.app/manage-your-account/knock-plans.md)). No offline mode found.

**Data.**

- US (Ohio) or EU (Frankfurt) on every plan, fixed at sign-up. Some sign-in and billing data stays in the US ([residency](https://docs.knock.app/manage-your-account/data-residency.md)).
- Logs last 30 days below Enterprise. Feed items stay available indefinitely ([retention](https://docs.knock.app/manage-your-account/data-retention.md)).
- Deleting a user hard-deletes their properties, preferences, schedules and messages, within about 10 minutes ([deleting users](https://docs.knock.app/managing-recipients/deleting-users.md)).
- Export: warehouse export is Enterprise only ([plans](https://docs.knock.app/manage-your-account/knock-plans.md)). On free, reading through the API is the route we found.

## Novu

**Free tier and first paid step.** Free includes 10,000 workflow runs a month, 5 workflows, 2 environments and 3 team members, with Novu branding. Pro is $30/month for 30,000 runs and 20 workflows, then $1.20 per 1,000 ([pricing](https://novu.co/pricing), [limits](https://docs.novu.co/platform/developer/limits.md)). One run is one workflow for one person, whatever the channels.

> **Conflict in Novu's own pages.** The [billing docs](https://docs.novu.co/platform/account/billing.md) say Free stops new runs at 10,000 with HTTP 402. The [pricing FAQ](https://novu.co/pricing) says "We never stop or throttle your notifications." Plan for the stricter one.

**In-app feed.** Live updates over a websocket, with read, seen, archived and snoozed states ([`useNotifications`](https://docs.novu.co/platform/sdks/react/hooks/use-notifications.md)). There is an `<Inbox />` component, or hooks for our own UI ([headless mode](https://docs.novu.co/platform/inbox/headless-mode.md)).

**Server rendering.** The published `@novu/react` 3.23.0 has a separate server build of its main entry: components render a placeholder or nothing, and hooks return empty results ([package](https://registry.npmjs.org/@novu/react)). Two things to watch, both from reading the source: `useNovu()` returns `null` on the server, and the `@novu/react/hooks` entry has no server build. Novu has a [Remix quickstart](https://docs.novu.co/platform/quickstart/remix.md) but nothing we found for React Router 8.

**Email.** Uses a Postmark server API token ([Postmark](https://docs.novu.co/platform/integrations/email/postmark.md)).

**Browser push.** The widest choice: FCM with documented [web push](https://docs.novu.co/platform/integrations/push/fcm.md), [OneSignal](https://docs.novu.co/platform/integrations/push/onesignal.md), [Pusher Beams](https://docs.novu.co/platform/integrations/push/pusher-beams.md), [Pushpad](https://docs.novu.co/platform/integrations/push/pushpad.md), or a signed [webhook to our own server](https://docs.novu.co/platform/integrations/push/push-webhook.md). With the webhook, our server could send push itself using [`web-push`](https://registry.npmjs.org/web-push), avoiding Firebase.

**Preferences.** Per person, globally by channel and per workflow by channel. A workflow marked critical can't be turned off ([preferences](https://docs.novu.co/platform/concepts/preferences.md)). Because the finest level is the workflow, the free plan allows 5 separately controllable Notification types.

**Timing, grouping, retries, duplicates.**

- Delays and digests are capped at 24 hours on Free, 7 days on Pro and 90 days on Team ([limits](https://docs.novu.co/platform/developer/limits.md)).
- **Email and push sends are attempted once.** A Postmark 429 or 503 means that email is lost unless we react to it ourselves ([retry policy](https://docs.novu.co/platform/developer/delivery-retries.md)).
- Idempotency keys exist but are "not enabled for all organizations"; support has to turn them on ([idempotency](https://docs.novu.co/api-reference/idempotency.md)). A reused `transactionId` is also ignored, but Novu says it is not a substitute ([trigger](https://docs.novu.co/api-reference/events/trigger-event.md)).

**Cancelling or removing.** Pending delays and digests can be [cancelled by transaction ID](https://docs.novu.co/api-reference/events/cancel-triggered-event.md). Messages already sent can be [deleted by the same ID](https://docs.novu.co/api-reference/messages/delete-messages-by-transactionid.md). This is the simplest removal of the three, because we keep one ID per event.

**Browser identity.** Our server asks Novu for a subscriber token, and the browser fetches it from a route in our app. The older HMAC hash is deprecated. Tokens are still rolling out on Novu Cloud, and an organization without them must ask support ([authenticate subscribers](https://docs.novu.co/platform/sdks/authenticate-subscribers.md), [migration](https://docs.novu.co/platform/sdks/authenticate-subscribers/migrate-from-hmac.md)).

**Development and testing.** Development and Production environments, each with its own people and keys ([environments](https://docs.novu.co/platform/developer/environments.md)). Runs in both count ([billing](https://docs.novu.co/platform/account/billing.md)). `npx novu dev` previews workflows written in code, through a tunnel, so it needs a network ([local development](https://docs.novu.co/framework/studio.md)).

**Self-hosting.** The community edition is MIT licensed and has no license cap on events or workflows, but needs MongoDB, Redis and about 4 vCPUs and 8 GB RAM for Novu's services alone ([self-hosting](https://docs.novu.co/community/self-hosting-novu/overview.md)). That is a lot beside one Node process and a SQLite file.

**Data.**

- US or EU (Frankfurt) on free. Feed messages last 30 days on Free and 90 on Pro; activity logs last 24 hours on Free ([security](https://docs.novu.co/platform/additional-resources/security.md)).
- [Deleting a subscriber](https://docs.novu.co/api-reference/subscribers/delete-a-subscriber.md) also removes their messages, preferences and topic subscriptions.
- No self-serve bulk export found; the API can list data.

## Courier

**Free tier and first paid step.** Developer includes 10,000 sends a month. Adding a card moves to Business, at $0.005 for **every** send including the first 10,000, so 11,000 sends cost $55. A send is one template to one person whatever the channels. Sends blocked by preferences, and test sends, still count ([billing](https://www.courier.com/docs/workspaces/billing.md), [pricing](https://www.courier.com/pricing)).

**In-app feed.**

- Live updates, with read, opened and archived state synced across devices ([behaviour](https://www.courier.com/docs/in-app/how-the-inbox-behaves.md)).
- Components for the inbox, a popup menu, toasts and preferences, plus one `useCourier()` hook for our own UI ([React SDK](https://www.courier.com/docs/sdk-libraries/courier-react-web.md)).

**Server rendering.** The components are custom elements that draw only in the browser. Courier says importing them on the server is safe and that no `ssr: false` is needed ([Next.js guide](https://www.courier.com/docs/guides/add-an-inbox-to-nextjs.md)). The source of `@trycourier/courier-ui-core` 2.5.8 has the matching checks for `window` and `HTMLElement`.

**Email.** Uses our Postmark server API token; the message stream can be overridden ([Postmark](https://www.courier.com/docs/integrations/email/postmark.md)).

**Browser push.** The weakest documentation of the three. Pusher Beams has a documented `web` mode ([Beams](https://www.courier.com/docs/integrations/push/pusher-beams.md)), and its free sandbox covers 1,000 subscribers ([Beams pricing](https://pusher.com/beams/pricing/)). The [FCM](https://www.courier.com/docs/integrations/push/firebase-fcm.md) and [OneSignal](https://www.courier.com/docs/integrations/push/onesignal-push.md) pages don't mention browsers. Using them for web push may work but is **unverified**.

**Preferences.** Each Notification type maps to a topic, and a person can opt out or choose channels per topic, including inbox, email and push ([model](https://www.courier.com/docs/recipients/preferences/model.md)). Topics can be marked required ([how they resolve](https://www.courier.com/docs/recipients/preferences/overview.md)).

**Timing, grouping, retries, duplicates.**

- Delay a send up to 31 days, by duration, timestamp or time window ([delay](https://www.courier.com/docs/send/delay-and-schedule.md)). Automations can start on a one-time, recurring or cron schedule ([scheduling](https://www.courier.com/docs/journeys/automations/scheduling.md)).
- Batches wait at most 7 days ([batch](https://www.courier.com/docs/journeys/nodes/batch.md)). Topics can also have daily or weekly digests ([model](https://www.courier.com/docs/recipients/preferences/model.md)).
- Provider errors are retried for about 24 hours, then fail over to another provider or channel if one is set ([routing](https://www.courier.com/docs/send/routing.md)).
- `Idempotency-Key` is remembered for 25 hours, adjustable up to a year ([API overview](https://www.courier.com/docs/reference/api-overview.md)).

**Cancelling or removing.**

- A message still in the pipeline can be [cancelled](https://www.courier.com/docs/api-reference/messages/cancel-message.md), and journeys can be cancelled by a token we choose ([cancel](https://www.courier.com/docs/journeys/nodes/cancel.md)).
- For one already in the feed, an expiry can be set when sending ([expiry](https://www.courier.com/docs/in-app/send-to-the-inbox.md)), or the signed-in person's browser can archive it ([JS SDK](https://www.courier.com/docs/sdk-libraries/courier-js-web.md)).
- We found no documented server call that removes it. There is an [archive request](https://www.courier.com/docs/api-reference/messages/archive-message.md) call "from the message list"; whether that also clears the person's inbox is **unverified**.

**Browser identity.** Our server asks Courier for a token limited to one person and a set of permissions. A token made without `expires_in` never expires, and the SDK doesn't refresh tokens for us ([authentication](https://www.courier.com/docs/in-app/authenticate-users.md), [React guide](https://www.courier.com/docs/guides/add-an-inbox-to-react.md)).

**Development and testing.** Production and Test to start, up to 20 in total. Test has a built-in email provider that reaches only workspace teammates, up to 100 emails ([environments](https://www.courier.com/docs/workspaces/environments.md)). No offline mode found.

**Data.**

- US by default. The EU datacenter (Ireland) needs a paid plan ([residency](https://www.courier.com/docs/security/data-residency.md)).
- Feed messages last 1 year ([behaviour](https://www.courier.com/docs/in-app/how-the-inbox-behaves.md)). Message logs last 30 days on Developer and 90 on Business; journey runs last 95 days ([logs](https://www.courier.com/docs/monitor/logs.md)).
- Export and deletion are done through the API, separately for profile, device tokens and preferences. The list doesn't mention feed messages or logs, so how to erase those is **unverified** ([compliance](https://www.courier.com/docs/security/compliance.md)).

## Other options

These were checked for a reason to rule them in or out, not to the same depth.

| Option          | What stands out                                                                                                                                                                                                                                                                                                                                 | What holds it back                                                                                                                                                                                                  |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MagicBell       | Sends web push with our own keys, no second service ([web push](https://www.magicbell.com/docs/channels/web_push)). React inbox, preferences and push button components ([React](https://www.magicbell.com/docs/libraries/magicbell-react)). HS256 tokens signed by our server ([auth](https://www.magicbell.com/docs/api/authentication/user)) | Free is 1,000 deliveries a month, counted per channel, then $249/month ([pricing](https://www.magicbell.com/pricing)). Postmark isn't among the listed email channels; SMTP is. Feed retention not found            |
| SuprSend        | React inbox with token auth ([React](https://docs.suprsend.com/docs/react-inbox-integration.md)), its own web push ([guide](https://docs.suprsend.com/docs/react-webpush.md)), and [Postmark](https://docs.suprsend.com/docs/postmark.md)                                                                                                       | Free is 10,000 notifications, but preferences, batching and digests start on Business at $250/month ([pricing](https://www.suprsend.com/pricing))                                                                   |
| OneSignal       | Strong web push; free sends reach up to 10,000 web subscribers at a time ([pricing](https://onesignal.com/pricing))                                                                                                                                                                                                                             | "In-app messages" are pop-ups in a mobile app, not a saved feed ([docs](https://documentation.onesignal.com/docs/en/in-app-messages-setup.md)). Useful as a push provider behind Knock or Novu, not as the platform |
| Liveblocks      | React 18 and 19 support ([npm](https://registry.npmjs.org/@liveblocks/react-ui))                                                                                                                                                                                                                                                                | Free allows 200 custom notification events a month ([pricing](https://liveblocks.io/pricing))                                                                                                                       |
| NotificationAPI | Now redirects to Pingram                                                                                                                                                                                                                                                                                                                        | The [pricing page](https://www.pingram.io/pricing) centres on SMS, email and calls: 3,000 free emails a month. Its feed wasn't checked                                                                              |
| Engagespot      |                                                                                                                                                                                                                                                                                                                                                 | The [pricing page](https://engagespot.co/pricing) returned 404, and its [React package](https://registry.npmjs.org/@engagespot/react-component) was last published in May 2025                                      |

## How the platforms fit Cadence

- **Reminders.** Cadence has no job scheduler, so the platform has to hold them. Knock's 365 days and Courier's 31 days cover most cases on free. Novu's 24 hours doesn't.
- **Someone loses their Enrollment, or a comment is deleted.** Novu and Knock can clear the Notification from our server. Courier needs an expiry decided in advance, or an answer to the question above.
- **Settings page.** All three let us build our own preferences screen instead of embedding theirs.
- **Tests.** None runs offline as a hosted service. The existing mailer already swaps Postmark for a local folder when no token is set, and the same pattern would work here.
- **Existing refund emails.** All three accept the Postmark account we have, so moving them is optional.

## Not verified

- How any SDK behaves when rendered on the server under React 19 and React Router 8. Nothing was run; a short prototype would settle it.
- Whether Knock, Novu or Courier accept Firebase Installation IDs in place of the deprecated tokens.
- Courier: browser push through FCM or OneSignal, server-side removal from the feed, and erasing feed messages and logs.
- Novu: which free-plan overage rule is right, and whether a new account has subscriber tokens and idempotency keys switched on.
- Knock and Courier: "no cap found" on Notification types means the pages don't state one, not that they promise none.
