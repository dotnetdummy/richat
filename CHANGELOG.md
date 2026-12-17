# Changelog

User-facing and operator-facing changes. The public copy lives in the [install repo](https://github.com/dotnetdummy/richat/blob/main/CHANGELOG.md).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.8.0] - 2026-12-17

### Added

- Added a touch-first reaction peek popover on mobile: tapping any reaction pill now opens an anchored popover listing who reacted (with emoji switcher tabs and an explicit `+1 React` / `Remove` button) instead of toggling blindly, while desktop keeps hover tooltips and single-click toggling.

### Changed

- Moved active huddle controls on mobile into a dedicated full-width live huddle strip directly below the channel header (with a tappable live timer/connection stats pill and evenly spaced mute, deafen, camera, entertainment, devices/share, and leave buttons) and collapsed the redundant `In huddle` drawer pill while viewing the active huddle channel, keeping the channel title and header actions readable without icon overlap.
- Refreshed the mobile message actions bottom sheet with crisp bordered chrome (removing MUI's washed-out elevation overlay), a tinted message preview header with rounded quick-reaction tiles populated by your most frequently used native and server emojis (falling back to the defaults), and grouped inset action cards; desktop right-click quick reactions now use the same frequent emojis.
- Refreshed the shared modal shell, Emoji picker, GIF picker, Voice Soundboard modal, and confirmation dialogs with matching `14px` bordered floating chrome, tinted headers with pill tabs and explicit close buttons, recessed action footers, seamless `emoji-picker-react` theming, Server emoji search, `4:3` touch-accessible GIF tiles, and subtle red styling for destructive confirmations.
- Kept users' online presence active for 60 seconds after a focused channel tab loses focus before transitioning to idle (unread counts and push notifications still trigger immediately, and background tabs opened or reconnected unfocused remain idle).

### Fixed

- Hid emojis the current user has already reacted with from the message reaction emoji picker (both native and server emojis) and made `messages.addReaction` idempotent on duplicate inserts.

## [3.7.0] - 2026-12-17

### Added

- Added a **Sign out other devices** action in Settings → Profile so users on any sign-in provider can revoke sessions on other browsers and phones while keeping the current device signed in; signed-out devices now redirect immediately to `/login` with a notice explaining they were signed out.
- Added optional `SESSION_EXPIRES_DAYS` (default `30`, range `1–365`) and `SESSION_MAX_AGE_DAYS` (default `180`, `0` to disable) environment variables to configure sliding idle session duration and hard maximum session lifetime.

### Changed

- Improved push notification bodies: named channels and group DMs now include the sender's name, Markdown syntax is stripped, inline links shorten to their domain, and GIF-, media-, or link-only messages show concise summaries (e.g. `Alice sent a GIF`, `Alice sent an image`, `Alice shared a link (example.com)`) instead of raw Markdown and URLs.

### Fixed

- Fixed browser session cookies expiring 7 days after sign-in even for daily users: read-only session checks no longer consume Better Auth's sliding refresh without sending `Set-Cookie`, `authorize()` now forwards refreshed session cookies onto responses, long-lived PWA windows (including iOS Home Screen apps) periodically refresh their session cookie via `/api/auth/get-session`, and revoked sessions evict the in-memory session cache immediately.
- Fixed client-side server function calls returning `403 Forbidden` over plain-HTTP LAN addresses by changing `Referrer-Policy` from `no-referrer` to `same-origin` (still stripping referrers on all cross-origin requests).

## [3.6.1] - 2026-12-16

### Changed

- Restored consistent pointer (`hand`) cursors across interactive controls, including buttons, icon buttons, tabs, menus, channel and member rows, active huddles, voice/account docks, and settings navigation.

### Fixed

- Balanced vertical and horizontal padding on message rows and aligned the message hover action toolbar inset evenly on both axes.
- Right-aligned channel list unread dots, huddle badges, and notification icons so default channels no longer leave empty space for hidden mute controls until hovered.
- Removed the duplicate desktop left padding on the main chat pane so the left and right margins around the channel sidebar are evenly matched at 12px.

## [3.6.0] - 2026-12-16

### Changed

- Tightened the bottom spacing below the mobile message composer in channels and threads while the virtual keyboard is open.
- Improved the mobile chat experience: sized the chat shell and modals/search dialogs to the live `visualViewport` height so the channel header stays pinned and modals stay clear of the keyboard, replaced the mobile channel drawer with an edge-swipeable drawer, added right-swipe dismissal for mobile threads, auto-dismissed the keyboard when scrolling up through message history, disabled sticky touch tooltips, and enlarged mobile composer touch targets (`44px` bar with `40×40px` action buttons).

### Fixed

- Fixed the reconnecting/offline status banner collapsing to zero height in the channel flex column and overlapping the top of the message feed and member list.
- Scoped the channel header scroll shadow to the scrollable message column so it no longer casts across the member list or desktop thread panel.

## [3.5.1] - 2026-12-16

### Fixed

- Fixed X.com / Twitter link previews failing with HTTP 403 by using the `Discordbot/2.0` crawler User-Agent for `x.com` and `twitter.com` and adding a `publish.x.com` oEmbed fallback for status URLs.
- Stripped YouTube’s `?is=` share tracking parameter (along with host-scoped share trackers on Reddit, TikTok, and Spotify) from posted links while keeping those query parameters intact on unrelated domains.
- Preserved URLs, query parameters, emoticon shortcuts, and custom emoji codes verbatim inside fenced code blocks (` ``` ` / `~~~`) and inline code spans (`` `...` ``) instead of converting them into Markdown links or emojis.
- Mitigated iOS Home Screen PWA launches getting stuck on unhydrated skeleton screens: SSR HTML now sends `Cache-Control: no-store`, the service worker no longer precaches hashed JS/CSS bundles over immutable HTTP cache, an inline boot watchdog auto-reloads (or shows a tappable Reload bar) if hydration fails to complete, mobile SSR no longer renders the desktop permanent drawer or triggers `useMediaQuery` hydration mismatches, and hung list queries time out and recover faster.

## [3.5.0] - 2026-12-16

### Changed

- Softened top and bottom scroll edges across the channel sidebar, message feed, and thread panel with scroll-aware edge fades, subtle header and bottom-bar shadows, and aligned 12px horizontal/vertical margins around the user settings dock and message composer.

### Fixed

- Fixed blurry/blotchy disabled rendering on the message composer Send icon and prevented a 2px composer height jump on the first keystroke.
- Fixed huddle participant status badges (camera, screen share, mute, and soundboard ignore) rendering behind framed user avatars.
- Fixed toast notification text and icons rendering dark instead of white on filled dark-mode toasts.
- Fixed huddle presence detection so participants stay online while speaking and during a post-speech grace window (5 minutes unmuted, shortened to 1 minute when muted) and never appear offline while in a huddle.
- Fixed the Admin → Server branding live preview highlighting the selected `#general` channel with the accent color instead of the sidebar's neutral grey selection style.

## [3.4.0] - 2026-12-15

### Added

- Added full channel customization for private (and admin-managed public) channels: multi-line descriptions (now editable on private channels too), custom channel icons (native/custom server emojis, curated vector icons, or uploaded images), accent colors, channel banners (gradient presets or uploaded images), a clickable Channel Info popover (working on both desktop and mobile with clickable description links), an upgraded empty-channel welcome card, Quick Switcher icons and description search, Live Huddles custom channel icons, an optional per-channel "Allow all members to edit" toggle, Leave Private Channel for 3+ person group rooms, and personal pinned channels at the top of the sidebar.
- Added a **Show user avatars in messages** toggle in Settings → Appearance → Display to display each member's avatar (with their avatar frame) beside chat messages with inline timestamps.

### Changed

- Upgrade runs `0014_channel_customization` (`channel.customization` JSONB column and `channel_asset` table for uploaded channel icons and banners).

## [3.3.0] - 2026-12-15

### Added

- Added Admin **Server** customization (`/admin/branding`) so operators can distinguish multiple Richat instances across desktop PWAs, browser tabs, and OS notifications: custom server name, optional short name (Dock / taskbar / Home Screen / push titles), sign-in description, custom icon upload (auto-generating favicons, Apple touch icon, dynamic iOS splash images, and 192/512/maskable PWA icons) plus a built-in monogram/emoji quick icon generator, server default accent color (presets or custom hex, overridable per user in Settings → Appearance), optional PWA window title bar tint (`theme_color`), and an optional sidebar header banner (presets, accent gradient, or uploaded image) with live multi-surface previews.

### Changed

- Served `/manifest.json` dynamically from the server with cache-busted icon URLs so installed desktop PWAs pick up custom server names, icons, and titlebar colors without rebuilding.
- Upgrade runs `0013_server_branding` (`server_setting` and `server_asset` tables plus `server_changed` NOTIFY trigger).

## [3.2.0] - 2026-12-15

### Added

- Added a collapsible **Live Huddles** hub at the top of the channel sidebar showing active huddles, private lock indicators, participant rosters, screen-share / watch-party badges, and one-click Join/Switch (with your own joined huddle minimized to a compact row), plus live huddle badges on collapsed channel sections, the mobile drawer button, and clickable live status in the Members list (`In #channel` / `In huddle with …`).
- Added optional `DATABASE_MIGRATE_OWNER_ROLE` and `DATABASE_MIGRATE_RUNTIME_ROLE` environment variables so boot migrations can `SET ROLE` to the target owner role before applying DDL and grant table/sequence privileges on `public` and `auth` to the runtime role afterward.

### Changed

- Moved the unjoined channel huddle Join action exclusively into the highlighted live participant strip (removing the duplicate join button from the channel header while keeping the Start voice button when no huddle is active) and ensured unjoined viewers still see the participant strip when a huddle member has their camera on.

### Fixed

- Awaited engine startup and boot migrations in session authorization so the first request after an upgrade cannot query newly added tables before migrations finish.

## [3.1.1] - 2026-12-13

### Fixed

- Fixed messages occasionally failing to appear in channels until refreshing or switching channels: SSE reconnects now resync channel and message lists, incoming channel alerts invalidate stale cached message lists for closed channels, and open channels automatically catch up if a live delivery is missed.

## [3.1.0] - 2026-12-13

### Added

- Added profile customization in Settings → Profile: choose a built-in display font or upload a custom server font (`.woff2`, `.woff`, `.ttf`, `.otf`), set a solid or gradient username color, set a custom status (emoji + short message, also editable in one click from the bottom-left account menu), pick a gradient or uploaded profile card banner, add an animated or themed avatar frame, set a flair tag (supporting custom server emojis), choose a personal huddle entrance sound, and display earned top-3 mini-game leaderboard badges.
- Added personal Appearance controls for UI accent color, message density (Comfortable / Compact), and a toggle to hide custom username styles, plus a Voice & Video toggle for member huddle entrance sounds.
- Added Admin Media management for shared server custom fonts (`Fonts` tab in `/admin/media`) and storage accounting for custom fonts and profile banners in `/admin`.

### Changed

- Upgrade runs `0010_user_profile_customization`, `0011_user_banner`, and `0012_custom_fonts` (user profile customization fields, uploaded profile banners, and shared custom server fonts).
- Redesigned the member profile popover with a compact banner header, overlapping framed avatar, and thought-bubble status, and removed the copy-username button.

## [3.0.1] - 2026-12-10

### Fixed

- Removed `viewport-fit=cover` from the viewport meta tag so Home Screen PWAs on iPhone no longer get an extra bottom gap under the chat composer.

## [3.0.0] - 2026-12-09

### Added

- Right-clicking messages, sidebar channels, or members on desktop opens native-style context menus (with quick reactions, quote, thread, copy, pin, edit, delete, channel notifications, mark as read, and mention actions) instead of the browser menu, while keeping native copy/paste/spellcheck inside inputs and text selections.
- Clicking a member in the Members list opens a profile popover with their live status, role, and quick actions to message them, mention them, or copy their username.
- Dropping files anywhere over the message list or thread panel attaches them to the composer with a full-pane drop overlay, and stray file drops no longer navigate away from the app.
- Added a `System` appearance option in Settings that automatically follows your OS light/dark theme, a live offline/reconnecting status banner inside the chat shell, and dynamic window titles (`#channel — RICHAT` with unread count) paired with an unread/mention dot on the tab favicon.
- Clicking your account pill in the bottom-left dock opens an account menu with quick access to Settings, Quick Switcher, Keyboard Shortcuts, and Sign out.

### Changed

- Controls now use the OS system font, sentence-case buttons and tabs, themed message links without visited-purple underlines, cleaner focus-visible rings, and locked overscroll/image-drag behavior so the desktop and mobile shells feel like an app rather than a web page.
- Modernized the channel sidebar with flush alignment, compact uppercase collapsible section headers (with collapsed-section unread dots), `14px` rounded rows matching the Members panel, hover-reveal default notification icons, and row-shaped loading skeletons.
- Redesigned Settings into a fixed-height two-column desktop window (`Profile`, `Appearance` with live theme preview cards, `Notifications` with compact single-line sound rows, `Voice & Video` with grouped toggle rows, and `About`) with a dirty-state save/reset footer.
- Refined the sign-in screen into a compact centered card that fits above the fold without scrolling, added smooth transitions and explicit close (`×`) buttons across modals and search/switcher overlays, and tightened the message hover toolbar styling.
- Direct-message channels now show the other person's avatar and live online/idle dot in the sidebar and channel header instead of `#`, unread channels use clean indicator dots and bold labels instead of flashing red animations, threads anchor cleanly at the top, and switching channels on mobile no longer pops up the virtual keyboard unexpectedly.
- Sending, editing, deleting, pinning, and reacting to messages now update the UI optimistically with automatic rollback and an error toast if a request fails.

### Fixed

- Added `viewport-fit=cover` and aligned PWA manifest theme/background colors (`#0e0e0e` / `#0b0b0c`) so standalone iOS/desktop PWAs extend cleanly under safe areas without splash color flashes.
- First-time visitors now get the full default sidebar (240px) and thread panel (400px) widths instead of collapsing to the minimum width when no saved width is in local storage.
- Pressing `Escape` now closes open menus and context menus instead of being intercepted by the global mark-as-read shortcut.
- Non-owner admins can no longer reset another admin's password, revoke another admin's sessions, or reach Better Auth's raw `/api/auth/admin/*` endpoints.
- Link-preview SSRF checks now reject hex-normalized IPv4-mapped IPv6 addresses (such as `[::ffff:127.0.0.1]`), Steam OpenID callbacks validate `openid.return_to`, `openid.claimed_id`, and `errorCallbackURL`, and upload endpoints reject unauthorized or oversized requests before buffering.
- The service worker clears cached private media when signed out and revalidates custom emojis in the background so re-uploaded emoji names update.
- Richat Overlay now asks you to approve remote HTTPS sites in the overlay window before letting them connect for annotations or background voice keys.
- Voice huddles and live updates now stay connected when navigating to `/admin` or `/developers`, and clean up media streams cleanly when signing out.
- Huddle game highscores update live without broadcasting stale values or losing concurrent score writes, and failed sign-ups no longer consume single-use whitelist invites.
- Switching channels or hovering sidebar links no longer repeats auth/provider lookups on every transition, webhook delivery sleeps when idle instead of polling Postgres every second, completed/failed webhook deliveries are pruned by retention, and media-pack ZIP export/import runs asynchronously without stalling live chat or voice.

### Security

- Updated runtime and framework dependencies (including `better-auth`, `@tanstack/react-start`, `zod`, `undici`, `ws`, `web-push`, and `emoji-picker-react`) to resolve known security advisories.

## [2.11.1] - 2026-12-08

### Fixed

- During a call, the device menus in the huddle header list microphones, speakers, and cameras, so you can switch without leaving the huddle.
- A selected microphone is the one that opens. If echo cancellation, noise suppression, or automatic gain cannot be applied to it, Richat opens that microphone without them and tells you. Chrome's extra "Default - {device}" row is hidden when the real device is listed. Choosing a microphone while the speaker is still Default also selects that device's speaker.

## [2.11.0] - 2026-12-06

### Changed

- Upgrade runs `0009_push_subscription_endpoint` (one push subscription row per browser endpoint).

### Fixed

- Opening Richat saves this browser's current push subscription again, so notifications keep arriving after the phone's token changes. Settings shows push as enabled only when this browser has a subscription.
- Scrolling up through message history stays steady while images, GIFs, and link previews load, and new link previews at the bottom keep the list scrolled to the end.

## [2.10.0] - 2026-11-17

### Added

- Typing `:shortcut` in the message composer shows a short list of matching emojis. Arrow keys move the highlight, and Enter, Tab, or a click inserts the one you want.
- Admins can register an integration that posts and reads as its own user. It can receive signed webhooks for new messages, or catch up by reading channel history. The reference is at `/developers`.

### Changed

- Upgrade runs `0008_integration_hub` (integration accounts, tokens, channel grants, and webhook deliveries).
- In a channel set to Only mentions, the app badge counts a message only when it mentions you or quotes one of your messages. The channel list blinks while that mention or quote is still unread, including after a reload.
- Editing a channel cannot drop an integration that is already a participant. Remove it by changing that integration's channel grants.

### Fixed

- A link written with its own label, such as `[google](https://example.com)`, keeps that label. A bare link still shows the address.
- `@Name.` mentions that person and leaves the period as text. A display name that itself ends with a period still matches the whole name.

## [2.9.0] - 2026-10-17

### Added

- Search messages with ⌘⇧F / Ctrl+Shift+F, or the search icon in the channel header. Results cover every channel you can read, or only the open channel. Spoilers stay hidden in the results. Opening a result jumps to that message.
- Jump to a message from a quote that is not on screen, a copied message link, or a pinned message. Copy link is on the message toolbar and in the message actions menu.
- Composer text is kept per channel and per thread in this browser until you send or clear it, including after a refresh.
- `__text__` is underlined, and a message can be at most 8,000 characters.
- Fenced code blocks are colored by language, and each block has a copy button.

### Changed

- Upgrade runs `0007_message_text_search` (a search index on message text).

## [2.8.1] - 2026-10-08

### Added

- Spoilers hide text until it is clicked. Wrap it in `||`, or select it and press ⌘⇧S / Ctrl+Shift+S. Quotes, thread previews, the message actions sheet, and push notifications show the word spoiler.

### Fixed

- On iPhone and iPad, the @ mention list and other menus line up with the control that opened them while the keyboard is open.

## [2.8.0] - 2026-10-02

### Added

- Members (⌘U / Ctrl+U) lists people in the channel, grouped Online, Idle, and Offline. A focused tab is Online; a background tab is Idle. Public channels list everyone on the server; private channels list participants. Desktop keeps the list beside the channel and remembers whether it is open. Phones open it from the header. The button tooltip includes how many are online.
- On a phone, the channel menu shows a dot when another channel is unread, using the same mute and mention rules as the channel list.
- Admin overview, users, retention, and media tables sort by column.

### Changed

- Who is here now opens Members instead of only the people viewing the channel or in the huddle.

### Fixed

- Saving an edit, or pressing Escape while editing, returns focus to the composer.

## [2.7.1] - 2026-09-24

### Fixed

- Linux overlay AppImage no longer bundles `libwayland-*`, so Fedora / newer Mesa hosts paint the UI instead of a blank window with `EGL_BAD_ALLOC` (WebKitWebProcess).
- Linux overlay no longer aborts when annotations start (avoids `tao`’s click-through unwrap on Wayland by setting the GTK input shape directly).
- Linux overlay defaults to the X11/XWayland GDK backend so it can cover the shared monitor while staying transparent (native Wayland fullscreen made the overlay opaque).

## [2.7.0] - 2026-09-23

### Added

- `PG_POOL_MAX` (default 20) sets the database pool size. `PG_STATEMENT_TIMEOUT_MS` (default 30000, `0` disables) caps each query.
- `/health` returns JSON readiness (`engine`, `database`, `listener`) and answers 503 until the engine has started or while the database is unreachable.
- `LOG_FORMAT=json|pretty` (JSON by default in production). Production logs a metrics line each minute: open SSE streams, pool usage, and message load times.

### Changed

- Dependencies are now updated to latest, including Material UI 9, Vite 8, and a newer Nitro nightly. Generic OAuth2 sign-in now uses `/api/auth/callback/oauth2` with PKCE on. Update the identity provider redirect URI if it still points at `/api/auth/oauth2/callback/oauth2`.
- The Richat Overlay helper is a Tauri app, so the macOS and Windows downloads are much smaller. macOS may ask again for Input Monitoring and Accessibility, because the app identity changed.
- The server validates env values at boot and refuses to start with a list of every malformed setting (numbers, booleans, URLs, `ICE_SERVERS`, partial VAPID keys). Missing VAPID keys only log a warning.
- Graceful shutdown on `SIGTERM`/`SIGINT`: pending last-seen writes are flushed and database connections are closed (5 s limit).
- Migrations take a Postgres advisory lock, so two containers starting together no longer race.
- Upgrade runs two migrations: `0005_slim_channel_notify` (smaller channel change notifications) and `0006_thread_and_retention_indexes` (thread and retention indexes; drops indexes duplicated by primary keys).
- Retention deletes in batches of 1000 rows to avoid long table locks.
- Uploaded files, GIFs, sounds, avatars, and emojis support `ETag`/304 and byte ranges, so audio and video seeking does not re-download the file.
- Sessions are cached in memory for up to 30 seconds; role changes and removed users apply immediately.
- Games and party mode load their code only when active in the joined huddle.
- The Docker image no longer installs a second copy of the dependencies; the server output is self-contained.
- Reactions and file attaches reload the message without thread and quote queries.

### Fixed

- The overlay window’s macOS permission note is hidden on Windows and Linux.
- Realtime recovers after the Postgres listener connection drops: it reconnects with backoff and clients refetch channels, messages, users, and voice state.

## [2.6.0] - 2026-09-20

### Added

- Switch microphone, speaker, and camera from the huddle header without opening Settings. The dock stays mute, deafen, and leave.

### Fixed

- Trusted JWT login recovers with a full reload when the reverse-proxy token expires.
- Voice device pickers show Default instead of a blank value.

## [2.5.0] - 2026-09-18

### Added

- Word Bomb on the huddle: type a word that contains the shown syllable before the timer; last player with lives wins.
- Pictionary tweaks: first player in the lobby chooses 1–8 rounds and starts the game.
- Mute and volume for screen-share audio on the huddle stage and pop-out.

### Changed

- Poker raise uses +/- by the big blind plus Min / half-pot / pot / all-in presets instead of a slider.
- Poker shows remaining players' hole cards on their seats at a contested showdown.
- Poker cards, felt, deal/showdown motion, and the turn countdown are easier to follow.

### Fixed

- Pictionary guesses overlay no longer clips the latest line when more than two guesses are in.

## [2.4.0] - 2026-09-11

### Added

- Quote a message in a channel or thread. The original author is mentioned for alerts even if the body has no `@`.

### Changed

- The "general" public channel stays first in the sidebar, with a divider under it when there are other public rooms.
- Other live huddles in the sidebar use the incoming-call color without the pulse, distinct from the green huddle you are in.

### Fixed

- Screen share no longer stays on Connecting after a drop: a connected peer with no screen track is rebuilt, prolonged ICE disconnects rebuild instead of only restarting ICE, and a single remote video is treated as the share when the camera flag is stale.

## [2.3.0] - 2026-09-10

### Added

- `KLIPY_PRIVACY=true` restores server-side KLIPY search, the GIF proxy, mixed Explore results.
- Bare email addresses in messages become mailto links.

### Changed

- KLIPY GIF search and images load in the browser by default. Explore is KLIPY-only, with a Search KLIPY field. Existing operators who want the previous IP-hiding proxy must set `KLIPY_PRIVACY=true`.
- Noise suppression in Settings → Voice & Video runs on this device and falls back to the browser if that cannot start.

### Fixed

- Voice huddle ICE from a rolled-back or later offer is held until the remote SDP matches, so `addIceCandidate` no longer throws during glare or renegotiation.
- Voice activity and speaking rings use an AudioWorklet clock instead of the deprecated ScriptProcessorNode.
- Screen-share overlay selects the only matching display automatically.

## [2.2.0] - 2026-09-09

### Added

- Trusted JWT login via a reverse-proxy header (`AUTH_TRUSTED_JWT_HEADER`). When that header is present, visitors are signed in automatically.

### Changed

- KLIPY GIF images are fetched by the server. Browsers load them from Richat instead of KLIPY's CDN, including in existing messages.

## [2.1.1] - 2026-09-08

### Added

- `DATABASE_URL_ENV` to read the runtime Postgres URL from a differently named variable (default `DATABASE_URL`).
- Optional `DATABASE_MIGRATE_URL` / `DATABASE_MIGRATE_URL_ENV` so boot migrations can use a different Postgres role than the app.

## [2.1.0] - 2026-09-07

### Added

- Screen share encoding (Quality or Compressed) next to frame rate, in Settings and in a popover before you share.
- Names on screen-share annotations at each person's latest mark, including on the presenter's overlay.

### Changed

- Starting a screen share from the huddle opens a popover with last-used frame rate and encoding, then Share screen runs the browser picker.

### Removed

- Laser tool from screen-share annotations. Pen is the default.

### Fixed

- The local speaking ring now follows what you are sending (mute, push-to-talk, and push-to-mute), not raw mic level.

## [2.0.1] - 2026-09-06

### Added

- Short description of the app under `About` in settings.

## [2.0.0] - 2026-09-06

- Public release. Read more at [RICHAT.net](https://richat.net)
