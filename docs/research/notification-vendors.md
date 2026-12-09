# Hosted vendors for Cadence's Notification Feed

Research for [#10](https://github.com/sattyani/cohort-005-project-fork-1/issues/10) (map [#9](https://github.com/sattyani/cohort-005-project-fork-1/issues/9)). Gathered 2026-12-09 from vendor docs, pricing pages, SDK repos, and the npm registry. This doc lays out the options. It does not choose one; that decision belongs to ticket #11.

Context: Cadence is a React Router v7 app with a Node server and SQLite. Hard requirements are a **headless API or React hooks** (we build the feed UI with Cadence's own components) and a **free tier good enough for prototyping, dev, and tests**.

Candidates: Knock, Novu, Courier, SuprSend, MagicBell, plus Stream Activity Feeds as a credible "other". Engagespot was also considered. Its latest releases are `@engagespot/node` 1.7.0 (Nov 2024) and `@engagespot/react-hooks` 3.0.1 (May 2025) per `npm view`, so it is dropped as a low-activity option.

## Comparison table

| Criterion | Knock | Novu | Courier | SuprSend | MagicBell | Stream Feeds |
|---|---|---|---|---|---|---|
| Headless React hooks | Yes: `@knocklabs/react` `useNotifications` + `useNotificationStore` | Yes: `@novu/react` `useNotifications`, `useCounts`, `useNovu` | Yes: `@trycourier/courier-react` `useCourier()` | Yes: `@suprsend/react-core` `useFeedData`, `useFeedClient` | Weak: current `@magicbell/react` documents components only; legacy `@magicbell/react-headless` (5.5.1) is no longer in the main repo | Yes: `useAggregatedActivities`, `useNotificationStatus` |
| Free tier | 10,000 messages/mo, unlimited environments | 10K workflow runs/mo, 2 environments, 30-day Inbox retention | 10,000 sends/mo (Test env sends count too) | 10,000 notifications/mo, multiple environments | 1,000 deliveries/mo, 1 project | 5,000 activities + 125K API calls/mo |
| First paid tier | Starter $250/mo (50K msgs, then $0.005) | Pro $30/mo (30K runs, then $1.20/1K) | Business $0.005/send, no free allowance | Essentials $100/mo annual (50K, then $2/1K) | Startup $249/mo (50K) | Start $499/mo annual |
| Real-time | Managed WebSocket | WebSocket; hooks auto-update | WebSocket via `inbox.listenForUpdates()` | Socket; `feed.new_notification` event | Persistent connection | WebSocket events |
| Trigger from Node | `@knocklabs/node` workflow trigger | `@novu/api` `novu.trigger` | `@trycourier/courier` `client.send.message` | `@suprsend/node-sdk` `workflows.trigger` | REST broadcasts (`magicbell-js`) | `getstream` server client |
| Browser auth | RS256 JWT signed by our server (`signUserToken`), "enhanced security mode" | HMAC-SHA256(secretKey, subscriberId) → `subscriberHash` | JWT minted via `POST /auth/issue-token`, scoped | ES256 JWT signed by our server, `refreshUserToken` | HS256 user JWT signed with project secret | Server-issued user token |
| Email later | Same workflow, add email step | Same workflow, 20 email providers | Same template, multi-channel | Same workflow, multi-channel | Email channels (SES, SendGrid, …) | No; feeds only |
| Environments / test | Unlimited isolated envs (dev + prod + custom) | Dev + Prod on Free; custom on Team+; MIT core can run locally | Test + Production per workspace | Multiple environments | 1 project on free | Separate apps |
| Read / seen / archived | seen, read, archived, interacted | read, seen, archived, snoozed | read, opened, archived (+ unread, unarchive) | seen, read, unread, archived, interacted | read/unread, archive (seen not documented) | seen, read |
| Feed retention | Unlimited ("can be configured") | 30 days Free, 90 days Pro/Team | 1 year | Per-message/template expiry (recommends ≥15 days) | Not stated | Not stated |
| Pagination | Cursor (`after`/`before`), `page_size` ≤ 50 | `limit`, `hasMore`, `fetchMore` | `setPaginationLimit`, cursor | `pageSize`, `fetchNextPage` | Infinite scroll (component) | `loadNextPage` |
| Fan-out | ≤1,000 recipients per trigger; subscriptions for more | ≤100 recipients per trigger; topics fan out | Array `to`; lists/audiences | ≤100 recipients per trigger; bulk trigger | ≤1,000 recipients per broadcast; topics | Follow-based fan-out |

## Vendor notes

### Knock

- **Pricing:** Free is $0 with "up to 10,000" messages/month and unlimited isolated environments. Starter is $250/month with 50,000 messages, then $0.005 each. Log retention is 30 days (90 on Enterprise). Feed retention is "Unlimited… No limit, but can be configured." The Free plan shows Knock branding on prebuilt components. ([pricing](https://knock.app/pricing))
- **Feed items persist:** "In-app feed notifications are available indefinitely," even after message logs expire. ([data retention](https://docs.knock.app/manage-your-account/data-retention))
- **Headless:** `@knocklabs/react` provides `KnockProvider`, `useKnockClient`, `useNotifications(knockClient, channelId)`, and `useNotificationStore(feedClient)`. These expose `items` plus `metadata.unread_count` and `unseen_count`. The feed client offers `fetch()`, `markAsSeen`, and `markAllAsSeen`. Headless hooks do not auto-mark items as seen. ([headless feed](https://docs.knock.app/in-app-ui/react/headless/feed))
- **States and real-time:** Messages can be seen, read, interacted with, or archived. Feeds filter by status and return aggregate counts. A managed real-time service pushes new messages over a WebSocket. Order is reverse-chronological and fixed, and messages cannot be edited after sending: "archive it and retrigger." ([feeds overview](https://docs.knock.app/in-app-ui/feeds/overview))
- **Pagination:** Cursor-based, `page_size` 1–50 (default 50), `after`/`before`. There is a bulk message-status update endpoint. ([API reference](https://docs.knock.app/reference))
- **Auth:** "Enhanced security mode" is off by default, and while it's off the public key alone can act as any user. With it on, our server signs an RS256 JWT (`sub` = user id) using `signUserToken` from `@knocklabs/node`. Default expiry is 3600 s, and `onUserTokenExpiring` lets the client refresh. ([security](https://docs.knock.app/in-app-ui/security-and-authentication))
- **Triggering:** Up to 1,000 recipients per trigger call; use subscriptions for larger lists. Recipients can be identified inline. Also supports `cancellation_key`, an `Idempotency-Key` header (24 h), and `tenant`. ([trigger API](https://docs.knock.app/send-notifications/triggering-workflows/api))
- **Environments:** Development and production, plus ordered custom environments. Data is isolated per environment, each has its own API keys, and workflow changes are promoted with commits. ([environments](https://docs.knock.app/concepts/environments))
- SDKs are actively released (`@knocklabs/node` 1.43.0, `@knocklabs/react` 0.15.1, both modified Nov–Dec 2026, per npm).

### Novu

- **Pricing:** Free is $0 with 10K runs/month, unlimited subscribers, 2 environments, 24 h activity-feed retention, 30-day Inbox feed retention, and Novu branding. Pro is $30/month with 30K runs and 90-day Inbox retention. Team is $250/month with 250K runs and up to 10 environments. Headless components are included on all plans. ([pricing](https://novu.co/pricing))
- **Headless:** `@novu/react` provides `useNotifications`, which handles loading, pagination (`hasMore`, `fetchMore`), and real-time updates. `useCounts` gives unread/unseen counts and `useNovu` gives the client. `novu.on('notifications.notification_received')` exposes raw events. ([headless mode](https://docs.novu.co/platform/inbox/headless-mode))
- **`useNotifications` options:** Filters `read`, `seen`, `archived`, `snoozed`, `tags`, `data`, `severity`, and `createdGte`/`createdLte`, plus `limit` and `realtime`. It returns `readAll`, `seenAll`, `archiveAll`, `archiveAllRead`, and `refetch`. ([hook docs](https://docs.novu.co/platform/sdks/react/hooks/use-notifications))
- **Auth:** Our server computes `HMAC-SHA256(NOVU_SECRET_KEY, subscriberId)` as lowercase hex and passes it as `subscriberHash`. HMAC is enabled per environment on the Novu In-App integration. ([prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production))
- **Triggering:** `@novu/api` `novu.trigger`, with a "Maximum number of recipients can be 100" per request. Topics fan out to subscribers, and each subscriber counts as a billable run. An `Idempotency-Key` is recommended. ([trigger reference](https://docs.novu.co/api-reference/events/trigger-event), [trigger concept](https://docs.novu.co/platform/concepts/trigger))
- **Environments:** Free gets Development and Production only. Each environment has its own `applicationIdentifier` and secret key, and workflows are published from Dev to Prod. ([environments](https://docs.novu.co/platform/concepts/environments))
- **Open source:** The core is MIT-licensed (the enterprise folder is commercial). It supports in-app, 20 email providers, SMS, push, and chat. ([GitHub](https://github.com/novuhq/novu)) The repo links a "run Novu locally" guide, which could be one route to vendor-free local tests; we did not confirm how suitable it is.

### Courier

- **Pricing:** The Developer plan is free with up to 10,000 sends/month, and sends from the Test environment count the same as Production. Business charges $0.005 per send with no free allowance. Custom environments are Enterprise-only. ([pricing](https://www.courier.com/pricing))
- **Headless:** `useCourier()` from `@trycourier/courier-react` (v9, React 18+) exposes `inbox` with feeds, `totalUnreadCount`, and actions: `readMessage`, `unreadMessage`, `openMessage`, `clickMessage`, `archiveMessage`, `unarchiveMessage`, `readAllMessages`. Pagination uses `fetchNextPageOfMessages` and `setPaginationLimit`. ([custom inbox](https://www.courier.com/docs/in-app/build-a-custom-inbox), [React SDK](https://www.courier.com/docs/sdk-libraries/courier-react-web))
- **Real-time:** `inbox.listenForUpdates()` opens the WebSocket. ([React SDK](https://www.courier.com/docs/sdk-libraries/courier-react-web))
- **Auth:** Our backend calls `POST /auth/issue-token` with scopes `user_id:<id> inbox:read:messages inbox:write:events` and an `expires_in`. The SDKs don't refresh tokens, so we must re-mint and call `signIn` again. ([auth](https://www.courier.com/docs/platform/inbox/authentication))
- **Retention:** Courier "keeps inbox messages for 1 year, including archived ones." A per-message expiry can drop a message earlier. ([inbox behaviour](https://www.courier.com/docs/in-app/how-the-inbox-behaves))
- **Triggering:** `client.send.message` from `@trycourier/courier`. An array in `to` creates one send per recipient; lists and audiences fan out. Supports an `Idempotency-Key`. Keys are per environment and carry no prefix, so you can't tell Test from Production by looking at a key. ([send](https://www.courier.com/docs/platform/sending/send-message))
- A strength: one template can send both email and inbox, and opening the email marks the inbox message read. ([inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview))

### SuprSend

- **Pricing:** Free is $0 with 10,000 notifications/month, "Multiple Environments", 30-day log retention, and a headless inbox, with SuprSend branding. Essentials is $100/month billed annually, with 50K notifications then $2/1K. Business is $250/month. ([pricing](https://www.suprsend.com/pricing))
- **Headless:** `@suprsend/react-core` provides `SuprSendProvider`, `SuprSendFeedProvider` (`pageSize`, `stores`, `tenantId`), `useFeedData` (`notifications`, `apiStatus`, `pageInfo.hasMore`), `useFeedClient`, and `useFeed` (reachability). ([React headless](https://docs.suprsend.com/docs/react-headless))
- **States:** `markAsSeen`, `markAsRead`, `markAsUnread`, `markAsArchived`, `markAsInteracted`, `markAllAsRead`, `markBulkAsSeen`. Socket events include `feed.new_notification` and `feed.store_update`. ([JS in-app feed](https://docs.suprsend.com/docs/js-inapp-feed))
- **Auth:** Enhanced security mode uses an ES256 JWT signed by our server with claims `entity_type: subscriber`, `entity_id`, `exp`, and an optional tenant `scope`. The client takes a `refreshUserToken` callback. ([client auth](https://docs.suprsend.com/docs/client-authentication), [React SDK](https://docs.suprsend.com/docs/react-sdk))
- **Retention:** Inbox items expire per template or per message, which deletes them rather than archiving. The docs recommend ≥15 days. ([inbox template](https://docs.suprsend.com/docs/in-app-inbox-template))
- **Triggering:** `@suprsend/node-sdk` `workflows.trigger(new WorkflowTriggerRequest(...))` allows "upto 100 recipients", inline recipients, `tenant_id`, and `idempotency_key`, and supports bulk triggering. ([npm README](https://www.npmjs.com/package/@suprsend/node-sdk))
- A self-hosted option exists ([install guide](https://docs.suprsend.com/docs/self-hosted/suprsend-installation-guide)).

### MagicBell

- **Pricing:** Builder is $0 with 1,000 deliveries/month and 1 project. Deliveries are counted per channel. Startup is $249/month with 50,000 deliveries. ([pricing](https://www.magicbell.com/pricing))
- **Headless:** The current `@magicbell/react` (1.14.0) documents only components (`Provider`, `Inbox`, `FloatingInbox`), with no hooks. The older `@magicbell/react-headless` (5.5.1 on npm) is no longer in the `magicbell-js` repo's `packages/` folder (now `cli`, `codegen`, `magicbell-js`, `service-worker`, `utils`). A headless feed would mean using the REST user API directly. ([React docs](https://www.magicbell.com/docs/libraries/magicbell-react), [repo](https://github.com/magicbell/magicbell-js))
- **Auth:** HS256 user JWT with `user_external_id`/`user_email` and `api_key`, signed with the project secret. ([user auth](https://www.magicbell.com/docs/api/authentication/user))
- **Fan-out:** Broadcasts take 1–1,000 recipients, which can be users or topics. ([broadcast](https://www.magicbell.com/docs/primitive/broadcast))
- The 1,000/month free quota is tight for dev and tests.

### Stream Activity Feeds (other)

- **Pricing:** Build is free with 125,000 API calls and 5,000 activities/month. Start is $499/month billed annually. There is a $100/month Maker credit for teams of under 5 people with under $10k MRR. ([pricing](https://getstream.io/activity-feeds/pricing/))
- **Feed features:** Notification feed groups with seen/read tracking, `useAggregatedActivities`, `useNotificationStatus`, and WebSocket events. Unread/unseen counts are capped at 100. ([notification feeds](https://getstream.io/activity-feeds/docs/react/notification-feeds/))
- **Fit:** A social-feed engine with no workflows and no email, so adding email later would mean a second vendor. Listed for completeness.

## Points the decision depends on

1. **Free tier for tests:** Knock, Novu, Courier, and SuprSend all give about 10K/month. Courier counts Test environment sends against the quota. MagicBell (1K) and Stream (5K activities) are tight.
2. **Environments:** Knock is the only one with unlimited isolated environments on Free. Novu has Dev + Prod. Courier has Test + Prod. SuprSend has "multiple". This matters for separating local dev, CI, and production (an open question on #9).
3. **Retention on the free/low tier:** Knock keeps feed items indefinitely. Courier keeps them 1 year. Novu keeps them 30 days on Free and 90 days on paid plans. SuprSend uses per-template expiry.
4. **Fan-out to every Platform Admin:** All of them handle it. Per-call caps are Knock 1,000, MagicBell 1,000, Novu 100, and SuprSend 100. Topics, subscriptions, and lists cover larger groups.
5. **Auth model:** Knock and SuprSend use asymmetric JWTs that we sign locally (no network call). Novu uses an HMAC of the subscriber id (simple, but it never expires). Courier needs an API call to mint each token. MagicBell uses an HS256 JWT.
6. **Paid step-up:** Novu Pro is $30/month. SuprSend Essentials is about $100/month. Knock Starter and MagicBell Startup are about $250/month. Courier charges $0.005 per send from the first send.

## Ranked shortlist (input for #11, not a decision)

1. **Knock.** Best fit on paper. It has first-class headless hooks with seen/read/archived plus counts, unlimited environments and indefinite feed retention on Free, locally signed RS256 tokens, 1,000 recipients per trigger, and email added as a workflow step. Downside: the paid tier jumps straight to $250/month.
2. **Novu.** Strong headless hooks (most complete filter and bulk-action surface) and the cheapest paid step ($30/month). An MIT core may allow local runs. Downsides: Free keeps Inbox items for only 30 days, offers just 2 environments, and caps triggers at 100 recipients; HMAC tokens don't expire.
3. **SuprSend.** Full headless state API, ES256 tokens, multiple environments, and a cheap Essentials tier. Downsides: 100 recipients per trigger, retention depends on expiry settings, and the docs are thinner (some pages 404).
4. **Courier.** Good hooks, 1-year retention, and an excellent email + inbox story. Downsides: Test sends count against the 10K quota, there is no included allowance once you pay, and every token is minted via an API call.

Not recommended: **MagicBell** (no current headless hooks; 1K free deliveries) and **Stream** (no email path, no workflows).
