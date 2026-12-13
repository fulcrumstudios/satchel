# Satchel Public Beta â€” Distribution & Launch Checklist

*Public-facing beta readiness roadmap for `satchel-public` (synthesized from late-2026 Windows, Google Cast, Android TV, and mobile-web distribution requirements). Goal: **sub-60-second QR scan to gameplay** with zero guest app installs or accounts.*

---

## Phase 1 â€” Pre-Beta Trust & Platform Registration (T-6 to T-4 Weeks)
- [ ] **Windows Code Signing (`SatchelPC.exe` + Optional Pre-Login Boot Service):**
  - Enroll **Azure Artifact Signing** (Basic) or fallback cloud HSM OV certificate (RFC 3161 timestamping via `timestamp.acs.microsoft.com`).
  - Register **Microsoft Partner Center** (`$0`) for dual-channel Win32 MSI distribution (removes SmartScreen download prompts during Store installs while supporting the optional `LocalSystem` pre-login boot service).
- [ ] **TV & Cast Registration:**
  - Register **Google Cast Custom Web Receiver** (`$5` one-time, dedicated studio email, HTTPS hosting, `gstatic.com` CAF SDK, `options.disableIdleTimeout = true`, H.264 default for Chromecast w/ Google TV 4K compatibility).
  - Register **Google Play Console** (`$25` one-time) + **Android Developer Verification** (package name + APK signing key registered ahead of global sideloading enforcement in 2027).

## Phase 2 â€” Public Repo Hygiene, Signed Packaging & Browser QA (T-4 to T-2 Weeks)
- [ ] **Public Trust Docs (`satchel-public`):**
  - Complete `README.md`, `LICENSE`, `CODE_OF_CONDUCT.md`, `SECURITY.md` (RFC 9116 with 72-hour response SLA).
  - Publish transparent **Pre-Login Boot Service** architecture/permissions guide (explaining opt-in install & 1-click uninstall) and **Anti-Cheat Compatibility Notice** for BYO-PC streaming.
- [ ] **Signed Offline Windows Installer:**
  - Build offline `/qn` MSI via **WiX Toolset** (`FirewallException`, no `netsh`, no stub downloader) + auto-updater (**Velopack** / **WinSparkle**).
  - Sign every `.exe`, `.dll`, updater, and `.msi` in CI, emit SBOM + provenance attestation, verify WebView2 Evergreen detection, and pass Windows 11 Smart App Control (SAC) audit.
- [ ] **Android TV & Cast Connect Compliance (2026 Mandates):**
  - Ship `.aab` satisfying **TV-G6** (32-bit `armeabi-v7a` + 64-bit `arm64-v8a` aligned to **16 KB page sizes**, verified via `check_elf_alignment.sh` & `zipalign -v -c -P 16 4`).
  - Verify `LEANBACK_LAUNCHER`, 5-way D-pad navigation, Back-to-exit, 5% overscan safe area, 320Ã—180 / 1280Ã—720 banners, unaltered 1080p 16:9 screenshots, and **Offline D-pad Reviewer Demo Mode (TV-G5)**.
- [ ] **Zero-Download Dual-Lane Mobile Controller QA:**
  - Verify **Lane 1** (public HTTPS SPA + `wss://` signaling â€” zero **Chrome 147 Local Network Access** prompts, immune to **iOS 26 Safari** raw-IP WebSocket failures) seamlessly upgrades to **Lane 2** (LAN WebRTC `RTCDataChannel` via STUN/TURN).
  - Verify `navigator.wakeLock`, `touch-action: none`, iOS mute-switch audio bypass (`navigator.audioSession.type = 'playback'`), and one-tap seat reclaim / host kick.

## Phase 3 â€” Reputation Warm-Up & Public Beta Launch (T-2 to Launch + 14 Days)
- [ ] Pre-submit signed MSI to **Microsoft Security Intelligence (WDSI)** 24â€“48h before distribution; submit Microsoft Store Win32 + `winget-pkgs` PR.
- [ ] Seed **30â€“50 private beta testers** (and 18â€“20 Play Closed Testers if personal Play account) to build SmartScreen reputation and hit `< 60s` (`< 45s` p75) QR-to-first-input telemetry (`â‰¥ 70%` clean joins).
- [ ] Record one **uncut 45-second proof video** (QR scan â†’ instant living-room play) differentiating Satchel from desktop-only Moonlight/Apollo forks.
- [ ] Staged beta launch: **Day 1** (`@Fulcrum_Dev` & Discord) â†’ **Days 3â€“5** (`r/MoonlightStreaming` / indie gaming teardowns) â†’ **Days 7â€“14** (Show HN).
