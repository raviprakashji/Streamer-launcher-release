## [v5.0] - 2026-12-31
### Added, Enhanced & Fixed (vs v4.8.2)

#### Liquid Glass UI & Top Bar Navigation
- **Liquid Glass engine & live backdrop blur**: Added shared glass tokens, drawables, and live/cached backdrop blur sampling (supporting static bitmaps, crossfades, and dynamic backdrops).
  - Replaced double-border sheen with a single directional rim across pills and cards.
  - Locked pills to calibrated dark glass (fixing washed-out light pills and overlay ghosting) with adaptive bright-wallpaper chrome glass.
  - Synced blur updates immediately with zero lag across wallpaper switches, Continue Watching (CW) backdrops, live video, minimalist CW cards, pooled cards, and frosted dock (including `frostedVeilShader` Int cast fix).
- **tvOS-style Top Bar Pill Rail & Top Bar Settings**:
  - Added `Pure text`, **`Icon + Text` (default)**, and `Only icons` styles, plus slide animation options (**`Liquid Elastic` default**, `Crisp Spring`).
  - Locked `topBarLabel` strictly to `Only icons` mode and synced the rail whenever Live TV or Search visibility changes.
  - Pinned the right edge, replaced the Zen Mode exit jump with a smooth ~150ms fade-swap, restored long-press Quick Settings → System Settings, mirrored `upFromTopEdge`, moved icon loading onto `AppExecutors.imageIo`, and fixed return focus after exiting QS/menus.
- **Horizontal Clock | Date | Weather Glass Pill**:
  - Added the compact horizontal capsule layout (`Clock | Date | Weather`), locking Clock style under Glass pill mode.
  - Center-aligned the date row under both digital and analog clocks, and routed `DPAD_UP` from Score and Now Playing pills to the Glass pill weather section.
- **Score & Now Playing Glass Capsules**:
  - Upgraded both pills to Liquid Glass capsules, matched Now Playing pill height to the Score pill (`31dp`), sharpened text contrast and unfocused fill opacity, and added padding plus divider spacing around the Now Playing info focus pill.
- **Unified Overlays, Menus & Quick Settings**:
  - Unified Quick Settings, Notifications, Power Menu, Bluetooth Connected Devices, Score dropdown, Streamer Settings floating sheet, `holdMenu` popovers, `AerialScenePickerBar`, CW cards, channel cards, shelf tabs, and frosted dock onto Liquid Glass.
  - Inverted `+` / `-` edit-mode badges on focused white QS tiles, reused QS tile views/backgrounds across opens and refreshes, removed the QS→Settings flash, and sped up overlay transitions.
  - **Clickable system notifications**: Tapping notifications in the QS Notifications panel now opens them via `PendingIntent`, honors `FLAG_AUTO_CANCEL`, and falls back to launching the source app for expired/history-only items.
  - **Reminders from QS**: Opens the Watch Reminders dialog cleanly over QS without screen flashing and restores entry-point focus on Back.
  - **QS `DPAD_RIGHT` focus routing**: Strictly prioritizes `Now Playing → Score → Weather → 1st dock app` based on availability.
  - **Power Menu**: Widened panel, shortened confirm titles to prevent truncation, and reset confirm state immediately when focus leaves a tile.
  - **Notifications hygiene**: Auto-clears notifications older than 24 hours and filters out the Streamer Home button accessibility reminder.
  - **Animation scale persistence**: Keeps saved QS animation scale intact across late boot and wake resets.

#### Continue Watching, App Channels & Backdrop Previews
- **Continue Watching & Channels Tabs**:
  - Added per-app **Continue watching & Channels** tabs with `Where it shows` and `Card style` cyclable on click, Backup & Restore sync, and remote config support.
  - Granted `READ_TV_LISTINGS` in ADB, QR, and LADB setup commands.
  - Separated **YouTube**, **TizenTube**, and **SmartTube** CW rows by package name so they no longer merge or overlap.
  - Retains up to 20 Watch Next items per app (without changing Classic top 20), pins shelf heights against bounce, adds lazy fallback tabs with a CW-first cold-boot guard, tightens CW/tab/preview gaps (`Gravity.BOTTOM`), aligns Classic tabs and row flush at `48dp`, shows shortened `· <App>` shelf hints in both Classic and Minimalist, pins the active dock tile & focus label while browsing CW/channels, and resyncs `homeGap` when tab/title visibility changes.
  - Added per-tab SWR caching, disk persistence, coalesced discovery scans, 300ms thumbnail gating, idle prefetch, tab-focus sync, and probe error logging.
- **TMDB & YouTube Card Backdrop Previews**:
  - Added smooth A/B **Card backdrop preview** with high-res textless TMDB backdrops and title logos (`0ms` RAM / `40ms` disk dwell), inflated lazily via `cwPreviewStub`.
  - Added YouTube thumbnail backdrops across CW and channel cards, local MediaSession backdrop saving, fallback ladders, and poster decode failure logging.
  - Linked YouTube CW items to video IDs (hiding unplayable entries), stopped upscaling small `<480px` MediaSession thumbnails, and softened baked YouTube `1:1` pillarboxes with blurred ambient feathered wings.
- **Streamer Music Dock Channels**:
  - Added **`Jump back in`**, **`Release Radar`**, and **`Favorites`** (`8` liked songs + `6` favorite artists + `6` favorite playlists/albums; empty tabs hidden; `1:1` square art) when Streamer Music is pinned on the dock.
  - Upgraded channel card thumbnails to `=w544-h544` and added crisp focus backdrops (songs prefer `maxresdefault.jpg` / `hq720.jpg` first with `=w1200-h1200` cover fallback and feathered ambient wings; wide artist banners stay full-bleed).
- **CW / Channels / Sofadrop / Discover Hardening**:
  - Hardened TMDB matching (Unicode, sports `vs`, noise regexes, `404`/`429`/transient error handling, `preferTv` fallback, `isStale`), MediaController IPC off main thread, `BitChordYtMusicClient` session locking, YT Music bootstrap, Discovery null-safety, CW startup/scrim Z-order/Option A glow race/rapid-reentry timers/pooling/caches, and `RecyclerView.findContainingItemView` null-guards (**Fixes `STREAMER-LAUNCHER-18`**).
  - Fixed Sofadrop TV IMDb IDs, flipped cert values, logo/backdrop picking, recency, providers, retries, persisted SIMKL anime ID mapping (ending 15-call N+1), and `6 MB` download cap.
  - Cached Discover feedback JSON & dismissed IDs in memory with atomic writes, switched Discover cards to `ViewOutlineProvider` + `RGB_565` (`1280px` cap, skipped backdrop LRU, pooled HTTP, debounced IMDb), and fixed the `SELECT` feedback branch.

#### Home-Only Picture-in-Picture (PiP)
- Added **Home-only PiP** with smooth frame handoff (sharing a single `SurfaceTexture` across fullscreen and PiP), removed the `getBitmap`/morph stall, kept `GuideActivity` warm, moved `ZZZ` to settings, and fixed `infoBtn` tint.
- Suppressed automatic screensaver during active PiP (while still permitting manual screensaver launch), fixed entry flash/focus/scrim/scroll issues, and prevented `onResume` dock focus restore from stealing Home PiP focus.

#### Streamer Music, Synced Lyrics & PO Token
- **Cold-Boot Queue Persistence**: Persists and restores the full queued playlist across reboot/cold boot (**Music only, never Live TV**) and registers the Now Playing pill listener at boot.
- **Synced Lyrics Typography & Fixes**:
  - Applied bundled **Plus Jakarta Sans** + **Noto Sans Devanagari** (Regular `400` + Bold `700`, OS fallback for other scripts) across **Homescreen**, **Screensaver**, **Streamer Music player**, and **`MusicHudOverlay`**.
  - Restored cold-boot homescreen lyrics and prevented stale queue `posMs` when resuming from the Now Playing pill.
  - Restored background LRCLib candidate search after `/api/get` returns synced lyrics so the **`↻ 1/N` switcher** is available again.
  - Exported and restored per-song lyric sync offsets (`music_lyric_offset_*`) in **Backup & Restore**.
  - Left the lyrics area blank on cut videos whose duration differs by more than `15s`.
- **Video Mode & Counterpart Matching**:
  - Restored counterpart video probing so the Audio/Video toggle appears, kept video mode playing continuously when minimized to the background pill, and scoped the Stream Info overlay to the Playing screen while pausing live wallpapers/trailers on pause.
  - Improved official music video matching: rejected slowed, lofi, and fan-edit uploads, preferred full official MVs over lyrical/spam clips across labels/typos/movie-suffix collisions, and backfilled search durations.
  - Prevented paused playback from resuming or showing toasts in the background.
- **Search, Navigation & Feeds**:
  - Kept dictated search text editable until Search is pressed, added a **Clear** button to Music, Multiview, and Icon Pack search inputs, fixed right-column `DPAD_UP` / `DPAD_DOWN` routing to `See All` on the Search All tab, and retried blank Music home feeds instead of caching empty shelves.
- **PO Token & YouTube Client Hardening**:
  - Isolated WebView PO-token capture into a short-lived **`:potoken`** process (removing in-process fallback, deferring fetch, blocking non-essential subresources, and keeping self-kill armed in `onDestroy` to reclaim Chromium RAM).
  - Triggered capture on bot-check exhaustion without timeout blacklisting, hardened retry cooldowns/kill race/probe timeouts, persisted InnerTube session tokens with a charts-only loader, and rethrew `CancellationException`.
- **Music Performance**: Lazy OkHttp `imageClient` & off-main PO-token cache load, lazy `Dispatchers.IO` scope, `trimMemory` hook, deferred video probe, 15fps waveform, lyrics sleep/off-callback, favorites caches, skipped hidden banner updates & marquee, and `setHasFixedSize` tuned cleanly across Music `RecyclerView`s.

#### Live TV, Glance Preview, Trailers & Stream Info
- **Liquid Glass Live TV Glance Preview**:
  - Redesigned Channel Glance as Liquid Glass matching the CW/top-pill translucent blurred wallpaper tint.
  - Moved the **`LIVE`** indicator (amber until video plays, green when playing) and **focusable mute/unmute icon badge** below the video (disabled from focus when video is not playing); kept muted by default per app.
  - Silently pauses playing Music when unmuted and resumes immediately when muted or focus moves away; marks Live TV inactive when ExoPlayer is idle.
- **Live TV UX & Hardening**:
  - Replaced channel long-press menu emojis with matching vector icons, kept video track active across background minimize and reopen, and omitted duplicate programme titles matching the channel name.
  - Kept OkHttp `publicsuffixes.gz` in APK with release verification (**Fixes `STREAMER-LAUNCHER-J`**).
  - Replaced `startForegroundService`/`stopService` with a state machine and debounced stop (**Fixes `STREAMER-LAUNCHER-14`**).
  - Capped low-RAM player/multiview buffers, disabled audio decoding on muted Glance previews, streamed cache parses, cleared Guide caches, cached ellipsized programme ranges in `Grid.onDraw`, and cancelled banner animations.
- **Global Stream Info Overlay**: Added a Button Mapper **Stream Info** overlay reading live ExoPlayer stats in-process with hardened external parsing.
- **Trailers**: Switched trailer playback to `TextureView` with a 4K fallback ladder, fixed re-attach and HUD auto-hide, and wired PO-token init, pairing, invalidation, and retry on rate limits.

#### Screensaver, Widgets & Custom JSON Wallpapers
- **Live Synced Lyrics on Screensaver**:
  - Added **Set Lyrics on Screensaver** toggle (default **ON**, dimmed/non-clickable when Now Playing pill is off) and **Set lyrics font size** (**`Normal`**, **`Big` `14/17sp`**, **`Bigger` `22/27sp` Bold `700`** full-canvas left-aligned directly under the Now Playing pill; respects transliteration).
- **Screensaver Widgets Polish**:
  - Switched Screensaver Clock/Date/Weather to the horizontal Liquid Glass pill aligned to homescreen margins.
  - Decoupled backdrop and text opacity (also on Home dim pills), tightened widget text shadows with hidden padding to avoid clip edges, vertically centered date and weather with clock, detached duplicate widgets, and skipped burn-in shifts while hidden.
- **Activation Menu**: Added Screensaver **Activation** options (`Off`, `Double-press Back`, `Default TV timing`) with `WRITE_SECURE_SETTINGS` / Local ADB guidance when disabling TV screensaver.
- **Independent Custom JSON Wallpaper Source for Screensaver**:
  - Separate endpoint/config with Backup & Restore and LAN Remote setup, direct launch from the Ambient Screensaver tile, auto-refresh after switching presets, cancellation of stale in-flight fetches, and in-place progress updates without stealing focus.
- **Wallpaper Rotation, Transitions & Stability**:
  - Switched `1h`, `6h`, and `24h` wallpaper rotation to phase-aligned scheduling and eliminated cold-start double advance and main-thread `prepKey` I/O.
  - Eliminated screensaver exit flash with immediate overlay removal and generation guarding; deferred `SurfaceView` removal out of window visibility traversal (**Fixes `STREAMER-LAUNCHER-16`**).
  - Switched Aerials to `SurfaceView` with 720p/buffer caps, low-RAM `LoadControl`, shared `StreamerHttpClient` (Aerials + DRM), recycled stale bitmaps, and optimized Aurora.

#### Sports Hub & Match Scores
- **Reminders & Score Dropdown**: Added **Set/Remove reminder** for upcoming matches across all sports (populated `startMs` including tennis), opened match details in Sports Hub on score dropdown long-press (ignoring held `DPAD_CENTER` repeats), and preserved `cricketScore` focus on return.
- **CricAPI Cleanup**: Removed dead CricAPI key UI and remote/QS plumbing; polished the Home score pill.
- **Accuracy, Layout & Timezone Fixes**:
  - Fixed cricket score/pause/bowled-bowler/extras/super-over parsing, tennis results/tiebreaks/sort-before-cap, NBA boxscore swaps, and nation-name word boundaries.
  - Centered compact scorecard, modal, and team stats columns; switched cards to a 2-line layout eliminating score overlaps; used weather-city timezone for upcoming match times across all sports; showed venue or format instead of duplicating start times; fixed Sports Hub modal gap, reminder lookup, and compact selector badge order/overflow.
- **Performance & Reliability**: Hardened feed cache concurrency, deduplication, TTLs, and ESPN schema fidelity; fixed `SportsActivity` executors, lifecycle, manifest, layout collisions, terminal UI, and TalkBack; fixed `CricketOverlay` pinning, BackupRestore prefs/reset, Screensaver pills, and StreamInfo integration; eliminated a 100% CPU disk-cache callback loop, cached date formatters, pooled feeds with ETag/today TTL/idle poll, reused origin-local card shaders, moved scorecard fetches out of `onDraw`, and added unit test suites.

#### App Dock, All Apps, Icons, Folders & Shortcuts
- **Focus Effects & Dock Polish**:
  - Moved the **Crisp white** animated orbiting focus border to a dedicated **App in focus** toggle.
  - Added app-color focus glow, `1.11×` lift, `2dp` ring, and wider pill padding; aligned pre-punched `ALPHA_8` halo cutouts; settled `OrbitingBorderDrawer` after `2.5s` idle with a shared `Handler`; cached glow sprites; enabled hw-accel, rounded corner clipping, and sharp `FocusRing` on the overlay dock.
- **Icons, Apps, Folders & Shortcuts Hardening**:
  - Preserved custom banners on built-in Streamer tiles after cold start; fixed icon-pack `None`-state desync, dock thumbnail cache races, and `cachedPackPkg` clearing.
  - Hardened thumbnail cache, icon pack loading/picker, shape rasterizer, glow cache, App model/repository lifecycle/reconcile, folder collage/cleanup, shortcut pin/delete leaks, `INSTALL_SHORTCUT` refresh, in-place icon reset refresh, All Apps/Dock edit & focus guards, `AppLocker` enforcement, and request code `4007`.
- **Discover & All Apps Transitions / Clipping**:
  - Eliminated flashes navigating between All Apps and Discover (`P2 ↔ P3` keeping outgoing pages opaque and fading top-layer `allApps` over opaque `rowsScroll`).
  - Snapped All Apps scrolling to whole rows, waited for layout before applying the initial row window on cold open, clipped scrolled-off top row labels at `paddingTop`, scrolled past previous row labels when entering from Discover, cleared accessibility focus before detaching views, fixed lazy `dockPillView` typing, and removed `setHasFixedSize(true)` on 6 search/catalog `RecyclerView`s flagged by `lintVitalRelease`.

#### Focus Recovery, Home Interception, Controls & Diagnostics
- **Entry-Point Focus Recovery**: Guaranteed `homeFocusable` and dock/entry-point focus recovery on Weather sheet HOME dismiss, Page 1 DPAD loss, Home override reentry, all external Home returns (no dock #1 flash), LocalSend launch/Back, screensaver wake (`pendingReturnFocusViewId` + Page 1 widgets), and overlay closes (QS, Cricket, Trailer, Calendar, Search, Music, Settings, WeatherSheet, StreamerControls) by transferring focus before hiding scrims or unlocking `rowsScroll`.
- **HomeOverride & Boot Redirects**:
  - Moved all `HomeOverride` Accessibility IPC onto a dedicated worker thread (**Fixes `STREAMER-LAUNCHER-13`**).
  - Shortened volume bypass, added a zero-IPC Android TV Home redirect fast path, guarded against duplicate mid-boot redirects & early-boot misses, redirected Google TV `BootMode DispatchActivity` on wake, added post-resume focus grace, cached launcher flags, dropped `KEY_UP` `rootInActiveWindow` IPC, and unregistered `miTvScreenObserver` on unbind.
- **Streamer Controls, Screen Time & Diagnostics**:
  - Deduplicated `NetworkStats` totals by UID (no shared system UID inflation), bypassed Android 11's 5-minute `getProcessMemoryInfo` throttle for fresh PSS/storage TTLs, and aligned sidebar RAM bar, network link badge, Manage count, and Active Tasks label.
  - Added dedicated stats executor, Kids WAL/`60s` batching, non-Kids Curfew `60s` batching + lazy `CurfewStore`, `ContentObserver`-cached DNS/MiTV state, BT/dexopt tuning, and QS leaf alpha optimization.
  - Hardened overlays (`AppLocker`, nav, labels, clipping, fallback parity), added Button Mapper detection timeout + teardown cancel, upgraded Reminders watchdog/overlay/atomic IO/async app picker, and improved bugreport capture (`wake_trace` preservation + rapid-resume storm guard).

#### SIMKL, Calendar, LocalSend, Remote, Backup, Files & i18n
- **SIMKL & Calendar**:
  - Stopped leaking the SIMKL Bearer token to TMDb; fixed 0-show disk cache miss, clock skew, hard-backoff, `250ms` spacing, atomic token refresh tri-state, token validation, `Semaphore(2)`, `flightKey` dedup, memory-trim protection, hydrate without disk rewrite, `ForYou` cache guard, Calendar no-fallback, POST `429` backoff, and unit tests.
  - Streamed SIMKL JSON/OkHttp auth and moved snapshot/watched disk I/O off `publicationLock` with `fsync`.
  - Added Calendar ETag `304`, streamed cache reads, async init, timeout cancellation, debounced detail, atomic writes, empty TMDB meta skip, raw poster byte streaming, and hoisted `SimpleDateFormat`.
- **LocalSend v2.2 & LAN Remote**:
  - Hardened LocalSend to pure-Kotlin **v2.2** (session/token/`409`/`422`, no redirects/proxy, scan cancel, serialized scans, idle thread expiry, pool eviction, doubled announce interval, updated test).
  - Bounded Remote HTTP queues, made `cachedHtml` volatile, made setup server async/daemon, and serialized `LocalAdb`.
- **Backup & Restore**: Streamed export/inspect, deleted staged restore zips, added zip-bomb caps, batched prefs commits, aligned shortcut/folder icon paths with full icon-cache clears on restore/reset, exported `zen_prev_cw_backdrop` & `music_lyric_offset_*`, shared `ZenModePrefs` (fixing fallbacks & dropping dead `zen_prev_shortcuts`), and cleared liked-songs cache on import.
- **Files & USB OTG**: Added `UsbMassStorageClient` volume close helpers, `4 MB` thumb read cap, streamed exFAT bitmap, chunked cluster init, targeted cache invalidation, and 720p `RGB_565` previews.
- **Networking & Weather**: Consolidated raw `HttpURLConnection` usage onto `StreamerHttpClient`, disconnected connections in `finally` (WeatherSheet, Sofadrop, ReminderLogo, Bing, Calendar), and hoisted shared `RangeBar` shader fields.
- **Localization (`ar`, `fr`, `tr`)**: Restored double-encoded UTF-8 strings and added missing Continue Watching / Settings keys.
- **Build**: Reused release signing config for debug builds when present.

#### Performance, Memory, Storage & Cold-Boot Optimization
- **Cold Boot & ART Baseline Profile**: Deduplicated cold-boot init, staggered post-resume GC waves, served Frame 1 dock icons from cache (deferring thumbnail encodes & full `PackageManager` reload by `1.2s`), added `StartupTimeline` phase logs, moved hidden home views behind `ViewStub`s (`auroraWallpaper`, `wallpaperPlaceholder`, `clockRight`, `cwPreview`, `homeLyrics`, `homePip`), and fixed/expanded `baseline-prof.txt` for `MainActivity`, `HomeOverride`, and startup classes.
- **Storage Offloading (`JsonFileStore`)**: Added atomic `fsync` + `.bak` recovery `JsonFileStore` and migrated `simkl_watched_cache`, `cached_watch_progs`, `dock_snapshot_v1`, and large `home.xml` JSON blobs out of `SharedPreferences`; guarded/debounced `last_dock_pkg`; cached Live TV progress & Music liked songs in memory; capped non-M3U reads to `6M` chars; dropped poster/SearchImageLoader `fsync` with `24 MB` prune; dropped duplicate `button_mappings`.
- **Sentry & R8**: Disabled Session Replay, tracing, and non-crash telemetry in production (removing auto-init/perf providers and replay artifact); trimmed redundant broad R8 keep rules and disabled `allowBackup`.
- **Rendering, Animations & Input**: Exact closed-form critically-damped spring in `SmoothTvScrollView`; paused infinite animations on window hide & guarded `AuroraLiveView` resume; throttled orbiting border to `30fps`, `SmartResume` ring to `10fps`, and cancelled `DockPill` shimmer on detach; tuned D-pad repeat (`20/85ms`), skipped `closeAllApps` dock rebuild, deduped `ButtonMapper`, guarded scroll alpha writes, and switched progress bar to `scaleX`; dropped double root bg, tall HW layers, RV focus rebind storms, CW fading edge, sub shadows, unfocused elevation, and double `clipToOutline`; added `StorageBarView`; replaced analog clock `setShadowLayer` blur with offset strokes; cleared closed settings/calendar/`allAppsGrid` trees.
- **Memory Caps & Background Polling**: Byte-bounded `IconShapeHelper` (`ALPHA_8`), `AppThumbnailCache` (`2.5 MB`, dup-decode fix), `IconPackManager`, `Music`, `GuideImg`, `AppFolder`, `CustomShortcut`, `FileAdapter`, `ccAppIconCache`, and baked `LruCache` (`2 MB` each); capped GIF/artwork/video-thumb/custom-icon decodes, `1280px` Sofadrop on low-end TVs, and `1080p` video wallpapers; `RGB_565` sports logos; recycled hardware screenshot bitmap; compacted backup JSON; wired `trimMemory` hooks; used `applicationContext` in `TrailerPlayerManager`; gated WatchNext observers on resume, dropped Programs observer, shrank RV caches, pruned controller proxies, offloaded `NotificationHistoryStore` writes, paused overlays on Dream, stopped idle reminder watchdog, gated BT refresh asleep, auto-stopped BLE scan, slept Gallery loop via `wait/notify`, hoisted hot `Regex`/`SimpleDateFormat` allocations, filtered media notifications, and set CW poll to `2m` with off-main art scaling and `320px` `cw_media` prune.

#### Reverted / Superseded Intermediate Iterations
- `3ac7c5c` (audio-mode text prompt in video mode) — reverted by `3b16603`.
- `448b869` (`ROLE_HOME` / IME key-filter bypass) — reverted by `77b5818`.
- `d505c2b` (initial vertical Glass pill box) — replaced by horizontal capsule in `7300bb5` → `d8078c1`.
- `b02f2e1` (cut-video lyrics prompt text) — updated to blank area in `f5efa2e`.
- `06a8d28` (in-card / `PLAY_PAUSE` Live TV mute chip) — moved to below-video focusable badge in `01e6d8d`.
- `6f0ae11` (`3x`) / `812df9e` (`2x` regular) screensaver `Bigger` lyrics — finalized at `1.6x` (`22/27sp` Bold `700`) in `a891b72`.

## [v4.8.2] - 2026-12-24
### Fixed (vs v4.8.1)
- **Discover catalogs navigation deadlock**: Added a `650ms` safety timeout tied to `pageTransitionToken` in `returnFromPage2ToPage1()` and reset `isReturningToPage1` in `resetToHomePage1()` and `handleInProcessHomePress()` so canceled nested transitions can no longer leave users stuck on Discover.
- **Same-version hotfix display in Updates**: Removed the redundant `newerVersion(...)` check inside `showUpdatesSubpage()` so it trusts `UpdateManager`'s `info.hasUpdate` flag and properly shows the clickable install row for future same-version hotfixes.
- **HOME key on scrolled app dock**: Pressing `HOME` now resets `dockWindowStart = 0` and focuses the first app in the dock (index `0`) instead of clamping to the first visible app of the scrolled window.

## [v4.8.1] - 2026-12-24
### Added, Fixed & Enhanced (vs v4.8)
- **Custom JSON Wallpaper & Smooth Wallpaper Transitions**:
  - Added **Custom JSON Wallpaper** rotating batch engine (`30` batch / `50` pool, `30m` default rotation, `12h` refresh, `15m` failed retry backoff, `2 MB` JSON cap, `25 MB` image cap, HTTPS-only redirects) with zero-dependency `org.json` dot-notation path resolution (`data.path`, `data[0].path`, `results.urls.regular`, root array `download_url`).
  - Added one-tap presets (**Wallhaven SFW Toplist 1080p+**, **Wallhaven SFW Nature**, **Picsum Photos**), TV setup submenu (Presets, Endpoint URL, Image JSON path, Optional HTTP headers, Test endpoint, Rotation, Next, Fetch 30, Clear cache, Cached count), and **Custom JSON Wallpaper** card in **Add from Mobile** with delta-only save and masked header preservation.
  - Added optional single/multi-line HTTP header support (`Authorization`, `X-API-Key`, `User-Agent`) with CR/LF stripping, auth headers restricted to the JSON endpoint host (only `User-Agent` forwarded to image CDNs), masked display/logs, and sensitive headers stripped from plaintext backups.
  - Automatically skips portrait images (`outHeight > outWidth`), fits every landscape image to uniform `1920×1080` (`16:9`) via `WallpaperHelper.fitWallpaper`, and backs up/restores URL, JSON path, rotation interval, and non-sensitive headers.
  - Replaced `TransitionDrawable` with an independent two-`ImageView` `centerCrop` crossfade (`R.id.wallpaper` + `R.id.wallpaperCrossfade`) to eliminate scaling/aspect-ratio jumps during and after wallpaper changes.
- **Live TV IPTV Upgrade, Multi-View & Reminders**:
  - Added **VOD seeking & scrubbing** (`−10s / +10s` on single DPAD Left/Right, hold-to-scrub, seek bar, media keys) and persistent **VOD resume position** across channel switches and restarts.
  - Added **Auto-play last channel** (on by default), **Numeric channel entry (`0–9`)**, **Catch-up / Archive playback** (`catchup-days` / `tv_archive`), and **Sleep timer** (`15 / 30 / 60 / 90 min` or end of current program).
  - Added **Audio Track & Video Quality** selector (`Auto / 4K / 1080p / 720p / 480p`) and Sleep timer in Streamer Launcher–style menus, plus consistent compact **`i` Stream Info ("Stats for Nerds")** icon pill showing resolution, fps, bitrate, codecs, and dropped frames.
  - Added **per-source HTTP headers** (`User-Agent`, `Referer`, `Origin`, plus `#EXTVLCOPT:` tags in M3U and optional fields in Add from Mobile).
  - Upgraded **Multi-View channel picker** with top source selection and category/sub-category filters matching Live TV home, respected hidden categories/sub-categories/channels, and fixed channel list overflow over dropdowns.
  - Long-pressing a future EPG program and choosing **Set reminder** now directly sets the reminder for that program's start time without a time picker.
- **Streamer Music Playback Recovery, Video Matching & Stream Info**:
  - Added 5-part playback recovery: `DefaultLoadErrorHandlingPolicy(3)` transient IO retries, 10s mid-playback stall watchdog with position-preserving re-resolve/fallback (max 2 attempts), state-complete `togglePlayPause()`, broadened recoverable errors (`410`, `EOF`, `SocketTimeoutException`, `Source error`), buffering spinner + Pause icon sync, and `MusicPlayback` state-transition logging.
  - Added YouTube PO-token helper, JioSaavn 320 kbps fallback, faster extraction, hiding/disabling the **Video** toggle when no playable video stream exists, and improved counterpart video scoring (`v2:`) so audio and video tracks match accurately.
  - Added compact **`i` Stream Info ("Stats for Nerds")** pill across all 3 Music modes (audio-only, non-fullscreen video, fullscreen video) with shared toggle state and `1s` refresh; audio mode displays the dark glass box inset inside the playback card over the album art with zero spillover.
- **Idle Mode, Dim Homescreen Components & Screensaver Timing**:
  - Fixed **Idle Mode Timeout vs Ambient (Screensaver)** so returning via Back/Home shows the full active UI and restarts the idle timer from zero instead of resuming already dimmed.
  - Fixed **Home button** not cleanly exiting dim mode by calling `resetDimTimer()` in `onNewIntent()`, `handleInProcessHomePress()`, `resetToHomePage1()`, and `finishPage1Bloom` instead of restoring only the dock.
  - Standardized **Dim homescreen components** to **Option A** (**ON = `40%` opacity**, **OFF = hidden `0%`**), added **`Dim Clock widget`** toggle (default ON, backed up/restored), fixed inverted `dim_continue_watching` logic in `refreshWatchNext()`, and hid **Focused app preview**, **Live TV Channel Glance**, and **Radial blur** when dimmed.
  - Renamed **`Cricket score pill`** → **`Match scores pill`** in Screensaver widgets.
  - Expanded `openScreensaverSettings()` intent chain for Android TV / Google TV Ambient screens and added an in-app **Screensaver timeout picker** fallback (`1 / 2 / 5 / 10 / 15 / 30 min` / `Never` + `Open TV Settings`) using `WRITE_SETTINGS` → paired `LocalAdbManager` → `ACTION_MANAGE_WRITE_SETTINGS`.
- **Performance, Visual Polish, Settings & ESPN-Only Migration**:
  - Eliminated jarring **Streamer Settings** scroll on low-RAM TV GPUs by removing `requiresFadingEdge="vertical"` offscreen `saveLayer`, enabling `clipChildren` / `clipToPadding` on `SmoothTvScrollView`, tuning spring `omega0` (`10.0f` → `16.0f`), and adjusting key-repeat delay (`75ms` → `110ms`).
  - Kept header icons, clock, date, weather, and HDMI badge white when **Photo Fade** is active, and removed `if (themeChanged)` guards so contrast refreshes reliably whenever wallpapers load or switch.
  - Fixed **All Apps** clipping in `All Apps → Home → Discover` order with whole-row-aligned bottom scrolling and `clipChildren="true"`.
  - Disabled **Clock format** row (`Digital only`) when **Clock style** is set to Analog.
  - Completed **ESPN-only match scores** migration (removed CricketData API key from Add from Mobile and score fetching), fixed `STREAMER-LAUNCHER-Z`, fixed Sports Hub cards flashing light-to-dark on open (`fill.alpha = 255`), and made **Add from Mobile** save only changed fields.

## [v4.8] - 2026-12-22
### Added, Fixed & Enhanced (vs v4.7.2)
- **Sports Hub & Match Scores**:
  - Added native TV **Sports Hub** with ESPN feeds, Cricket filter parity, ±14-day progressive schedule/results window, newest-first results, compact scorecard columns with dismissal types, match dates, full scorecard view on results, scroll clamping, wider Results cards with bottom summary, and local 12-hour selected-city timezone formatting (including Home score pill & dropdown subtext).
  - Added **Streamer Sports** matching app icon/banner, A–Z sorted **Add to App Grid** menu entry, **Button Mapper → Streamer features → Streamer Sports**, **Watch app picker** (3rd-party apps + Streamer Live), Home pill pinning & long-press sync, ESPN disk caching to eliminate 14-day open flicker, SVG icons replacing emojis, shader/row/PM/scorecard `LruCache` optimizations, and dt-based smooth scrolling.
  - Improved Sports Hub open flash, D-Pad focus chip contrast, and strict **Match scores** toggle wiring (removes pill immediately and skips cache loading when OFF).
- **Custom Manual Watch Reminders & Live TV Reminders**:
  - Added **Custom Manual Watch Reminders** accessible from **Quick Settings → Reminders**, **Button Mapper → Watch Reminders**, and **LAN Remote → Controls** (supporting one-shot date + time or repeating weekdays, optional movie/show title, and AlarmManager scheduling).
  - Redesigned the TV dialog into a compact 720p 2-column layout with a drum-style `▲ / ▼` time picker, **Custom**, **Streamer Live**, **Streamer Music**, 3rd-party apps, and an allow-list of pre-installed streaming apps (YouTube, YouTube Music, Netflix, Prime Video, Disney+/Hotstar, SonyLIV, Zee5, JioCinema, Spotify, Plex, Apple TV, VLC, Kodi, Max, Hulu, Paramount+, Peacock, Tubi, Twitch, Crunchyroll).
  - Added **15s auto-dismiss** and **stay until dismissed** reminder options (remembering the last picked choice) to both Live TV channel reminders and custom watch reminders.
- **App Dock, Focus Effects & Clock**:
  - Updated **Frosted Glass** dock pill to a clean uniform translucent frost with hairline rim and brighter focus outline, and added focus **sheen** across all dock themes.
  - Added **`Crisp white (Focus)`** under **Dock & icon theme → Tile border** with a zero-allocation **animated orbiting white `SweepGradient` border** + soft outer halo across all dock themes (never dimmed by border opacity, stops immediately on unfocus/detach).
  - Added optional **`Radial blur`** toggle (default **OFF**) under **Dock & App Grid → ICONS** (directly below *Focused app preview*) with vivid chromatic dominant-color extraction (e.g. YouTube → red), tighter radius, and fixed clipped bottom edge.
  - Added configurable **Clock** date formats, stacked layout, and smart hiding.
- **Live TV, Glance & Multi-View**:
  - Added **Live TV Channel Glance** overlay (reuses active background ExoPlayer, always enables muted live video preview when Channel Glance is ON — removed redundant toggle), Live TV header icon, and preview/HUD fixes.
  - Added automatic multiview pane switch to backup source on stream error.
  - Fixed **Streamer Live** dock tile (`streamer:live`) to show Live TV Continue Watching channels just like pinned channel shortcuts.
- **Streamer Controls, Security, Quick Settings & LAN Remote**:
  - Added **App Locker** with D-Pad PIN masked input, unlock focus handling, and `DPAD_RIGHT` navigation from App Locker directly to the unlock code field.
  - Added **AutoStart on Boot** manager.
  - Added **Smart Resume** wake-up card with 15s timeout and focus trap.
  - Added **Ad Block Private DNS** Quick Settings tile (with long-press) and **LAN Remote** controls, **Notification History** panel, and Quick Settings clipping fixes.
  - Preserved focused tile across Quick Settings panel rebuilds, and fixed focus briefly hopping to the first dock app when dismissing Quick Settings into another overlay (e.g. Open Streamer Settings).
  - Added **QR & web portal APK/APKS/XAPK installer** and smooth scrolling across all **LAN Remote** tabs (`Remote`, `Apps`, `Settings`, `Controls`).
  - Added **BT remote connected** alert mute toggle and top-bar-safe popup layout.
  - Protected core D-Pad and Enter navigation keys from accidental interception in **Button Mapper**, and added **Streamer Live** to Button Mapper.
- **Screensaver, Weather, Files & Music**:
  - Added lightweight 40% opacity **Screensaver Widgets** (clock, weather, cricket, Now Playing) across all screensaver modes (Dream, Overlay, and In-place).
  - Added **Live TV Now Playing** to screensaver widgets via zero-overhead `LiveTvPlaybackManager.peekActiveChannelName()`.
  - Fixed dead arrow keys after waking from screensaver via **Back** or **Home** by restoring `homeFocusable(true)`, `topBar` focusability, fallback targets, and an `80ms` post-detach safety re-request.
  - Added **CPCB Indian AQI** standards for India locations (keeping European standards for other countries).
  - Enhanced **Streamer Files** with navigable Favorites, persisted view/sort, hidden filter, MediaStore categories, and improved sidebar focus contrast.
  - Enhanced **Streamer Music** with clean header icon, lyrics polish (`SyncedLyricsEngine`), standby playback/error fixes, and live progress bar ticker in video and fullscreen mode.
- **Performance, Navigation & Stability**:
  - Added Frame-1 dock snapshot with silent reconcile, `AppThumbnailCache` optimizations, deferred non-Frame-1 IPC, `prefs.all` `folderPathMap` scan & live wallpaper deferral, updated `baseline-prof.txt` baseline profile, `StartupTimeline` logging, and converted Page-2 catalogs (`layout_catalogs_page2.xml`), cricket modal (`layout_cricket_modal.xml`), and legacy `topBar` container (`layout_topbar_legacy.xml`) to `ViewStub`s.
  - Guarded `TrafficStats` against `DeadSystemException` in `PersistentTrafficOverlay` (fixes `STREAMER-LAUNCHER-W`), fixed CC deduplication, overlay offsets, `PersistentClockOverlay` date updates, `LiveTvPlayerHudOverlay` polish, `UpdateManager` / `BugReportHelper` updates, and Control Hub SVG sizing/alignment.
  - Replaced stubbed `launcherSettings` fallback with `quickSettingsButton` / `liveTvButton` in `homeNav` / `searchNav`.
  - Wired new features into deferred page-2 catalogs and Backup & Restore.
  - Distinguished `HomeOverride` crash-disable from manual toggle off and updated to **Sentry 8.69.1** with Session Replay (`onErrorSampleRate = 1.0`, `sessionSampleRate = 0.1`).

---

## [v4.7.2] - 2026-12-16
### Added, Fixed & Enhanced (vs v4.7.1)
- **Streamer Music Video Mode & Fullscreen Playback**:
  - Added **Audio / Video** mode toggle in Streamer Music with a 2-pane Video + Lyrics layout, auto-hiding overlaid video controls (5-second inactivity timeout), highest-quality video+audio extraction with guaranteed audio track, original aspect ratio playback, and smooth track transitions.
  - Added **Fullscreen Video** playback with 5-second auto-hiding HUD, `OK` play/pause, `DPAD_LEFT`/`DPAD_RIGHT` 10-second scrubbing (tap or hold), `DPAD_UP`/`DPAD_DOWN` song info with clickable Artist navigation, automatic fallback to Audio mode on audio-only tracks (resuming fullscreen on the next video track), and screensaver suppression during active Music Video playback.
  - Fixed YouTube Music `RDAMVM` radio queue continuation, auto-populated Up Next radio for single-song search/playlist plays, added **Shuffle** SVG icons for playlists & Up Next, added **♥ Favorites** tab & playlist favorite button, replaced emoji controls with crisp SVG icons, and fixed `DPAD_UP` / focus-trap / playlist browse parsing (`VL...`, `OLAK5uy_...`, `RDCLAK5uy_...`).
  - Audited and optimized Music playback & UI: cancellable async HTTP extraction, lazy lyrics transliteration, distinct HubRow view types, non-blocking thumbnail sizing, and subtle alpha cross-fades.
- **Universal Now Playing Pill & Dismiss Control**:
  - Added a compact **`×` Stop & Dismiss** button to the Home Screen Now Playing pill to immediately stop Live TV, Streamer Music, or external/casted playback and dismiss the pill cleanly.
  - Fixed clicking the external Now Playing pill (e.g. Spotify) to launch the source app.
- **Analog Clock, Standby Wake-Up & Home Stability**:
  - Fixed the Analog Clock second hand stopping after returning from another app or standby (`onResume` + `ON_START` lifecycle), and added a **Show second hand** toggle in *Appearance*.
  - Fixed temporary D-Pad/UI freeze after waking from standby on low-RAM TVs by protecting `windowFocusWatchdogRunnable` after `ACTION_SCREEN_ON`, coalescing duplicate `SCREEN_ON`/`onResume` wallpaper resumes, and deferring non-urgent background refreshes (`reconcile`, Watch Next, discovery catalogs, cricket/Bing refresh) until D-Pad input settles.
  - Fixed persistent clock flashing and frozen D-Pad navigation (`onStop` un-hide + `ViewRootImpl` focus-desync self-heal) and Quick Settings overlay routing over Streamer Music / Controls.
- **Live TV & Memory Hardening**:
  - Preserved D-Pad focus on the next channel below when hiding a channel in Live TV, and added automatic force-refresh + replay on expired stream tokens (`HTTP 401/403`).
  - Bounded M3U/text playlist parsing (`15,000` channel cap + bounded stream reader + language string interning) to prevent `OutOfMemoryError` and GC-induced ANRs on 2 GB RAM devices.

---

## [v4.7.1] - 2026-12-15
### Added, Fixed & Enhanced (vs v4.7)
- **Architectural Analog Clock Widget**:
  - Added `ArchitecturalAnalogClockView` with minimalist geometric dial, sweeping second hand, and adaptive dark/light wallpaper contrast, plus a **Digital / Analog** clock style toggle in *Appearance* (and Backup & Restore support).
  - Enlarged clock dial (`104dp × 104dp`), thickened hands with contrast shadows, center-aligned weather beneath the clock, and kept the second hand sweeping live while previewing in Settings.
- **All Apps Overlay & Feature Tile Persistence**:
  - Fixed `AllAppsOverlay` launch delay when opening third-party apps over Live TV/active apps and fixed Streamer built-in shortcuts (`Streamer Music`, `Streamer Files`, `Streamer Controls`, `Streamer Live`) opening behind a stuck overlay.
  - Fixed custom grid order and home screen dock pins for newly toggled Streamer shortcuts not persisting across TV restarts or force stops.
- **Streamer Music Hub**:
  - Deduplicated identical `ALBUMS & SINGLES` and `NEW ALBUMS & SINGLES` home shelves.
  - Automatically start Radio after an album's last track finishes.
  - Fixed recycled shelf cards (`ShelfItemCardAdapter`, `TrackCardAdapter`, `CuratedMixCardAdapter`, `RegionalMixCardAdapter`, `MoodCardAdapter`) opening a previously opened playlist instead of the currently focused item by binding click listeners in `onBindViewHolder`.
- **Persistent Clock & Traffic Meter on Screensavers**:
  - Kept **Persistent Clock** and **Traffic Meter** visible across all screensavers (including **Aerials**, **Gallery**, **TMDB**, **Aurora**, and **Dream**).

---

## [v4.7] - 2026-12-15
### Added, Fixed & Enhanced (vs v4.6)
- **Aerials Screensaver**:
  - Added Apple TV **Aerials** screensaver (`114` clips across **Space** [default], **Cities**, **Underwater**, **Landscapes**, and **Mix**) powered by `ExoPlayer` + `OkHttpDataSource` with bundled Apple Root CAs.
  - Added `DPAD_UP` floating 5-scene picker bar while Aerials is active (`DPAD_LEFT`/`DPAD_RIGHT` to skip clips when closed or switch scenes when open), **Slow-motion aerials** (`0.75x`), `4K HEVC -> 1080p HEVC -> H.264` decoder fallback, freeze watchdog, and automatic **Aurora Flow + Clock** fallback when offline.
  - Fixed parent **Screensaver** menu summary showing `Gallery` instead of `Aerials · <scene>`, fixed **Screensaver timing** to launch Android TV's `DaydreamActivity`, and wired Aerials preferences into Backup & Restore.
- **Streamer Music Hub & Synced Lyrics**:
  - Added regionalized YT Music discovery/explore/home shelves (`BitChordYtMusicClient` / `BitChordYtMusicParser`), playlist/radio playback, persistent clock visibility in Music UI, uninterrupted playback when re-selecting the active track, and row focus restoration on playlist return.
  - Overhauled `SyncedLyricsEngine` with multi-candidate scoring, hid unsynced Plain Lyrics and unavailable sync controls, and added **"Transliteration to english (except devnagari)"** (default ON) using `dt=rm` romanization + offline fallback for non-Hindi, non-Latin scripts (Urdu, Hebrew, Punjabi, Japanese, Thai, Telugu, Persian, Chinese, etc.) while keeping Hindi (Devanagari) and English untouched.
  - Fixed Explore/Genres infinite `DPAD_DOWN` loop, DPAD-hold focus flicker, left-edge padding clipping, Radio button focus jump, and Now Playing pill focus state.
- **Live TV Multi-View, Search & Channel Management**:
  - Added **Multi-View** (`LiveTvMultiviewOverlay`), channel search (`LiveTvSearchOverlay`), channel/group hide & unhide (`LiveTvVisibilityStore`), player HUD (`LiveTvPlayerHudOverlay`), frame-rate matching (`LiveTvFrameRateController`), channel shortcuts, and automatic stream reconnect hardening.
- **All Apps Grid Shortcuts & Scrollable Folders**:
  - Added **Add to app grid** submenu under *Turn features on/off* for **Streamer Controls**, **Streamer Music**, **Streamer Files**, and **Streamer Live** with compact WebP banners (`480×270`) and square icons (`192×192`), header branding inside each feature, and direct launch without jumping through Home Page 1.
  - Made folder popups with 17+ items scroll smoothly on D-Pad focus movement in both All Apps and App Dock, added top/bottom row D-Pad wrap-around, and clipped scrolling content cleanly below the folder title header.
- **Performance, Weather & Stability**:
  - Paused `AuroraLiveView` while Streamer Settings is open and eliminated `requestLayout()` on D-Pad focus moves in `settingsRow()`, cutting measured TV frame time (`24ms → 8ms` median) and jank (`59.82% → 18.24%`).
  - Fixed Weather details condition text clipping (e.g., `Overcast`) and stale fallback numbers flashing while loading a selected city.
  - Fixed cold-boot launcher freeze / Google Home redirect and enabled Sentry **Crash & Errors** toggle by default on update.

---

## [v4.6] - 2026-12-08
### Added, Fixed & Enhanced (vs v4.5.1)

- **Live TV DRM, Background Playback & Auto-Refresh (`LiveTvDrmHelper`, `LiveTvPlaybackManager`, `LiveTvPlaybackService`, `LiveTvSourceRefreshManager`)**:
  - Added full **Widevine**, **ClearKey**, and **PlayReady** DRM playback support with DASH/HLS manifest handling, `#KODIPROP` / license URL & key parsing, custom headers, and cookie jar support.
  - Added background Live TV playback service (`LiveTvPlaybackService`) with Home Screen Live TV playback pill integration and automatic background source/EPG refresh (`LiveTvSourceRefreshManager`).
- **Native System Alert Popups (`SystemAlertOverlayManager`)**:
  - Added floating top-right system alert pills (USB, Bluetooth, Wi-Fi/connectivity, notifications) across all screens when stock TV launcher system popups are unavailable, plus **Native system popups** settings and **Send test popup**.
- **SIMKL Sync Coordinator & Watched Tracking (`SimklSyncCoordinator`)**:
  - Added two-phase `/sync/activities` + `?date_from=` delta sync storing a unified library snapshot and projecting consistent watched, rating, calendar, and watchlist views across the launcher.
  - Persisted coordinator-projected watched cache (`simkl_watched_cache`) with cold-boot snapshot fallback so **For You**, **Watched: Shown/Hidden** filtering, watched badges across MDBList/Genres/Decades/Search, and TMDB wallpapers stay accurate across restarts.
  - Guarded SIMKL auth dialog dismissal and settings refresh when overlay is closed or dreaming (`STREAMER-LAUNCHER-2`), and staggered post-auth sync.
- **Discover Catalogs Performance & Collapsible Rail Sections**:
  - Added collapsible left-rail sections (`MY CATALOGS`, `GENRES`, `DECADES`) with non-clipped header focus and sequential DPAD navigation across headers and items.
  - Eliminated multi-second `My Catalogs` scrolling freezes by skipping main-thread `DiffUtil` on category switches/large lists, caching IST date formatting, offloading `SIMKL_WATCHLIST` + release filtering to background threads, guarding redundant `setExploreStage()` layout/animation passes, and debouncing category selection.
  - Guarded null RecyclerViews (`STREAMER-LAUNCHER-3`) and improved Page 2 home return cross-fade.
- **Mobile LAN Remote Portal & Phone QR Setup**:
  - Upgraded the LAN Remote web portal (`assets/remote/index.html`, `LanRemoteServer`) with iOS-glass navigation, mirrored **Streamer Settings** with silent live apply and wallpaper upload, phone-native **SIMKL** login, **Cricket**, **MDBList**, and **IPTV** forms, launcher icon/manifest serving, Power Menu toggle, and Keyboard button beside D-pad above Home.
  - Fixed backspace in inputs, TV dialog keyboard input (`openSheet`), button widths, wallpaper upload tokens, and cricket key validation.
- **Home Screen, Quick Settings, Sentry & Device Hardening**:
  - Added zero-overhead **Focused App Preview** above Continue Watching / Dock (`AppThumbnailCache`), **RAM cleanup** Quick Settings tile/shortcut, and **Live TV** in Activity Explorer.
  - Integrated **Sentry** crash reporting (`CrashReportingManager`) and Quick Settings **Bug Report** helper (`BugReportHelper`).
  - Added `DreamStateTracker` standby/screensaver awareness, **File Manager** image slideshow support, `MusicPlaybackManager` audio-focus & standby fixes, `BluetoothDeviceManager` / `BluetoothOverlay` hardening, `WallpaperFolderHelper` cycling improvements, and `HdmiInputsOverlay` updates.
  - Updated Quick Settings Power focus on Up/Down, Power Menu header polish, 2/3-column Edit Mode toggle, and `DPAD_RIGHT` wrap from Quick Settings to top-left widgets; hid **Persistent Clock** on Page 1 when the Page 1 Clock (`clock_enabled`) is On.
  - Restructured Settings side panel into 4 sections with subheaders, solid divider lines, and non-overlapping Clock/Traffic corner position selection; fixed Back navigation in Streamer Controls and Screen Off / LocalSend wake optimizations.

---

## [v4.5.1] - 2026-12-03
### Added, Fixed & Enhanced (vs v4.5)

- **Live TV Custom Sources (`LiveTvSourceStore` / `LiveTvSourceParsers` / `LiveTvSettingsDrawer`)**:
  - Added **Manage Live TV Sources** supporting custom **M3U / M3U8**, **Xtream Codes**, **Stremio JSON**, and **JSON Playlist** feeds via URL entry, TV local file picker, or **Phone QR Setup** (`RemoteSetupServer`), plus full backup & restore integration (`BackupRestoreManager`).
  - Added an interactive in-guide **Live TV Sources** sidebar directly over `GuideActivity` (accessible from the source chip dropdown or Menu overlay) to toggle Live TV, add/switch/reset sources, and reload channels live without leaving playback, closing `GuideActivity` immediately when toggled Off.
  - Suppressed `PersistentClockOverlay` while Live TV is open without disrupting Page 1 visibility state, and standardized Live TV timestamps to 12-hour `h:mm a` format.
- **Live TV Memory & Cleanup Optimizations**:
  - Added streaming HTTP/local download & gzip decompression, line-by-line M3U parsing, `StreamingJsonReader` Xtream parsing, windowed streaming XMLTV EPG parsing, and streaming disk cache writes to avoid multi-MB heap spikes.
  - Tightened `GuideImg.mem` (4–12 MB cap with `trimMemory` & in-flight request deduplication), capped `ExoPlayer` resolution (`720p` ultra-low / `1080p` low-end via `DeviceUtils`) and buffer limits (`DefaultLoadControl`), and cleared `GuideImg.mem`, `exoPlayer`, handlers, QR/drawer resources, and guide collections in `GuideActivity.onDestroy()`.
- **Customizable Quick Settings Editor & 29 Built-in Tiles**:
  - Added a dual-pane **Quick Settings Editor** (`QuickSettingsPanelController`, `QuickSettingsCatalog`, `QuickSettingsStore`) to add, remove, reorder, and reset active Quick Settings tiles across **Streamer Features**, **System & Toggles**, and dynamic **My Shortcuts** tiles (saved in Backup & Restore).
  - Added built-in tiles for **Live TV**, **Controls**, **App Dock**, **All Apps**, **Music**, **Cricket**, **Search**, **Calendar**, **Wallpaper**, **Mute Audio**, **Screenshot**, **Power Menu**, **Sleep Timer**, **Audio Out**, **VPN** (Option A picker + quick toggle), **Traffic Meter**, **Anim Scale** (persisted & restored across reboots / late OEM resets), and **LADB Mode**, alongside overflow scrollbars, inline pickers, and Audio Out routing fixes.
- **On-Demand Gallery Paintings & 22.1% Smaller APK (`2.88 MiB` → `2.24 MiB` vs v4.5)**:
  - Removed bundled `assets/paintings/*.webp` (~746.8 KB) from the APK and added on-demand download & caching into `filesDir/paintings` from `Streamer-launcher-release` (`Gallery`), with automatic **Aurora Flow** fallback when offline or unavailable.
- **Navigation, Overlays & Focus Fixes**:
  - Fixed App Grid (`allApps`) focus stealing when navigating `Quick Settings → Streamer Settings → Appearance` over the App Grid by blocking `allApps` descendants under covering overlays, moving Settings DPAD trapping ahead of App Grid key handling, gating `internalDispatchKeyEvent` and `renderAllApps` on top-most overlays (`DockAndMenuHelper`), and restoring exact App Grid card focus on dismissal.
  - Fixed the home top-bar right icon row (`rightContainer` / `topBarIcons`) remaining `INVISIBLE` after dismissing Settings over the App Grid and returning Home (`restoreTopBarVisibilityAndFocusability()`).
  - Kept Home key filtering active inside System Settings (`HomeOverride`), expanded Search input focus polish, and refined Cricket tile state.

---

## [v4.5] - 2026-12-02
### Added, Fixed & Enhanced (vs v4.4.1)

- **Standalone Fire TV / Fire OS Setup & Cold-Boot Auto-Launch**:
  - Removed dependency on **Launcher Manager** and **Accessibility Manager** on Fire TV / Firestick: install `Streamer Launcher`, run the single copy-paste ADB command (`pm grant WRITE_SECURE_SETTINGS`, `set-home-activity 2>/dev/null`, `appops`, and `--ez setup_enable_home true`), and Home Override activates automatically without disabling `com.amazon.tv.launcher` (keeping Fire TV System Settings intact).
  - Updated `BOOT_COMPLETED` handling (`Updated` & `HomeServiceHelper`) so cold reboots land directly on Streamer Launcher whenever Home Override is enabled; updated `LocalAdbManager`, `RemoteSetupServer`, and on-device ADB setup modals.
- **Built-in Live TV Guide (`GuideActivity`)**:
  - Added TiviMate-style EPG grid with live preview, full-screen playback, channel zapping, transparent guide overlay, favorites, full per-channel schedules, and automatic country initialization from saved Weather location (`LiveTvCountryResolver`).
  - Added a Live TV master switch under **Turn features on/off**.
- **LAN Remote Control Portal (`LanRemote`)**:
  - Added a local smartphone web remote (`assets/remote/index.html`, `LanRemoteServer`, `LanRemoteControlDispatcher`) paired via QR code, featuring D-pad navigation, media/volume controls, keyboard text entry, quick app launching, persistent 256-bit session tokens, and DNS-rebinding guards.
- **Minimalist Wallpapers, Dark Placeholder & Screen-Off Overlay**:
  - Added auto-rotating on-demand **Minimalist** wallpaper engine (`MinimalistWallpaperEngine`) with `On home visit` / timed rotation and atomic staging persistence.
  - Added `#000000` + SL TV vector loading/fallback placeholder (`WallpaperPlaceholderPolicy`, `ic_wallpaper_placeholder`) without overwriting saved wallpaper settings.
  - Added floating **Screen Off** display-sleep overlay (`ScreenOffController`, `ScreenOffOverlay`) with media/volume passthrough.
- **UI, Navigation & Crash Fixes**:
  - Added custom **Icon Shapes** (`IconShapeHelper`), continuous **Lock & Move** `DPAD Up/Down` reordering across App Dock / Configure Catalogs / Page 3 `MY CATALOGS`, custom MDBList removal, hardware voice-recognition capability checks, and USB/zip `FileOperationManager` improvements.
  - Fixed a detached-view `SmoothTvScrollView` `IllegalArgumentException` race triggered when selecting Minimalist wallpaper while background image downloads refreshed the settings list.
- **43.4% Smaller APK (`5.08 MiB` → `2.88 MiB` vs v4.4.1) & Code Optimizations**:
  - Replaced `media3-ui` `PlayerView` (and transitive `androidx.media`) in trailer playback with an aspect-fitted `SurfaceView`, replaced `zxing` with built-in pure-Kotlin `Qr`, excluded `okhttp3` `publicsuffixes.gz`, tightened ProGuard rules (`dadb`, `media3-hls`, release `Log.i` stripping), removed 14 unreferenced drawables/layouts, converted branding PNGs/mipmaps/wallpapers to WebP, and optimized bundled screensaver paintings to `720p` WebP.
  - Consolidated HTTP requests, worker pools, local HTTP socket servers (`LanSocketHttp`), sampled wallpaper decoding (`WallpaperHelper.decodeSampled`), and LocalSend modal setup (`LocalSendModal`).

---

## [v4.4.1] - 2026-11-28
### Added, Fixed & Enhanced (vs v4.4)
- **Home Button Intercept & D-Pad Navigation Reliability**:
  - Eliminated launcher blinks and stalls when pressing Home on non-default TV setups by pre-intercepting `KEYCODE_HOME` with cached default-Home awareness (`isStreamerDefaultHome()`) across `MainActivity` and external apps while keeping System Settings and Google TV system screens native.
  - Added `120` ms Home redirect deduplication (`shouldSkipGoHomeCooldown`) and a `160`–`240` ms post-redirect verification pass (`verifyTvHomeRedirectRunnable`) for reliable return to Streamer Launcher.
  - Added `130` ms sustained D-pad repeat throttling (`shouldThrottleDpadRepeat`) across the launcher and Streamer Controls dialogs, and fixed Quick Settings hold/click races (`650` ms hold threshold).
- **TMDB Wallpaper "On Home Visit" Fix**:
  - Fixed TMDB **"On home visit"** backdrop rotation not firing on Home button presses or external-app returns by triggering advancement from in-process Home handling, `dispatchKeyEvent(KEYCODE_HOME)`, and `onResume` with a `500` ms deduplication window.
  - Stopped periodic background `wallpaperTick` scheduling when rotation interval is set to **On home visit** (`0`) to prevent unwanted timed rotations.
- **Button Remapper & Floating Overlays**:
  - Added **All Apps** (`AllAppsOverlay`) and **Streamer Controls** (`StreamerControlsOverlay`) universal floating overlays (`Works anywhere`), plus **My Shortcuts** integration directly inside the Button Remapper.
  - Switched accessibility key filtering to fail open dynamically without static manifest key-event filtering flags, added post-update accessibility rebind waits (`450` ms), and synchronized Screensaver overlay key handling.
  - Hardened `VideoWallpaper` playback recovery, extended USB/folder wallpaper scanning (`WallpaperFolderHelper`), fixed Row 5 label spacing in All Apps, and respected Home override opt-out in `HomeServiceHelper`.
- **LocalSend v2 Dual-Stack Server & Discovery**:
  - Added dual HTTP/HTTPS server support, improved Ethernet/multicast peer discovery, and MediaStore fallback for incoming transfers.
- **Lightened SL on Obsidian Visual Identity**:
  - Updated app icon, Android TV banner, Streamer Controls header/tile, Custom Shortcuts icon sync, and repository branding assets to the **Lightened SL on Obsidian** design.

---

## [v4.4] - 2026-11-27
### Added, Fixed & Enhanced (vs v4.3)
- **Fire TV / Fire OS Support & Alexa Play Overlay**:
  - **Fire OS Compatibility**: Added Fire TV / Firestick platform detection (`DeviceUtils.isFireOs`) across launcher home overrides, Unknown Sources app install routing (`UpdateManager`), Fire TV system presets, and Fire TV screensaver syncing/interception (`ScreensaverOverlay`).
  - **Alexa / Fire TV Play Card Overlay**: Added floating **Play** media card overlay (`FireTvOverlayHelper`, `HomeOverride`) on Fire TV details screens with D-pad navigation, direct playback launch, and scroll hide/restore while keeping Button Mapper clear of Fire TV UIs.
  - **1-Scan LAN QR ADB Setup**: Added single-command QR web setup (`RemoteSetupServer`) for **atvTools** and Wireless ADB across both Fire OS and Android TV (`adbPopup`).
- **Android TV Assistant Play Overlay & Details Fix**:
  - **Stock Android TV Assistant Play Button**: Added floating **Play [app icon]** pill overlay on stock Android TV `EntityDetailsActivity` (`com.google.android.tvlauncher`), anchored cleanly beside Watchlist with proportional spacing at 720p/1080p, `DPAD_RIGHT` focus transfer, click-to-play launch, and scroll hide/restoreâ€”without affecting Alexa/Fire TV or Google TV (`launcherx`).
  - **No Unintended Home Redirect on Voice Results**: Prevented `EntityDetailsActivity` and Android TV sub-screens from redirecting back to Streamer Launcher during Google Assistant movie/show queries.
- **Traffic Meter, Shortcuts & Folders**:
  - **Live Network Traffic Meter**: Added optional floating corner **Traffic Meter** overlay (`PersistentTrafficOverlay`) showing live upload/download speeds and `"No internet"` status across Home and apps, with Appearance toggle and backup support.
  - **Custom Shortcuts in Folders**: Fixed custom shortcuts (`shortcut:<id>`) remaining duplicated at the root of both the **App Dock** and **All Apps** grid when added to folders; added folder creation action for shortcuts, fixed folder-menu `Add to dock` / `Remove from row` and `Hidden apps` resolution for shortcuts, and added shortcut support inside `AppDockOverlay` folders.
- **Home Navigation, Appearance & Synopsis Controls**:
  - **Navigation & UI Polish**: Removed unwanted `DPAD_HOME` -> All Apps trigger on homescreen, hardened Page 1 focus restoration and top-bar `DPAD_DOWN` fallback, refined multi-button popup wrapping, fixed Back button layout, wallpaper reload detection, Still Glass return plate, `Discover catalogs` toggle label, Clock/All-Apps spacing, and settings scroll clipping.
  - **TMDB Synopsis Font Size & Modal Sizing**: Added `Synopsis font size` (`Normal` / `Bigger`, `1.3x` at 3 lines) for TMDB wallpapers (`SofadropEngine` / `WallpaperRenderer`), while restoring original compact synopsis sizes on Discover Page 3 (`11.5sp`), Catalog Explorer (`10.5sp`), and Cinematic Details (`12.5sp`).

---

## [v4.3] - 2026-11-26
### Added, Fixed & Enhanced (vs v4.2.4)
- **Streamer Controls Redesign & Live Telemetry**:
  - **Redesigned Workspace**: Renamed *Control Center* to **Streamer Controls** with cleaner header spacing, live **Privilege Level / Enable LADB** badge, compact sidebar navigation (*Control Hub*, *Running Tasks*, *Screen Time & Data*, *Quick Presets*, *Activity Explorer*, *My Shortcuts*, *App Compiler*), and bottom RAM card.
  - **Live Control Hub Monitoring**: Added automatic **3-second auto-refresh**, live RX network delta, true live speed burst testing, concise DNS/interface labels, accurate Bluetooth codec labels (removed invalid LDAC claims for soundbars), fixed Clean Cache button state, and true `totalPSS` memory reporting in **Running Tasks**.
  - **LADB Setup Loop Fix**: Eliminated the infinite *"Allow USB debugging"* prompt loop during wireless LADB pairing.
  - **D-Pad Rail Focus & Cleanup**: Locked sidebar rail focus traversal cleanly, fixed bidirectional double-hopping and **App Compiler** focus routing, and detached inactive views on dismissal to free RAM immediately.
- **Screen Time Analytics & Couch Curfew Parental Controls**:
  - **Screen Time & Data (`Hub`, `Table`, `Trends`)**: Added full usage analytics across `7d`, `30d`, and `366d` history backed by real foreground usage events, app launch tracking, and flicker-free in-place cell diffing.
  - **Couch Curfew & Kids Mode**: Added daily app time limits, bedtime schedules, Lock/Block controls, 4-state Kids/LADB indicators (`KIDS MODE ON` header chip + sidebar status dot), and centered Curfew dialogs.
  - **Zero-Usage Visibility & Accurate History**: Fixed midnight boundary merges for `366d` history and kept blocked/`0m` curfew apps visible and editable in the Table view.
  - **One PIN Unlock per Session**: Entering your Kids Mode PIN once inside **Streamer Controls** unlocks all menus, presets, explorer tools, shortcuts, and LADB disable until you close Streamer Controlsâ€”hiding sidebar `ðŸ”’` badges for the active session and re-locking automatically on exit (external pinned shortcut launches still prompt for a PIN).
- **Home Navigation, Overlays & Quick Settings Fixes**:
  - **3-Page Navigation & Fluid Transitions**: Added smooth transitions across **Page 1 (Dock)** â†’ **Page 2 (All Apps)** â†’ **Page 3 (Discover Catalogs)**, `DPAD_HOME`, **Streamer Controls**, and **Streamer Settings**, while removing accidental `Home` / `Up` triggers to All Apps and duplicate task leaks.
  - **Fixed HDMI Inputs Auto-Selecting Over Apps**: Fixed the issue where pressing OK on **Inputs** inside the **Quick Settings** overlay over a third-party app immediately triggered **HDMI 1** on release instead of waiting for user selection.
  - **Fixed Hidden Continue Watching Reappearing Before Screensaver**: Resolved an intermittent bug where turned-off Continue Watching cards popped up 30â€“59 seconds before Ambient Mode started; Watch Next refreshes now defer while dimmed and respect disabled states.
  - **Bluetooth & Focus Polish**: Added automatic `BLUETOOTH_CONNECT` permission requests and flicker-free in-place updates in **Bluetooth Accessories**, plus reliable focus restoration after settings, external apps, and Page 2 screensavers while keeping Gemini/Assistant triggers intact.
- **Discovery, Wallpapers, Dock & Media**:
  - **Director | Cast & Filmography Modal**: Added a **Director | Cast** section on movie/show detail views with synchronized D-pad focus and a filmography popup.
  - **TMDB "On Home Visit" Rotation**: Added an **On home visit** rotation option so movie/TV backdrops refresh when returning to the Home screen.
  - **Dock, Pickers & Media Fixes**: Optimized **Dock Glass** rendering with zero-allocation drawing and background bitmap prep, fixed focused dock label alignment and folder navigation, virtualized **Icon Pack Picker** scrolling, preserved folders/custom shortcuts during dock pruning, made synced lyrics cancellation targeted, moved watch-history logging off the UI thread, fixed **SIMKL** disconnect crashes, and improved **MDBList** personal list ordering/cleanup.
- **Phone QR Setup, Backup v4, File Manager & LocalSend**:
  - **QR Smartphone Setup**: Added phone web setup via QR code for **Cricket**, **MDBList**, and public catalogs (including direct QR scan actions in API Key and Add MDBList screens).
  - **Backup & Restore v4**: Expanded backup coverage to all current launcher settings, fixed HDMI port restore crashes, preserved custom folders/shortcuts, persisted restore confirmation toasts across restarts, and hardened archive filename safety.
  - **File Manager & LocalSend Reliability**: Added diff-based updates, async icons, and streaming exFAT USB file writes in **Streamer Files**; resolved a thread-pool deadlock, async teardown, and transfer buffer bounds in **LocalSend**.
- **Performance, Memory & Platform Hardening**:
  - **Aurora Live Wallpaper & Smooth Frame Pacing (94% â†’ 10% Jank)**: Rebuilt Aurora rendering with pre-baked GPU textures, `33ms` frame pacing, low-RAM device caps, and off-screen pausingâ€”reducing measured TV Home screen jank from **94.42% to 10.32%** (median frame time **38ms â†’ 7ms**).
  - **Lower RAM & Render Overhead**: Eliminated unfocused FBO shadow layers, skipped heavy Explorer APK asset scans, lazy-loaded app drawables, deferred Page 2 inflation, downscaled static wallpapers to `720p` (`RGB_565`), expanded idle cache trimming, hardened Android 14+ broadcasts/permissions, and expanded automated unit tests.

---

## [v4.2.4] - 2026-11-22
### Added, Fixed & Enhanced (vs v4.2.3)
- **Home Navigation & Focus Polish**:
  - **Page 1 Home Button Toggle**: Pressing the remote Home button while on Page 1 now directly opens the All Apps grid. Pressing Home from within the All Apps grid smoothly returns to Page 1 and restores focus to the exact previously focused tile (e.g. active dock app).
  - **Double-Back Screensaver Shortcut**: Double pressing the remote Back button on Page 1 reliably launches the screensaver directly from the input dispatch layer without interference from Page 2 discovery or modern Android TV back-key drops.
  - **Top Row Icon Label Wiggle Fix**: Synchronized text measurement and layout positioning in `showTopBarLabel`, completely eliminating visual text jitter/wiggle when navigating across top-bar status icons (`All Apps`, `Music`, `Bluetooth`, `Quick Settings`).
  - **All Apps Grid 2D Navigation**: Fixed all-apps grid navigation freeze where the container ScrollView was intercepting focus, restoring smooth 2D D-pad grid movement and focus rescue.
- **Screensaver & TMDB Wallpaper Enhancements**:
  - **TMDB Wallpapers Screensaver Option**: Added TMDB wallpapers (`sofadrop`) as a native screensaver choice. Uses the user's saved TMDB custom source list if TMDB wallpaper is set on the homescreen, or automatically falls back to `TMDB:Trending` and caches artwork without user intervention.
  - **Screensaver Bottom Shadow Removal**: When TMDB wallpapers appear as a screensaver, the lower dark gradient shadow is dynamically removed for a clean, full-screen cinematic presentation, while preserving the shadow on the homescreen for dock legibility.
  - **Screensaver Overlay Over Running Apps**: When the Screensaver tile is selected from the Quick Settings overlay over external video playback (e.g., YouTube), the screensaver renders floating on top without pausing or interrupting video audio/playback in the background. Added input grace period to prevent selection keys from instantly dismissing it.
  - **Ambient Mode Wake-up Hardening**: Resolved screen freeze on "Next Wallpaper" and bottom dock disappearing after waking from idle/ambient mode following a cold TV reboot.
- **Button Mapper & Floating Overlays**:
  - **Dedicated Remote Button Collision Fix**: Fixed button identification for dedicated streaming remote keys (YouTube / Button 3, Netflix / Button 4) by prioritizing non-zero KeyCodes over ScanCodes and swallowing key events during detection so Google TV OS doesn't launch default apps.
  - **Black AMOLED Theme for External App Dock**: When the App Dock overlay is summoned over external apps via Button Mapper, it dynamically applies a solid Black AMOLED theme (`#000000`, 1dp border, dark tile backdrops) without altering the user's chosen homescreen dock theme.
- **Shortcuts & Activities Enhancements**:
  - **Package & Activity Explorer Back-Press Fix**: Pressing Back from a tested ("Run") activity now only closes that tested activity screen and returns directly to the exact activity position inside Explorer, preventing the entire window from closing.
  - **Batch Compiler Timeout Protection**: Extended package dex2oat compilation timeout from 1 minute to 10 minutes, allowing large apps (e.g. CloudStream) to compile successfully without prematurely aborting the batch optimization.
- **Weather Aesthetics**:
  - **Silver-White Weather Night Icons**: Added high-contrast aesthetic night icons for clear, partly cloudy, rain, and thunderstorm weather conditions using Open-Meteo `is_day` detection.

---

## [v4.2.3] - 2026-11-21
### Added, Fixed & Enhanced (vs v4.2.2)
- **Quick Settings Zen Mode Tile**:
  - **Clutter-Free Homescreen**: Added a dedicated "Zen mode" tile on Row 6 (left of Ambient Screensaver) to instantly strip homescreen distractions down to a pure, minimal wallpaper and dock view.
  - **One-Click Multi-Component Toggle**: Clicking Zen mode disables Continue Watching, the entire Page 2 catalogs, Streamer Music, and Shortcuts & Activities in a single action while cleanly saving prior user preferences.
  - **Automatic State Restoration**: Clicking again instantly restores all 4 components back to their exact previous on/off settings.
  - **Active Accent & Labeling**: Highlights in `#C084FC` violet/purple border and glow with dynamic `"Active"` / `"Off"` subtitle labels and custom meditating Zen iconography (`ic_zen.xml`).
  - **Bi-directional Settings Sync**: Manually re-enabling any of the 4 features via *Streamer settings -> Turn features on/off* automatically synchronizes Zen mode back to `Off`.
- **Streamer Settings Overlay Dismiss & Focus Trapping**:
  - **Clean Home Dismissal**: Pressing the remote Home button while Streamer settings is open now cleanly dismisses the settings overlay and returns focus directly to the homescreen dock, fixing an issue where settings stayed open while focus slipped underneath.
  - **Unconditional Scrim Teardown**: Hardened `closeLauncherSettings()` to dismiss overlays and tear down `settingsScrim` unconditionally, preventing stale overlay states across activity transitions and paused intent dispatches.
  - **DPAD Vertical Focus Trapping**: DPAD DOWN and UP navigation strictly confines focus within the Streamer Settings card, preventing focus traversal from accidentally jumping out to the app dock.
- **Continue Watching 5th Card Blink Elimination**:
  - Resolved the spatial focus jump glitch where the partially visible 5th Continue Watching card briefly blinked or highlighted when dismissing Quick Settings on the homescreen via DPAD Home.
  - Suppresses Continue Watching descendant focusability during Quick Settings dismissal until focus has safely settled on the active dock app.
- **Appearance & Wallpaper Enhancements**:
  - **Dim Homescreen Components Default**: When *Appearance -> Dim homescreen components* is ON, Continue Watching cards (both classic and minimalist layouts) are now hidden by default for maximum wallpaper visibility.
  - **Persistent Clock Page 1 Suppression**: Added a dedicated sub-toggle for *"Hide on homescreen page 1"* under *Appearance -> Persistent clock* (visible only when Persistent Clock is ON), allowing the persistent clock to stay hidden on page 1 while showing on subsequent pages and scrolling.
  - **Recursive Wallpaper Folder Scanning**: The wallpaper directory picker now scans subfolders recursively (e.g. categorized directories like Abstract, Animals, Anime, Cars), automatically cycling through all nested wallpapers without requiring manual flattening into a single root folder.
  - **Button Mapper "Change Wallpaper" Action**: Added *"Change wallpaper"* under *Button mapper -> Streamer features -> Works anywhere* (sorted alphabetically), enabling one-click manual wallpaper cycling for both local custom folders and TMDB backdrops from anywhere.

---

## [v4.2.2] - 2026-11-21
### Added, Fixed & Enhanced (vs v4.2.1)
- **Universal Floating Overlays Over Running Apps**:
  - **Overlay Architecture**: Remapped remote buttons now launch floating overlays directly over any foreground application or active video playback (e.g., YouTube, Netflix, Prime Video) without switching tasks or displaying the home screen.
  - **Quick Settings Overlay**: Slide-in floating panel for Wi-Fi management, audio output switching, ambient settings, sleep timers, and media controls over any active app.
  - **Bluetooth Accessories Overlay**: Remote Button Mapper action and Quick Settings tile now launch `BluetoothOverlay` directly over running apps without opening launcher, preserving exact homescreen modal placement. Includes smooth transition into "Pair new device" scanning view and clean dismissal when opening Bluetooth system settings.
  - **HDMI Inputs Overlay**: Remote Button Mapper action and Quick Settings tile launch `HdmiInputsOverlay` directly over running apps at the exact same position as homescreen without disturbing background playback.
  - **Cricket Scores Overlay**: Floating top-right live match score card with marquee scrolling, full over/wicket details, and auto-dismissal.
  - **LocalSend Overlay**: Complete dual-tab LocalSend transfer interface floating over apps with full file-picker and app-sharing support. Fixed an issue where picking files or pressing Back in file manager closed background apps by isolating task affinities.
  - **Music HUD Overlay**: Floating bottom playback bar with synchronized lyrics and media transport controls.
  - **Streamer Settings Overlay**: Side panel launcher settings overlay floating directly over foreground apps with dark scrim, smooth back navigation, and **continuous infinite DPAD hold scrolling** (300ms initial threshold, 75ms repeat cadence, seamless wrapping between top and bottom).
  - **App Dock Overlay**: Floating quick dock with smooth exit animations and clean D-pad traversal.
  - **Background Catalog & Score Refresh**: Asynchronous catalog and live score refresh triggered via remote buttons with toast feedback, without leaving the active app.
- **Button Mapper Feature Organization & Outside Homescreen Actions**:
  - Streamer features in Button Mapper are organized into two distinct, intuitive sections in alphabetical order:
    - **Works anywhere**: *App dock, Bluetooth accessories, Cricket scores, LocalSend, Quick settings, Refresh catalogs, Streamer Files, Streamer settings, Switch HDMI input*
    - **Works from homescreen**: *Calendar, Streamer Music, Streamer search*
  - **Streamer Files**: Moved to *Works anywhere* in alphabetical order; remapped buttons launch `FileManagerActivity` directly with `FLAG_ACTIVITY_NEW_TASK` from any app outside homescreen.
- **Button Mapper Performance & Architectural Optimizations**:
  - **$O(1)$ Primitive Key Lookup**: Replaced linear key scans with primitive-indexed `SparseArray` lookups (`keyCodeMap` and `scanCodeMap`), achieving zero-allocation, sub-microsecond key dispatch on TV remotes.
  - **Dynamic Accessibility Key Filtering Bypass**: Strips `FLAG_REQUEST_FILTER_KEY_EVENTS` when idle (no buttons mapped, no overlays visible), eliminating accessibility IPC input latency across the entire Android TV OS.
  - **Asynchronous Disk & Graphic Execution**: Moved hardware buffer bitmap wrapping and screenshot disk writing off the main UI thread into dedicated `AppExecutors.diskIo` thread pools.
  - **Blink-Free Compositor Transitions**: Fixed hardware layer flickering over playing video by animating inner card containers directly and consuming `ACTION_DOWN` of Back/Escape while strictly dismissing on `ACTION_UP`.

---

## [v4.2.1] - 2026-11-20
### Added, Fixed & Enhanced (vs v4.2)
- **Shortcuts & Activities & Activity Explorer Polish**:
  - **Quick Presets Focus Retention**: Fixed DPAD UP navigation from preset cards in "System & Dev" and "Files & Hardware" categories resetting to "All Presets". Focus now accurately returns to the active category filter pill.
  - **Zero-Flicker Tab Navigation**: Removed 150ms artificial delay and implemented view retention across Activity Manager tabs, eliminating jitter, re-inflation lag, and focus-stomping.
  - **Quick Presets IPC Caching**: Caches resolved system settings intents to eliminate 12 synchronous `PackageManager` IPC calls on every render and category switch.
  - **Declared Activities LRU Cache**: Implemented a 32-entry LRU cache for package activities in Activity Explorer, making app-switching instantaneous with zero Binder overhead.
  - **Activity Launcher Drawer Tile Decode Caching**: Tile bitmap decode is now cached in `iconCache`, eliminating repeated flash storage reads on All-Apps drawer redraws.
  - **Activity Explorer DPAD Traversal Optimization**: Removed redundant recursive `findViewById` loop that ran across all activity cards on every single package DPAD step.
  - **Thread-Safe Dexopt Compilation**: Migrated compiler cache to `ConcurrentHashMap<String, String>` and eliminated intermediate collection allocations during installed apps resolution.
- **System-Wide Memory & Performance Engineering**:
  - **Installed Apps $O(1)$ Leanback Resolution**: Replaced linear list scanning (`leanbackActivities.any { ... }`) with $O(1)$ set lookup (`a.packageName in leanbackPkgSet`), speeding up app discovery on boot and resume.
  - **App Folder Caching & Collage Icon LRU**: Added in-memory folder state caching (`cachedFolders`) and 32-entry LRU cache for 2x2 folder collage drawables (`collageCache`), eliminating continuous JSON parsing and bitmap/canvas allocations during home dock navigation.
  - **Recommendation Scoring Regex & Genre Parsing Optimization**: Promoted IMDb ID pattern matching to static compiled regex (`IMDB_ID_REGEX`), extracted static unscripted genre keys, and eliminated duplicate string splitting across candidate scoring passes.
  - **Zero-Allocation Clock Overlay Formatting**: Replaced per-minute `SimpleDateFormat` allocations with thread-safe reusable date formatters.
  - **Buffered Backup & Restore Extraction**: Accelerated wallpaper and custom icon archive restoration by wrapping output streams with `BufferedOutputStream`.
  - **Local ADB RSA Keypair Caching**: In-memory caching for ADB keypairs eliminates redundant disk reads and cryptographic key rebuilding across shell operations.
- **Atomic File Persistence Durability & Recovery Hardening (`SafeFilePersistence`)**:
  - **Strict File-Sync Failure Handling**: Enforced strict `fos.fd.sync()` checks during persistence operations; aborts replacement, safely cleans up incomplete temporary files, and leaves original valid targets completely intact if sync fails.
  - **Deterministic Backup & Recovery Paths**: Added comprehensive testing and validation covering replacement failures after backup creation, crash recovery during interruptions, and stale backup protection.
- **Resource Footprint Reductions**:
  - **Idle / Cold Start Total PSS**: Reduced from ~48 MB to **~40 MB** (16.7% reduction).
  - **Peak Workload Total PSS**: Reduced from ~108 MB to **~83 MB** (23.1% reduction).

---

## [v4.2] - 2026-11-19
### Added, Fixed & Enhanced (vs v4.1.2)
- **Page 2 Snake Navigation**:
  - **Seamless Continuous Grid Navigation**: Pressing `DPAD RIGHT` from the final poster of any catalog row now wraps seamlessly to the first poster of the next row below, enabling natural continuous browsing without backtracking.
  - **Fluid Sidebar Escape**: Pressing `DPAD LEFT` from the first poster of any row returns focus directly to the genre sidebar navigation rail without trap or jarring focus skips.
- **Invisible Dock Theme & Custom Tile Borders**:
  - **Invisible Dock Preset**: Added `Invisible` preset to Dock & Icon Theme settings, completely hiding the dock pill background while maintaining app icon alignment and crisp visibility over wallpapers.
  - **Configurable Tile Borders**: Introduced dedicated border styling (App colour, Glass outline, Off) and custom border opacity sliders specifically tuned for the Invisible dock.
  - **Context-Aware Settings Safeguards**: Focus Effect menu is intelligently disabled and dimmed when the Invisible preset is active to avoid visual conflicts with borderless icons.
- **Aurora Flow Live Wallpaper & Ambient Screensaver**:
  - **Native OpenGL ES Shader Engine**: Integrated `AuroraLiveView` utilizing an optimized GLSL fragment shader simulating natural multi-layered aurora borealis wave physics and color shifting.
  - **Wallpaper & Screensaver Dual Mode**: Selectable directly as a live home screen wallpaper or as an ambient screensaver with zero stutter and low thermal overhead.
- **Animated Icon Idle Optimization**:
  - **Low-Power Idle Freeze**: Animated dock icons now cleanly render their static baseline frame (`Frame 0`) when idle and only engage dynamic frame-by-frame animation upon receiving DPAD focus.
  - **Reduced GPU/CPU Footprint**: Eliminates continuous background surface redraws on Android TV devices, keeping system temps low and preserving memory bandwidth for video playback.
- **Persistent Clock OLED Burn-In Shifting & Large Sizes**:
  - **8-Point Micro-Orbital Burn-in Protection**: Implemented an automated 8-point pixel-shifting cycle every 2 minutes for the persistent clock overlay to prevent OLED burn-in during long home screen sessions.
  - **Large Font Scaling & Offset Adjustments**: Added support for 60f and 72f clock font sizes with proportional vertical margin compensations for optimal readability on 65"+ TV panels.
- **Video Wallpaper Sleep & Standby Lifecycle Fix**:
  - **Zero Standby Freeze**: Fixed an issue where video wallpapers could freeze or display black frames after waking from TV deep sleep standby or after returning from external streaming apps by stabilizing the ExoPlayer surface rebind lifecycle.

---

## [v4.1.2] - 2026-11-18
### Added, Fixed & Enhanced (vs v4.1.1)
- **Bluetooth Connected Devices & Pairing System**:
  - **In-Place Pairing & Dynamic List Sync**: Resolved issue where newly paired Bluetooth devices remained stuck at "Pairing" or failed to appear in "Connected Accessories" without closing and reopening the modal. Decoupled radio discovery cancellation from listener cleanup, keeping bond listeners active throughout pairing.
  - **Dual-Trigger Event Routing**: Both `BOND_BONDED` and `ACTION_ACL_CONNECTED` automatically transition the UI from scan view to normal view, immediately displaying the newly paired device under "Connected Accessories" with audio waveform and battery status.
  - **Flicker-Free In-Place Updates**: Replaced brute-force `removeAllViews()` re-inflation with intelligent snapshot diffing. Existing views update their properties in-place without focus loss, highlight restarts, or waveform animation interruptions, completely eliminating modal blinking.
  - **DPAD HOME Dismissal**: Pressing DPAD HOME while the Bluetooth modal is open cleanly dismisses the modal and returns focus to the first app icon in the app dock.
- **HomeScreen & App Dock Layout Alignment**:
  - **Minimalist Continue Watching Card Redesign**: Reduced minimalist card width by 25% to `212dp` for improved card density and clean Leanback symmetry.
  - **Restored Dock Baseline & Card Spacing**: Restored original app dock bottom baseline positioning and standard visual spacing (`26dp`) between Continue Watching cards and dock top.
- **Volume Key Hold & Home Override Polish**:
  - **Volume Key Hold Repeat Loop**: Implemented rapid volume repeat loop in `HomeOverride` accessibility service for smooth, responsive volume control on remotes without native repeat.
  - **Dynamic Key Filtering Bypass**: Automated volume key filtering bypass while preserving Home key filtering to eliminate stock launcher flash.
- **Backup & Restore System**:
  - **Modular Backup & Restore**: Added granular restore options (Settings, Dock, Layout, Wallpapers, Icon Packs) with dedicated subpages.
  - **Background Looper Stability**: Fixed restore crashes by executing database and preference operations on appropriate background threads with safe UI synchronization.
- **Media Discovery & Wallpaper Polish**:
  - **Catalog Infinite Loop & Focus Jump Fixes**: Resolved pagination loops and focus jumps during catalog browsing, dual-indexing localized synopsis translations.
  - **Expanded Sofadrop Wallpapers**: Increased Sofadrop wallpaper pool to 30 high-resolution interleaved backgrounds.

---

## [v4.1.1] - 2026-11-18
### Added, Fixed & Enhanced (vs v4.1)
- **Backup & Restore Crash Prevention & Integrity**:
  - Automatically triggers the full launcher reset and icon cleanup routine prior to applying any backup restore, completely eliminating startup crashes and icon data corruption when restoring multiple backups back-to-back (e.g. switching between custom icons, Projectivy icons, and default icons).
  - Preserves user's selected "Now Watching" row style (Minimalistic vs Classic) across backup export and restore cycles.
- **Continue Watching Row Horizontal Navigation Freeze Fix**:
  - Resolved Continue Watching row freezing and becoming unresponsive after multiple rapid horizontal focus taps across home screen dock apps by fixing dock app family matching, view cache retention, and async update debounce handling.
- **Photo Fade & Ambient Vignette Polish**:
  - Added dynamic top and bottom vignette overlays (`bg_photo_fade_top` and `bg_photo_fade_bottom`) when Photo Fade is enabled, softening bright wallpapers behind the clock, weather, cricket score, now playing pills, and app dock for optimal eye comfort.
  - Ensured Photo Fade vignette overlays apply exclusively to user wallpapers and do not darken TMDb movie/series backdrop previews on Page 2.
  - **Dock Pill Vignette & Dark Glass Backing**: Embedded bottom vignette gradient sampling into `DockPillView` and applied a subtle translucent dark glass backing (`0x55000000`) beneath specular highlights for *Still Glass*, *Dynamic Glass*, and *Streamer Default* themes on bright wallpapers and when Photo Fade is active, eliminating white glare while retaining specular glossy highlights.
  - Fixed instant crash when opening `Streamer settings â†’ Appearance`.
- **Media Player & Cinematic Details Polish**:
  - **External Player Seamless Resume**: When clicking "Play" on a movie details page and pressing `BACK` from external players (CloudStream, Stremio, Nuvio, Wuplay), launcher resumes directly on that movie's details page with the Play button in focus, gracefully intercepting trailing BACK events and system panel close broadcasts.
  - **Poster Focus Memory**: When dismissing the movie details modal with DPAD BACK, focus returns directly to that movie's poster in the grid with active focus glow and sidebar synopsis, eliminating focus jump to the Search bar.
  - **CloudStream Clean Query**: Passes clean movie/series title without release year to CloudStream URI (`cloudstreamsearch://<Title>`) so provider scraper plugins (StreamPlay, HDHub4U, etc.) immediately return matching posters instead of blank screens.
  - **Preferred Player Menu**: Updated guidance across all languages (`en`, `ar`, `fr`, `tr`) to "Install Nuvio, Wuplay, Stremio or Cloudstream to select a default media player".
- **Page 2 Header Navigation**:
  - Fixed DPAD DOWN from Page 2 header buttons (Search, Calendar, Watched toggle, Category chips, Player pill) directly navigating to the posters grid.

---

## [v4.1] - 2026-11-17
### Added, Fixed & Enhanced (vs v4.0)
- **Unified Media Discovery & Search Explorer (Page 2)**:
  - Transformed Page 2 into a full-screen Media Discovery Explorer and Search Engine (`isSearchPage2Enabled`) with smooth vertical scroll transition between Page 1 and Page 2.
  - Redesigned Page 2 header bar integrating:
    - **Search bar**: Interactive expandable search with Voice Search (`android.speech.RecognizerIntent`) and on-screen keyboard filtering.
    - **TV Show Calendar**: Calendar button positioned directly in the Page 2 header; opens the full TV schedule overlay and returns directly to Page 2 on Back or D-pad Home. Removed separate Calendar icon from the Page 1 top bar.
    - **Watched Visibility Toggle**: Quick toggle (`Watched: Shown` / `Watched: Hidden`) with instant visual feedback and live catalog filtering.
    - **Category Filters**: Filter chips for **All**, **Movies**, and **Shows** with automatic sorting for anime formats.
    - **Catalog Taxonomy & Live Counter**: Inline genre indicator and dynamic title count badge.
    - **Preferred Player Selection Pill**: Quick player switcher (Nuvio variants, Stremio, CloudStream, or None with graceful feedback) right from the header.
  - Three-tier sliding taxonomy explorer: Browse genres (Action, Adventure, Comedy, Crime, Sci-Fi, etc.), subgenres / decades, and rich 5-column poster grids with 0% overlap.
  - Live synopsis box and backdrop previews updating dynamically as posters gain focus.
  - High-performance caching & debouncing: 24-hour disk cache and 800ms search throttling with query LRU cache, completely eliminating cold-start blank screens and navigation lag.
  - Catalog consolidation: Unified MDBList, SIMKL watchlist, and For You recommendation rows under "Discover catalogs Page 2".
- **Custom App Icons & Wallpaper Enhancements**:
  - **Custom App Icon Upload**: Upload custom image icons for any app on the dock or All Apps drawer with full support for PNG, JPG, WEBP, and GIF formats (max file size: **6 MB**).
  - **Video Wallpapers**: Native background video loop playback (MP4, MKV, WebM) with hardware-safe RAM thresholds to prevent out-of-memory issues on low-spec Android TV boxes:
    - Devices with **â‰¤ 1.6 GB RAM**: Max video size **35 MB** (capped at 1080p).
    - Devices with **â‰¤ 2.5 GB RAM**: Max video size **55 MB** (capped at 1080p).
    - Devices with **â‰¤ 3.5 GB RAM**: Max video size **75 MB** (supports up to 4K on capable hardware).
    - Devices with **> 3.5 GB RAM**: Max video size **100 MB** (supports up to 4K).
  - **Animated GIF Wallpapers**: Native infinite-loop playback for GIF and animated WEBP wallpapers using Android `AnimatedImageDrawable`.
- **App Dock & Context Menu Polish**:
  - Fixed dock glass backdrop sampling: Anchored `DockPillView` vertical slice coordinates to resting Page 1 positions (`restingWinY = winLocation[1] + scrollY`), completely eliminating color streaks, distorted wallpaper sampling, and flashing on D-pad Up navigation from Page 2.
  - Renamed main long-press action from "Upload app icon" to **Set app icon â€º**, opening submenus for "Upload app icon" and "Choose from icon pack".
  - Conditional submenu chevrons: "Add to folder" now displays the `â€º` chevron only when at least one folder already exists in that scope (dock or All Apps).
  - Instant menu dismissal: D-pad Home cleanly dismisses hold menus without stuck dialogs or focus leaks.
- **Enhanced USB OTG File Manager**:
  - Full read, write, rename, delete, copy, cut, paste, and backup/restore support on external USB OTG storage (exFAT & FAT32) on Android 11+ via `MANAGE_EXTERNAL_STORAGE` and MediaStore fallbacks.
  - Tree View accordion mode for nested directories with folder item count badges and subfolder creation.
- **CloudStream Player Integration**:
  - Added CloudStream (`com.lagradost.cloudstream3`) as a selectable preferred media player alongside Nuvio and Stremio.
- **1-Click Local ADB Default Launcher Setup**:
  - Built-in ADB default launcher setup wizard with remote focus trapping and equal-height choice boxes.

---

## [v4.0] - 2026-11-13
### Added, Fixed & Enhanced (vs v3.9.2.2)
- **Streamer Search Engine & Full-Screen Modal**:
  - Integrated high-speed unified search across Movies, TV Series, and Anime directly from the home screen top bar (positioned between Wi-Fi and Settings).
  - Built-in Voice Search (`android.speech.RecognizerIntent`) and on-screen D-pad keyboard input support with instant live filtering.
  - Smart Content Categorization: Filter chips for **All**, **Movies**, and **Series**; Anime titles are automatically sorted into Movies or Series based on their media format.
  - Rich Search Result Metadata: Card layout with high-resolution poster artwork, title, release year, unified green type pills (**MOVIE** / **SERIES**), and IMDb & TMDb rating badges.
  - Full non-truncated synopsis text display on the search details view without affecting home/catalog cards.
  - Card soft-focus memory: Retains soft-focus highlight on the active search result card when navigating into action buttons.
  - Isolated media player picker: Lets users choose playback apps (Nuvio variants, Stremio, external players) per search result without modifying global preferences.
- **Remote Button Mapper & Feature Switch Integration**:
  - Added dedicated **Streamer search** toggle row under `Streamer settings â†’ Turn features on/off`, controlling top-bar search button visibility and active search overlay state.
  - Added **Streamer search** action under `Streamer features` in the Button Mapper, allowing quick launch from any remote button or custom keymap.
- **Accurate Media Playback & Deep-Link Resolution**:
  - Strict external ID checks in `resolveImdbSync()` prevent titles without IMDb IDs from falling back to loose text searches that hijack unrelated content (e.g. *Gentlemen (2023)* vs *The Gentlemen (2024)*).
  - Strict year matching (`itemYear == resYear`) and exact title normalization for deep-link targets.
  - Graceful user feedback toast (`No IMDb ID available for "<title>" in <player>`) when an item cannot be resolved in Nuvio or external players.
- **Continue Watching Android 9/10 Compatibility**:
  - Restored `TvContract` Continue Watching on Android 9 and 10 devices by removing restrictive `TV_LISTINGS` permission gates.

---

## [v3.9.2.2] - 2026-11-13
### Added, Fixed & Enhanced (vs v3.9.2.1)
- **Universal Seamless Dock (`glassio` architecture)**:
  - Aligned `DockPillView` with `glassio` single unified surface rendering with style-matched fills (94% black `#EF000000` for Black AMOLED, 6% white liquid wash for Clear, 14% black tint for Frosted Glass, sharp backdrop for Dynamic/Still Glass).
  - Removed artificial decorative linear gradients, specular sheen, and 1px stroke cuts that previously produced horizontal cut lines across the dock.
  - Eliminated hardware RenderNode elevation shadows (`elevation = 0f`) across dock tiles, removing rectangular outline boxes.
- **Wallpaper Slideshow Dock Sync**:
  - Synchronous plate cache invalidation and redraw when slideshow wallpapers rotate, completely eliminating previous wallpapers getting stuck inside dock icons/banners.
- **App Drawer Grid & Navigation Polish**:
  - Fixed top row icon clipping on full grid pages by increasing top padding to `20dp` with `clipToPadding=false`.
  - Added full Snake D-pad navigation across all app grid rows and ends with smooth wraparound.
- **Universal YouTube Continue Watching**:
  - Unified playback tracking and history deduplication across official YouTube, SmartTube, and TizenTube.
- **Preferred Media Player Clean-Up**:
  - Removed buggy `space.nuvio.nativelegacy` from player discovery and package queries.

---

## [v3.9.2.1] - 2026-11-12
### Fixed
- Fixed all apps pinning to dock on app update.

---

## [v3.9.1] - 2026-11-11
### Added, Fixed & Enhanced (vs v3.9)
- **Minimalist Continue Watching & Strict App Filtering**:
  - Added **Minimalist** Continue Watching card style (`282Ã—64dp` horizontal glass pill matching `tvOS-Launcher`) alongside **Classic** under `Streamer settings â†’ Continue watching â†’ Card style`.
  - On **Page 1**, Minimalist Continue Watching dynamically filters to only the currently focused dock app; on **Page 2**, it displays all active Continue Watching items in a single row with full D-pad traversal (`App dock â†” CW cards â†” Discover catalogs`).
  - Kept **Live lyrics on homescreen** enabled when Minimalist CW is selected on Page 1.
  - Strictly filtered `Continue watching apps` to streaming / Watch Next apps (+ official YouTube), excluding file managers, launchers, and system utilities.
  - Added a master **Continue watching** on/off toggle as the top row inside `Continue watching`, synchronized with `Turn features on/off`.
- **Clean Wallpaper Clarity, Full Cinema Alignment & Top-Bar Navigation**:
  - Removed the top shadow/white haze from custom photos, folder wallpapers, and Bing Daily wallpapers; fixed pre-decode raw-bitmap luminance sampling order so dark wallpapers stay dark; and defaulted `Appearance â†’ Photo fade` to **Off** (keeping the top area clear even when bottom dock fade is enabled).
  - Anchored **TMDB Cinema** artwork, metadata, and a narrower `1280`-wide left-aligned synopsis block cleanly to the top-right below the top bar and focused icon label.
  - Clicking the top-bar **Wi-Fi** icon (when Music is off) now opens Android Wi-Fi Settings directly with matching luminance icon styling and D-pad focus return; long-pressing **Quick Settings** opens Android System Settings and preserves focus on the Quick Settings icon on `Back`.
  - Kept **Bluetooth** permanently enabled across the top icon bar and Quick Settings (removed the toggle and dead Quick Settings layout branches).
- **Centralized Feature Toggles (`Turn features on/off`)**:
  - Renamed and moved **Turn features on/off** directly above **Set launcher as default** in Main Settings, with master switches for **Calendar** (halting background refreshes & collapsing its top-bar gap when off), **Music**, **Continue watching**, and **Discover catalogs**.
- **Expanded Nuvio Player Variants & Deep-Link Resolution**:
  - Added individual detection, icon/label resolution, duplicate-label disambiguation, and scheme-aware launch resolution (`nuvio://`, `nuvio-legacy://`, `stremio://`, and launcher fallback) across all 7 supported Nuvio variants (`com.nuvio.tv`, `com.nuvio.app`, `com.nuvio.tv.test`, `com.nuvio.tv.launcher`, `com.manitux.nuviotr`, `com.robbdeeze.nuviotv`, and `com.nuvio.tv.lite`) under `Discover catalogs â†’ Preferred media player`.

---

## [v3.7] - 2026-11-08
### Added & Enhanced
- **Streamer Music Settings & Live Lyrics Control**:
  - Restructured Settings into dedicated "Streamer music" menu with independent sub-toggles:
    - Master **Streamer Music** toggle (On/Off).
    - **Live lyrics on homescreen** toggle (On/Off) â€” dynamically visible *only* when the master Streamer Music toggle is ON.
    - Clean `DPAD_BACK` navigation returning directly to the main Settings menu.
- **Homescreen Live Lyrics & Seamless Dynamic Layout**:
  - Floating live lyrics layover positioned directly below the Now Playing pill.
  - Synchronous immediate teardown in `SyncedLyricsEngine.clearImmediate()` canceling background network calls and ticks, eliminating previous song lyric flash during track transitions.
  - Wired instant lyric teardown on `Player.STATE_ENDED` in `MusicPlaybackManager`.
  - Guarded homescreen live lyrics visibility strictly with `musicPlaybackManager.isPlaying`, keeping lyrics hidden when audio is paused, ended, or buffering.
- **Rock-Solid Homescreen Dock Stability**:
  - Converted `syncHomeGapWithTopBar` to synchronous zero-latency sizing (`animate = false`).
  - Removed conflicting `android:animateLayoutChanges="true"` on `clockContainer`.
  - The app dock remains mathematically locked at 416dp without jitter or displacement when songs end or change.
- **Interactive Three-Segment Now Playing Pill**:
  - Redesigned the Now Playing pill into three independently focusable segments:
    - **Song Info** (Artwork + Marquee Title): click opens the full Streamer Music player overlay.
    - **Play/Pause button**: click toggles playback instantly.
    - **Next Song button**: click skips to next track with instant lyric reset.
  - Maintained artwork aspect ratio within pill rounded borders without overflowing padding when in focus.
- **Bidirectional DPAD Navigation Matrix on Homescreen**:
  - **All Apps icon (`allAppsButton`) DPAD_LEFT**:
    - With Cricket score and Now Playing pills both showing -> navigates to Cricket score pill.
    - With only Cricket score pill showing -> navigates to Cricket score pill.
    - With only Now Playing pill showing -> navigates to Now Playing pill (song title).
    - With neither pill showing -> stays locked on All Apps icon.
  - **Cricket Score pill**:
    - `DPAD_RIGHT` navigates directly to the All Apps icon.
    - `DPAD_LEFT` & `DPAD_UP` remain on the Cricket score pill.
    - `DPAD_DOWN` navigates to Now Playing pill (if visible) or app dock.
  - **Now Playing Pill**:
    - With Cricket score pill ON: `DPAD_UP` from all pill segments -> Cricket score pill; `DPAD_LEFT` from song title -> Cricket score pill; `DPAD_RIGHT` from Next button -> All Apps icon; `DPAD_DOWN` -> app dock.
    - With Cricket score pill OFF: `DPAD_UP` -> stays on pill; `DPAD_LEFT` from song title -> stays on song title; `DPAD_RIGHT` from Next button -> All Apps icon; `DPAD_DOWN` -> app dock.
- **All Apps Section Grid Refinement**:
  - Optimized grid to maximum 6 app icons per row (`columnCount="6"`) with balanced card dimensions, generous padding, and no clipping on `1.08x` focus scale.
- **Quick Settings & LocalSend Remote Controls**:
  - Added dedicated Now Playing tile in Quick Settings showing thumbnail artwork, marquee title, artist, live play/pause state, and playback duration progress bar.
  - Added remote HOME button dismissal for the LocalSend modal in Quick Settings, cleanly closing the transfer view and returning to homescreen.
- **Universal TV Screensaver & Ambient Integration**:
  - Fixed Ambient screensaver launch in Quick Settings on Android 14 / Google TV via hidden framework reflection (`Sandman.startDreamByUser()`), with fallback to ambient dream packages and system dream settings.
  - Fixed screensaver preference synchronization on Android 11: direct launcher intent for `com.android.systemui.Somnambulator`, internal `ScreensaverActivity` for local photos and gallery paintings, and correct system default fallback.
- **Android TV & Google TV Default Launcher Auto-Persistence Across Builds**:
  - Added stock Android TV launcher `com.google.android.tvlauncher` to `ALLOWED_PACKAGES` and `isTvHome()` detection in `HomeOverride`.
  - Added `android:priority="3"` to `CATEGORY_HOME` intent-filter in `AndroidManifest.xml` to outrank stock Android TV (`priority="2"`).
  - Self-healing `ensureHomeService()` automatically re-arms accessibility and clears `mCrashedServices` on every package update (`ACTION_MY_PACKAGE_REPLACED`).
- **Autoplay Watchdog on Playback Stalls**:
  - Added 10-second watchdog timer in `MusicPlaybackManager` that auto-skips to the next track if an audio stream stalls or fails to load.
- **Streamer Music UI Loaders**:
  - Indeterminate loader spinner displayed during YouTube Music search queries until search results are ready.
  - Indeterminate loader spinner displayed when selecting a search result song or quick mix until playback initializes.

---

## [v3.6.2] - 2026-11-07
### Fixed & Hardened
- **Trailer Playback Media3 HLS Support**:
  - Added `androidx.media3:media3-exoplayer-hls:1.5.1` dependency and ProGuard keep rules for `androidx.media3.exoplayer.hls.**`, resolving `ClassNotFoundException: androidx.media3.exoplayer.hls.HlsMediaSource$Factory` during HLS trailer stream playback.
- **TV Calendar Unaired Episode Watched Button Visibility**:
  - Conditioned `calendarWatchedBtn.visibility` on whether the episode has actually aired (`airTimestamp <= System.currentTimeMillis() || dateStr <= todayStr`). Future and unaired episodes strictly hide the "Mark watched" button.
- **Calendar Disabled "No Player Installed" State**:
  - When no supported third-party player (Stremio, Nuvio, Wuplay, VLC) is installed on the system, the calendar play button displays "No player installed" in a disabled, non-clickable, non-focusable, dimmed state (`alpha = 0.4f`), perfectly mirroring homescreen catalog behavior.
  - Hardened D-pad focus routing on adjacent action buttons (`Trailer`, `Mark watched`, and episode cards) to cleanly bypass the disabled play button back to the active episode card.
- **Streamer Files Multi-Select Direct DPAD_LEFT to Clear**:
  - In `FileAdapter`, when multi-selection mode is active, pressing `DPAD_LEFT` on any selected or focused file/folder from any column in the list or grid immediately navigates directly to the `Clear` button (`clearActionButton.requestFocus()`), preventing focus from jumping to other folders.
- **Streamer Music UI & Search Results Loading Spinner**:
  - Added centered, elevated (30dp) indeterminate loader spinner (`musicLoadingSpinner`) on Streamer Music UI and Search Results UI. Displays immediately when a mix or search result track is selected, maintaining user context until playback initializes (`isPlaying == true`), and cleanly dismissing on playback start or error.
- **Music Search Popup Dismissal on HOME**:
  - Retained active dialog reference `musicSearchDialog` and intercepted `KeyEvent.KEYCODE_HOME` so pressing the remote HOME button while the search bar popup is open cleanly dismisses the popup and resets the homescreen.
  - Added explicit dialog dismissal hooks in `resetToHomePage1()`, `onPause()`, `onStop()`, and `closeMusicOverlay()`.
- **Music Search Results "New Search" Navigation**:
  - Repositioned `musicBtnEditSearch` ("New Search") adjacent to the dedicated search results Now Playing banner and wired bidirectional D-pad focus: pressing `DPAD_LEFT` from the Now Playing pill focuses "New Search", and pressing `DPAD_RIGHT` from "New Search" returns focus to the Now Playing pill.
- **Search Results Retention on Track Change**:
  - In `MusicPlaybackListener.onTrackChanged`, prevented forced navigation to the playback UI (`showMusicPlayingState()`) while browsing search results (`musicSearchResultsLayout.visibility == View.VISIBLE`), updating only the top Now Playing banner while preserving the user's active search results view.
- **Streamer Music Exit Transition Polish**:
  - Synchronized exit animation and dock gap recalculation in `closeMusicOverlay()` to completely eliminate visual dock displacement when returning from music playback to the homescreen.
- **Quick Settings Music Pill Immediate Removal**:
  - Clearing audio queue (`musicPlaybackManager.clearQueue()`) and updating quick settings tiles immediately when music support is disabled in Streamer Settings.
- **LocalSend File Picker & Multi-Select Integration**:
  - Instant single-click selection in document picker mode, dedicated action bar with `[ OK ($count) ]` button, and explicit long-press entry for multi-item transfers.

---

## [v3.6.1] - 2026-11-06
### Fixed & Hardened
- **Calendar Navigation & Natural Scrolling**:
  - Resolved focus trap where focus was caught on the action buttons (`Play` / `Trailer`) by implementing dynamic viewport inspection (`getVisibleOrActiveEpisodeCard`), enabling immediate escape back to adjacent visible episode cards via `DPAD_LEFT`.
  - Replaced relative coordinate calculation (`offsetDescendantRectToMyCoords`) with invariant vertical offset computation (`getDescendantTopInScrollView`), eliminating scroll coordinate corruption and viewport pinning.
  - Restored natural card-by-card scrolling: removed forced top-pinning on focus transitions, allowing smooth focus progression down the episode list while strictly constraining viewport scrolling to boundary thresholds.
  - Restored two-way navigation between the top Tab bar (`My shows` / `All premieres`) and episode cards without losing focus.
- **Homescreen Now Playing Pill Persistence**:
  - Fixed missing Now Playing pill below the cricket score on the homescreen by synchronizing exit animation in `closeMusicOverlay`, ensuring `updateNowPlayingPill()` executes after the music overlay visibility transitions to `GONE`.
  - Aligned pill visibility conditions with Quick Settings (`currentTrack != null`), allowing the pill to remain persistent across active, buffering, and paused playback states with dynamic Play/Pause status indication.
  - Added synchronous dock gap adjustment (`syncHomeGapWithTopBar`) on pill visibility updates, ensuring no overlap or layout jump between the clock, cricket score, and now playing widgets.
- **Global Home Button System Reset**:
  - Hardened `HomeOverride` accessibility service with explicit task-clearing intent flags (`FLAG_ACTIVITY_NEW_TASK or FLAG_ACTIVITY_CLEAR_TOP or FLAG_ACTIVITY_SINGLE_TOP`) and Android 14 compliant package-explicit broadcast delivery (`CLOSE_PANELS`).
  - Implemented `resetToHomePage1()` in `MainActivity` to reliably dismiss all open overlays (TV Calendar, Streamer Music, Cricket Modal, Quick Settings, In-App Trailer Player, Settings, All Apps) and smooth-scroll back to Page 1 dock (focusing YouTube) upon pressing the remote HOME button from anywhere in the launcher.
- **Streamer Music UI Exit Transition Polish**:
  - Replaced instantaneous dismissal with a synchronized 120ms alpha fade-out and dock gap recalculation in `closeMusicOverlay()`, eliminating homescreen dock jumping when exiting back to the homescreen.
- **Android 9 / Legacy Storage Permissions**:
  - Added startup permission request handling for legacy `READ_EXTERNAL_STORAGE` and `WRITE_EXTERNAL_STORAGE` on devices running Android 9 / API 28 and below, while preserving modern scoped storage behavior on Android 10+.

---

# Streamer Launcher - Changelog

## [v3.6] - 2026-11-05
### Added & Personalization
- **IMDb Quality Verification Gate for "For You" Recommendations**:
  - Implemented dual-threshold IMDb rating verification gate ensuring every title recommended in personalized "For You: Movies" and "For You: TV Shows" catalogs satisfies strict minimum quality standards before caching and publication.
  - OpenAPI-aligned client retrieval with batch coalescing, deduplication, and resilient fallback handling against network / IMDb provider outages.
- **Global Music Mixes Expansion**:
  - Expanded `GLOBAL_CATALOG` in `RegionalMusicDirectory` to 24 diverse, curated playlists across world genres (90s Alternative/Grunge, 2000s Pop Nostalgia, Tropical & Deep House, Hip-Hop Bangers, Indie Pop, Retrowave/Synthwave, Cinematic Soundtracks, Peaceful Piano, Late Night Jazz, Disco & Funk, Modern Country, High Energy Workout, and more).
  - Clean regional personalization: automatic location lookup using `geo_city` / `geo_country` ensures international locations (e.g. Amsterdam, London, Cairo, Mexico City) strictly receive global/Western mixes without inappropriate Indian genre bleed.
  - Dynamic music search hints and suggestion chips automatically adapting based on user's geographic region.

### Fixed & Hardened
- **Streamer Music UI Navigation Crash**:
  - Resolved fatal `IllegalArgumentException: parameter must be a descendant of this view` triggered by DPAD UP from quick playlist cards or DPAD LEFT from the Rotate Mixes button.
  - Implemented boundary focus trapping, container focus disabling (`android:focusable="false"` on `musicOverlay`), and defensive rescue logic to prevent remote focus from escaping the overlay to background views.
- **Cricket Settings Reordering & Validation Gating**:
  - Reordered Cricket settings submenu under Streamer settings -> Appearance -> Cricket score:
    1. *CricketData API key* (top position)
    2. *Cricket scores* (toggle)
    3. *Refresh scores now*
  - Enforced gating: toggling scores and refreshing remains strictly disabled until the API key is entered and validated (`checkKey()`), automatically enabling upon successful verification.
- **Cricket Toggle Homescreen Dock Fluctuation**:
  - Fixed background homescreen layout jitter and dock displacement when toggling cricket scores ON/OFF by introducing synchronous layout measurement (`syncHomeGapWithTopBar`), eliminating multi-frame asynchronous layout latency.
- **Streamer Files Scroll Position & Viewport Retention**:
  - Fixed viewport jumping in Streamer Files when returning from a subfolder in internal storage.
  - Implemented persistent scroll state and pixel offset tracking (`FolderNavState` with `scrollToPositionWithOffset`), preserving exact scroll offset and visible directory structure upon pressing Back.
- **Changelog Navigation & Download Progress Polish**:
  - Enlarged changelog display container with standalone D-Pad focusability and smooth scrolling.
  - Relocated "Update now" button to screen bottom with generous breathing room and decoupled download progress bar from the update action button.
  - Shifted developer GitHub attribution footer to the screen bottom for clean visual hierarchy.

---

## [v3.5] - 2026-11-05
### Added
- **Streaming SIMKL TV Calendar Parser**:
  - Memory-efficient streaming JSON parser (`StreamingJsonReader`) processing large multi-megabyte calendar feeds with bounded memory allocation.
  - Rolling 16-day windowing (-1 to +14 days) and two-day global timezone margin filter ensuring airing badge synchronization across any local timezone.
  - Instantaneous calendar day-group rendering and cached airing badges with effective weather-location timezone alignment (IST/local).
- **Consolidated Watchlist Request Engine**:
  - Single-flight request coalescing (`fetchWatchlistCoalesced`) for SIMKL watchlist requests, eliminating duplicate concurrent queries.
  - Mathematical isolation of in-flight tasks keyed by account, session generation, media type, and watchlist status (`${account}_${gen}_$catalogId`).
  - Cache availability differentiation (`hasCachedItems`) ensuring valid empty watchlists (`[]`) are persisted on disk and avoid recurring network requests.
  - Dynamic wallpaper catalog cache reuse in `SofadropEngine`, eliminating up to 6 redundant network requests per rotation.
- **Watched-Data Sync Single-Flight Coalescing**:
  - Coalesced concurrent full watched-data synchronization requests (`fetchWatchedData`) under `publicationLock`, preventing simultaneous multi-endpoint network bursts (~2.8 MB each).
  - Bounded executor lifecycle hardening with safe in-flight task removal and reference identity verification.

### Changed
- **Context-Menu Watched Status Optimization**:
  - Completely decoupled SIMKL watched-status inspection from UI-thread JSON disk parsing, moving watched cache loading to asynchronous background warmup.
  - Reduced context-menu opening latency from 60â€“800 ms to instantaneous (<1 ms / 0 ms main-thread I/O) on resource-constrained TV hardware.
- **Low-Memory Strategy Hardening**:
  - Proactive memory-pressure trimming (`TRIM_MEMORY_RUNNING_CRITICAL`), guarded bitmap recycling, and safe fallbacks for ~929 MB RAM devices.
  - Cold startup Total PSS reduced to 48.4 MB (down by ~4 MB from v3.4), maintaining system operating status `normal`.

### Fixed
- **Cross-Account State Leakage & Disconnect Cleanup**:
  - Fixed `CalendarManager.clearUserShows()` to delete `simkl_user_shows.json` from disk upon account logout or disconnect.
  - Decoupled `clearUserShows()` from ordinary calendar cache invalidation (`clearCache()`), preserving user tracked shows during weather timezone updates.
  - Implemented late asynchronous write protection, rejecting out-of-order in-flight responses if account or session generation changed during fetch.
- **Watchlist Infinite Re-fetch Loop**:
  - Resolved `CatalogManager` defect that treated empty watchlists as network failures, advancing `lastRefresh` timestamp and clearing `lastError`.

---
## [v3.4] - 2026-11-04
### Added
- **Streamer Music Integration**:
  - Full-featured YouTube Music audio streaming engine using Media3 ExoPlayer with background playback and dynamic waveform visualization.
  - Regional mixes and playlists discovery directory on Page 1, instant music search with debounced queries and result suggestions.
  - Status bar Now Playing pill widget with smooth marquee track title, album artwork, and direct shortcut back to playback view.
  - Interactive playback controls: seekbar scrub with remote DPAD (forward / backward by 5 seconds), shuffle toggle, and track queue management.
  - Disconnect detection with warning prompt to reconnect internet during streaming interruption.
- **Floating Quick Settings Panel**:
  - Compact glass floating panel positioned directly beneath the Quick Settings top-bar action with full D-Pad focus trapping.
  - Live Now Playing tile within Quick Settings showing real-time playback progress bar, duration timestamps, and one-click navigation to the music player.
  - Exact D-Pad cyclic navigation matrix with continuous snake wrapping across tiles whether Now Playing is active or hidden.
- **Restructured Homescreen Dimming Preferences**:
  - Subpage under Streamer settings -> Appearance -> Dim homescreen components.
  - Independent toggles for Dim Cricket score and Dim Now playing.
  - Fixed-anchor layout preservation: dimming the cricket score pill preserves its layout space so the Now Playing pill remains strictly stationary without jumping.
  - Expanded dim timeout durations: added 45 sec (options from Off to 15 min).

### Changed
- **Unified Quick Settings Tile Aesthetics**: Cleaned up tile color schemes on LocalSend and Input to match the sleek neutral TV glass design.
- **Navigation Flow Polish**: Streamer Settings back navigation seamlessly restores focus to Quick Settings button on homescreen.

### Fixed
- **Home Button Exit Dock Shift**: Eliminated visual app dock glitch when exiting music playback directly to the homescreen via the Home button.
- **Music UI Banner Highlighting**: Restored high-contrast focused style and focus breathing padding for the Now Playing banner when navigating from the Rotate Mixes button.
- **Search Card Geometry**: Fixed card positioning in search results so focused cards maintain stable alignment without shifting adjacent cards.

---

## [v3.3] - 2026-11-04
### Added
- **MDBList Private & Dynamic Lists Integration**: Automatic import of user lists (dynamic, linked, and static) from connected MDBList accounts with on-device API resolution and deduplication.
- **Dynamic Order Preservation**: Disabled catalogs are cleanly omitted from Reorder catalogs; re-enabling appends them to the bottom to protect customized catalog arrangements.

### Changed
- **Page 1 Collapsible Navigation**: Updated top bar layout order (`All apps`, `Calendar`, `System Settings`, `LocalSend`, `Streamer Files`, `WiFi`, `Input`, `Refresh`, `Streamer Settings`, `More`). `All apps`, `Calendar`, and `System Settings` remain permanently visible, and DPAD navigation smoothly follows visual icon sequence.
- **Input Action Modernization**: Renamed homescreen HDMI button and header to "Input".
- **Discover Catalogs Menu Restructuring**: Restructured `Discover catalogs` subpage; moved "Play from assistant UI" exclusively into `Preferred media player`, and relocated "Watched content filtering" and "Taste profile" under `SIMKL`.

### Fixed
- **Discover Catalogs Boundary Stability**: Resolved edge overscroll glitch when navigating past the last catalog in `catalogsRailScroll` by disabling nested scrolling, enforcing a 320dp minimum container height, and guarding `HomeScrollView` focus deltas.

---

## [v3.2] - 2026-11-03
### Added
- **Direct Hardware Screenshot Capture Engine**: Bypasses SystemUI via `AccessibilityService.takeScreenshot(Display.DEFAULT_DISPLAY, ...)` (API 30+), captures `HardwareBuffer` directly from SurfaceFlinger, converts to Bitmap, and writes to `Pictures/Screenshots` via `MediaStore` with confirmation Toast.
- **Accessibility Security Policy Compliance**: Declared `canTakeScreenshot="true"` and `canPerformGestures="true"` in `home_override.xml`.

### Changed
- **Button Mapper System Actions Cleaned Up**: Removed non-TV compatible options (`Recent apps`, `Notifications`, `Quick settings`). Only TV-applicable actions (Home, Back, Power menu, Take screenshot, Sleep display) remain.
- **Navigation Intent Fallbacks**: Added direct `Intent(ACTION_MAIN).addCategory(CATEGORY_HOME)` and `onBackPressed()` fallbacks when accessibility key injection is restricted.

---

## [v3.1] - 2026-11-02
### Added
- **AI SIMKL Taste Profile Engine**: On-device personalized recommendations ("For You: Movies" and "For You: TV Shows").
- **Real-time SIMKL Watchlist Sync**: In-place toggle for watchlist state with zero UI disruption.
- **Package Uninstallation & Dock Auto-Sync**: Instant removal and auto-insertion of apps in dock.
- **Automated Cricket Fixture Format Discovery**: Deep API resolution distinguishing ODIs, Tests, and T20s.

---

## [v3.0] - 2026-10-31
### Added
- Integrated high-speed LocalSend wireless file transfer.
- Built-in Leanback "Streamer Files" file manager and APK installer.
- Hardware HDMI/AV source switching.
- Accessibility Button Mapper for remote controls.
