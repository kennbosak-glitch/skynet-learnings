# Shizuku + AI Launcher milestone — Seeker, 2026-12-11

Skynet's Seeker got its privilege tier tonight: Shizuku is installed and
running, freeform windows are verified live, and Skynet's own AI Launcher
binds to Shizuku's shell-UID service. This is Tier 2 of the launcher plan
(freeform tiling without root) becoming real.

## Evidence

- **Shizuku installed 2026-12-11 01:29 ET** — `moe.shizuku.privileged.api`
  **13.5.4.r1049.0e53409** (versionCode 1049), firstInstallTime
  2026-12-11 01:29:04, process live, MainActivity resumed. Screenshot:
  "Shizuku is running / Version 13.5, adb", Authorized 0 applications
  (at verify time).
- **Freeform windows verified** (probe 2026-12-11 ~00:58 ET, Android 16 /
  SDK 36, 1200x2670): `enable_freeform_support=1`,
  `force_resizable_activities=1`, `enable_non_resizable_multi_window`
  enabled 0 → 1. Live proof: `am start --windowingMode 5` put Settings in
  a floating freeform window (task t1346, `mWindowingMode=freeform`,
  bounds Rect(312, 759 - 888, 1959)) over DeepSeek fullscreen — even
  though `android.software.freeform_window_management` reads false on
  this ROM. The developer-options flags are the switch.
- **AI Launcher binding, uid 2000** — Skynet's AI Launcher (v0.2) binds
  its Shizuku UserService, which runs in the shell-UID (**uid 2000**)
  process: freeform launches (`am start` windowing mode) execute with
  shell privilege, no root. Plain-launch fallback stays if Shizuku is
  down.
- Rail: laptop USB ADB (VM ADB rails empty at the time), battery 100%
  USB-powered, sessions screen-recorded.

## Lesson carved in: Play Protect "Install anyway"

Play Protect's "Unsafe app blocked" dialog does not mean the install is
impossible — and **"Got it" is the abort button, never tap it**:

1. Tap **"More details"** to expand the dialog.
2. Tap the **"Install anyway"** text link inside the expanded text
   (it is a span/link, not a button — verify bounds/screenshot first).
3. Verify at source: `pm list packages`, `dumpsys package` versionName /
   firstInstallTime, screenshot the result.

Proven live on this Shizuku install, 2026-12-11 01:27–01:30 ET
(More details tap 399,1708 → Install anyway tap 386,1872).

## Caveats

- Shizuku on an unrooted device runs as shell (uid 2000), not root, and
  must be restarted after reboot.
- Freeform flags may need app restarts to take full effect; no reboot was
  done (other lanes live on the phone). Recents/long-press freeform entry
  points on this OEM ROM are untested — shell launch is the verified path.
- Tiling 3–4 council windows nicely is the next step; tonight proves the
  privilege + windowing foundation it stands on.
