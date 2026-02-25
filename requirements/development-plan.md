# Relax Countdown MVP Development Plan

## Stage 0: Technical Baseline and ADR
- Define technology stack and runtime model (`main app + watchdog`).
- Document storage model for configuration and timer state.
- Capture key MVP architecture decisions and trade-offs.
- Exit criteria: one approved architecture document with core decisions.

## Stage 1: Application Skeleton and Background Cycle
- Implement Windows app shell with background startup behavior.
- Implement cycle engine (`work -> rest -> work`) with configurable durations.
- Add internal event model for cycle transitions.
- Exit criteria: stable configurable timer cycle in development environment.

## Stage 2: Persistence and Restart Recovery
- Persist runtime state (`mode`, timestamps, `rest_end`).
- Restore state on app/system restart.
- Implement rule: if rest already ended on startup, skip lock and start new work period.
- Exit criteria: restart scenarios match requirements.

## Stage 3: Lock Screen UI
- Build full-screen minimalistic lock screen.
- Show rest countdown and code input field.
- Connect lock screen visibility to cycle state transitions.
- Exit criteria: lock screen appears at rest start and auto-unlocks on timer end.

## Stage 4: Unlocking and Code Validation
- Add one-time 5-digit code lifecycle per lock event.
- Add super-code validation path.
- Implement unlock conditions: valid code, super-code, or rest timeout.
- Exit criteria: all unlock paths work correctly.

## Stage 5: Telegram Delivery
- Integrate Telegram Bot API for one `chat_id`.
- Send newly generated code on each lock event.
- Implement failure behavior: lock anyway, unlock only with super-code.
- Exit criteria: success/failure paths conform to requirements.

## Stage 6: Admin Settings, Tray, Access Control
- Add tray icon and entry point to settings.
- Protect settings with admin password prompt.
- Restrict settings changes to authenticated admin.
- Exit criteria: settings inaccessible without admin authentication.

## Stage 7: Autostart and Basic MVP Protection
- Configure OS autostart.
- Block standard user exit via UI.
- Implement watchdog restart on unexpected process termination.
- Exit criteria: app recovers after forced stop and keeps policy active.

## Stage 8: Optional Widget
- Implement optional desktop widget for remaining time to next rest.
- Keep widget disabled by default.
- Manage widget state via admin settings.
- Exit criteria: widget toggles correctly and shows accurate remaining time.

## Stage 9: Installer and Initial Setup
- Build installer flow that collects required settings:
  - Work/rest durations
  - Telegram bot credentials and `chat_id`
  - Admin password
  - Super-code
  - Widget default flag
- Ensure app is ready after installation without manual config edits.
- Exit criteria: clean install leads to operational app.

## Stage 10: Testing, Stabilization, and Release
- Implement test suite:
  - Unit tests for timer logic and validation logic
  - Integration tests for persistence and restart recovery
  - End-to-end checks for lock/unlock and Telegram failure behavior
- Execute acceptance criteria checklist from MVP requirements.
- Prepare release build and update documentation.
- Exit criteria: all MVP acceptance criteria passed and release artifact produced.
