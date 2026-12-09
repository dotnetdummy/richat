# Changelog

All notable changes to RICHAT are documented in this file. Versions match the Docker image tags (`dotnetdummy/richat:<version>`).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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
