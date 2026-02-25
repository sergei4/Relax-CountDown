# Relax Countdown MVP Requirements (Windows)

## 1. Scope
- Desktop application for Windows only.
- Runs in background for all users on a single PC with shared settings.
- Enforces work/rest cycle:
  - Work period default: 60 minutes (configurable).
  - Rest period default: 30 minutes (configurable).

## 2. Product Goal
- Reduce continuous work time by forcing regular rest breaks using a lock screen flow.

## 3. Functional Requirements
1. Timer cycle:
   - Start work timer after app launch.
   - After work timer expires, start rest timer and show lock screen.
   - After rest timer expires, unlock automatically and restart work timer.
2. Lock screen:
   - Full-screen, minimalistic UI.
   - Must display countdown timer for remaining rest time.
   - Must display input field for unlock code.
3. Unlock logic during rest:
   - Unlock if user enters valid one-time code.
   - Unlock if user enters valid super code.
   - Unlock automatically when rest timer reaches zero.
4. Telegram code delivery:
   - Generate a new 5-digit code for each lock event.
   - Send code to one configured Telegram chat (`chat_id`).
   - If Telegram send fails, lock screen still appears and only super code can unlock.
5. Startup and restore:
   - App starts automatically with OS.
   - If app/system restarts during active rest period, restore same rest period from persisted rest-end timestamp.
   - If restored launch time is already after rest-end timestamp, do not lock screen; start new work period.
6. Tray behavior:
   - App shows tray icon while running.
   - Clicking tray icon opens settings only after admin password entry.
7. Settings and install-time setup:
   - Required settings are collected during installation.
   - Admin password is set during installation.
   - `chat_id` is set during app setup.
   - Settings can be changed only by administrator (password required).
8. Optional widget:
   - App can show a widget with remaining time until next rest.
   - Widget is disabled by default.
9. Basic anti-termination protection (MVP level):
   - Prevent normal in-app exit/close path for standard users.
   - Configure autostart.
   - Watchdog-style process relaunch on unexpected process stop.

## 4. Non-Functional Requirements
- Platform: Windows only (MVP).
- UX: lock screen style must stay minimalistic and distraction-free.
- Security:
  - Store admin password and super code securely (hashed/encrypted at rest).
  - Persist settings in protected location with admin-only update path.
- Reliability:
  - Timer state persistence must survive OS/app restart.
  - Recovery logic must be deterministic based on saved timestamps.
- Performance:
  - Background operation with low CPU/RAM usage in idle state.

## 5. Data Requirements
- Persisted configuration:
  - Work duration minutes.
  - Rest duration minutes.
  - Telegram bot token (or secure reference) and single `chat_id`.
  - Widget enabled/disabled flag.
  - Admin password hash.
  - Super code secret (securely stored).
- Persisted runtime state:
  - Current cycle mode (`work` or `rest`).
  - Current period start timestamp.
  - Rest period end timestamp (mandatory for restart recovery).
  - Last lock event metadata (timestamp, delivery success/failure).

## 6. Explicit Decisions (Decision Log)
1. Protection scope for MVP:
   - Chosen: basic anti-termination only.
   - Alternatives: service-level or hardened anti-removal.
   - Reason: lower implementation complexity for MVP.
2. Unlock policy:
   - Chosen: allow unlock by code, super code, or timer expiry.
   - Alternative: no early unlock.
   - Reason: keep practical usability while preserving forced break baseline.
3. Telegram failure behavior:
   - Chosen: still lock; unlock only via super code.
   - Alternative: skip lock or show local fallback code.
   - Reason: strict enforcement even without network.
4. Deployment model:
   - Chosen: single PC, all users share one config.
   - Alternative: per-user or centralized multi-PC control.
   - Reason: aligns with MVP scope.
5. Code policy:
   - Chosen: new one-time 5-digit code every lock.
   - Alternative: reusable code for period.
   - Reason: simpler and safer unlock flow.

## 7. Assumptions
- MVP is a local-first desktop app without central management server.
- No brute-force protection in MVP (no attempt limits), by explicit request.
- One Telegram destination chat is sufficient for MVP operations.
- Super code exists for emergency/offline unlock path.

## 8. Out of Scope (MVP)
- macOS/Linux support.
- Enterprise centralized policy server.
- Advanced anti-tamper hardening (kernel/service hardening, policy lockdown).
- Multi-chat notification routing.

## 9. Acceptance Criteria
1. With default settings, app locks exactly after 60 minutes of work and starts 30-minute rest countdown.
2. Lock screen shows countdown and code input; style remains minimal.
3. Valid generated 5-digit code unlocks during rest.
4. Valid super code unlocks during rest and when Telegram delivery failed.
5. When Telegram send fails, regular code unlock is unavailable, super code still works.
6. After app/OS restart during active rest, remaining rest time is restored from saved rest end.
7. If rest already ended before restart completes, lock screen does not appear and new work period starts.
8. Tray icon is visible during runtime; settings require admin password.
9. Widget is off by default and can be enabled in admin settings.
