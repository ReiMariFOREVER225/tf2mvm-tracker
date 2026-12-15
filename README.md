<p align="center">
  <img src="src/Tf2MvmTracker/Assets/emblem.png" alt="TF2 MvM Teammate Tracker" width="96" height="96" />
</p>

<h1 align="center">TF2 MvM Teammate Tracker</h1>

<p align="center">
  A privacy-first, VAC-safe Windows desktop teammate tracker and rating tool for <strong>Team Fortress 2 · Mann vs. Machine (MvM)</strong>.<br/>
  Automatically detects human teammates on <code>mvm_*</code> maps, featuring a live match roster, local &amp; optional self-hosted community tier ratings, non-intrusive risk alerts with classic MvM audio, dual industrial themes, mission difficulty badges, verified self-updates, and multi-format exports.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20x64-F2A33A?style=flat-square&logo=windows" />
  <img alt=".NET 9" src="https://img.shields.io/badge/.NET-9.0%20WPF-512BD4?style=flat-square&logo=dotnet" />
  <img alt="Tests" src="https://img.shields.io/badge/tests-300%20passing-4CC38A?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/license-MIT-7BD389?style=flat-square" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="docs/preview.png" alt="TF2 MvM Teammate Tracker Preview" width="880" />
</p>

---

## Key Features (v2.1.3)

- **MvM-Only Filtering**: Automatically activates only on `mvm_*` maps, filters out bots, SourceTV, and your own Steam account, and records only real human teammates.
- **Dual-Channel Capture & Packet-Loss-Resilient Parsing**:
  - **Automatic Local RCON Channel**: Watches TF2 console events (server join, map/mission change, player join/leave, wave transitions) to trigger `status` queries on demand, supplemented by a 45-second in-match heartbeat to track wave progress and elapsed duration when no roster changes occur. Stops polling automatically when leaving MvM or closing TF2.
  - **Out-of-Order UDP Tolerance & Multi-Key Server Identity**: Reconstructs `status` snapshots even when Source Engine UDP fragments arrive out of order (e.g., player rows arriving before `# userid` or delayed header fields interleaved mid-roster), and correlates multiple server identifiers (`steamid`, `public IP`, `udp/ip`, and normalized hostname) so transient `steamid` packet drops never split a single match into duplicate sessions.
  - **Manual / Fallback Hotkey Channel**: Continuously tails `tf/console.log` so pressing your configured in-game hotkey (default `INS`; supports `PGUP`, `PGDN`, `HOME`, `END`, `DEL`) captures `status` without requiring RCON.
- **Four-View Roster & Separated Local / Cloud Rating System**:
  - Switch between **Current Match** (live teammates & qualification progress), **Match History** (aggregated qualified encounters), **Daily Lookup** (teammates and mission history by local date), and **Teammate Ratings** (centralized Red / Orange / Yellow / Green local ratings and optional cloud tiers, with tier filters, JSON/CSV export, and JSON merge import).
  - **Strict Separation of Local & Cloud Ratings**: Local ratings (Red / Orange / Yellow / Green + custom notes and quick phrases) are 100% offline and never trigger network traffic. **Cloud Ratings** live in a dedicated dialog that verifies your API token and voting role beforehand, submitting positive/negative votes, reasons, and negative observation periods (Permanent / 30 / 90 / 180 days) strictly per `SteamID64`—never uploading unrated bystanders or match telemetry. Clearing match history or deleting a player record preserves saved local ratings.
  - **Red / Orange Risk Entry Alerts & TF2 MvM Audio**: Displays native Windows notifications without stealing game focus when a Red- or Orange-tier player joins your current match (deduplicated to once per player per match, with customizable title/body templates supporting `{player}`, `{level}`, `{reason}`, `{source}`, and `{map}`). Extracts classic MvM alert audio offline from your local `tf2_sound_misc_dir.vpk` (falling back to a built-in royalty-free synthesized chime) and supports custom `.wav` / `.mp3` files with volume control and preview.
  - **Optional Self-Hosted Cloud Tier Sync (Off by Default)**: Connects to a user-configured community server using a Windows DPAPI-encrypted token. Sync freshness is tracked via server UTC snapshot timestamps and server URL, handling server rollbacks, rebuilds, and server migrations cleanly. Local ratings take display priority (with cloud reference on hover), and risk alerts support an optional "Local rating overrides cloud alert" toggle.
  - **Offline Steam Friends Badge**: Reads your current account's friend list directly from local Steam config (`userdata/<AccountID>/config/localconfig.vdf`) with zero network requests or Steam Web API keys, highlighting friends across all views, detail dialogs, and exported reports with a one-click "Friends Only" filter.
  - **Mission Difficulty Highlighting**: Automatically detects `NORM`, `INT`, `ADV`, `EXP`, `MAS`, and `CLICK` mission difficulty tags and renders high-contrast badges across the live match bar, encounter detail dialogs, and HTML reports.
  - **Fast Search, Sort & Rich Exports**: Real-time `Ctrl+F` filtering (by nickname, `SteamID64`, map, difficulty, rating tier, or note), `Esc` clear, arbitrary column sorting, and exports to **interactive offline HTML reports**, **formatted Excel (`.xlsx`)** (preserving 17-digit `SteamID64` values as text with clickable profile links), and **UTF-8 BOM CSV**.
- **Authentic TF2 MvM Industrial Dual Theme, Self-Updater & Native Tray**:
  - **Dual Industrial Themes**: Switch between **Follow Windows**, **Dark (Mann Co. Foundry gunmetal terminal)**, and **Light (Mann Co. Archive field-duty docket)** with GPU-accelerated snapshot crossfade transitions, chamfered industrial panels, and tactile heavy-bevel controls shared across the desktop client and web admin console.
  - **Resilient Dual-Channel GitHub Releases Auto-Updater**: Supports silent startup checks, manual version-badge checks, skipped versions, and strict SHA-256 + PE header validation. Includes an automatic **rate-limit fallback (`403`/`429` web 302 redirect + `SHA256SUMS.txt`)**, **dead-proxy direct-connection fallback** (recovering automatically when stale Windows proxy settings or `HTTP_PROXY`/`HTTPS_PROXY` variables point to an offline local port), and atomic `.bak` self-replacement with automatic rollback on failure.
  - **Zero-WinForms Native Win32 System Tray**: Minimizes cleanly to the system tray on close, with optional silent startup on Windows login (off by default).
- **Self-Hostable Open-Source Cloud Rating Platform (`cloud-admin/`)**:
  - Ships with a standalone **.NET 9 ASP.NET Core + SQLite** web platform supporting **Steam OpenID 2.0 login and anti-abuse registration** (one `SteamID64` bound per account; newly registered accounts default to read-only sync tokens until granted a voting role by administrators).
  - Supports multi-role highest-weight voting (Creator / Operator / Admin / Reviewer), interactive weight-slider live previews, net-score tier calculation, strict unique-voter "Reliable Player" thresholds, automatic observation-window expiry, circuit-breaker protection, multi-select batch moderation, formula-injection-safe CSV/JSON exports, and transactional backup/override imports.
  - Full deployment guide (Windows / Linux / Caddy HTTPS): **[`docs/CLOUD_ADMIN_GUIDE.md`](docs/CLOUD_ADMIN_GUIDE.md)** *(Chinese)*.
- **Privacy-First & VAC-Safe Architecture**:
  - All local settings, ratings, and SQLite databases live exclusively under `%LOCALAPPDATA%\Tf2MvmTracker`. Local RCON passwords and optional cloud API tokens are encrypted at rest via **Windows DPAPI**.
  - Operates strictly through TF2's native console log and standard local RCON commands—**no process injection, no memory reading/writing, and no DLL hooks**, remaining 100% compatible with normal VAC-secured play.

---

## Quick Start

1. **Launch & Complete the Setup Wizard**
   - Run `Tf2MvmTracker.exe`. The wizard automatically detects your TF2 `tf` directory and currently signed-in Steam account (both can also be selected or overridden manually).
2. **Save Configuration to Generate the Managed Script**
   - Keep **"Enable Local RCON Auto-Capture"** checked (or uncheck it for hotkey-only mode) and click **Save**.
   - The app writes a randomized port, a 144-character random password, `ip 0.0.0.0`, `net_start`, and your capture hotkey to `tf/cfg/mvm_logger.cfg` without touching your existing `autoexec.cfg` (fully compatible with `mastercomfig`).
3. **Add One-Time Steam Launch Options**
   - In Steam, right-click **Team Fortress 2 → Properties → General → Launch Options**, append the short snippet generated by the wizard, and restart TF2:
     - Auto RCON + Hotkey mode: `-usercon -condebug -conclearlog +exec mvm_logger`
     - Hotkey-only mode: `-condebug -conclearlog +exec mvm_logger`
   - Any future changes to your hotkey, port, or RCON password update `mvm_logger.cfg` in place—no need to edit Steam Launch Options again.

---

## Match Qualification Rules & Troubleshooting

- **Local Data Location**: Configuration and SQLite data are stored in `%LOCALAPPDATA%\Tf2MvmTracker`. Persistence pauses automatically if your own SteamID64 cannot be determined.
- **Match Qualification Thresholds**:
  - Multi-wave missions with a known wave total must progress **strictly past half** (e.g., Wave 4 of a 6-wave mission).
  - Wave 666 (`w666`) and single-wave missions require **20 minutes** of in-match duration.
  - Missions with an unknown wave total require **5 minutes** of active play.
  - Completing a mission qualifies immediately. Once qualified, each human teammate encountered in that session is counted once.
- **Session Boundaries & Crash/Restart Resume**: Switching missions, maps, or servers—or disconnecting—before qualifying discards pending uncounted observations. Restarting the tracker and rejoining the same server and map within 20 minutes automatically resumes the latest open session.
- **Why `ip 0.0.0.0` in `mvm_logger.cfg`?**: Binding TF2's client socket to `ip 127.0.0.1` binds its outbound UDP socket to loopback and prevents connecting to external community servers. `mvm_logger.cfg` uses `ip 0.0.0.0` while relying on Windows Firewall's default inbound block, a 144-character random password, and Source Engine's built-in RCON brute-force ban. Never share your `tf/cfg/mvm_logger.cfg`.
- **Fixing RCON Authentication Failures**: Open the Setup Wizard and click **Save** to refresh `mvm_logger.cfg`, then restart TF2 or run `exec mvm_logger` in the game console. Prefer zero local listening ports? Uncheck RCON Auto-Capture to use hotkey-only mode.

---

## Building & Packaging from Source

Requirements: **Windows x64** and **.NET 9 SDK**.

```powershell
# Build & run desktop client unit tests (244 tests)
dotnet build Tf2MvmTracker.sln
dotnet test Tf2MvmTracker.sln

# Run self-hosted cloud-admin integration tests (56 tests)
dotnet test cloud-admin/Tf2MvmCloudAdmin.slnx

# Publish single-file Windows x64 executables
.\publish.bat
```

`publish.bat` produces two single-file builds sharing the same local configuration and SQLite database:

| Edition | Output Path | Approx. Size | Runtime Requirement |
| --- | --- | ---: | --- |
| **Lite (Recommended)** | `publish\win-x64-lite\Tf2MvmTracker.exe` | 2.99 MB | Fast startup & compact binary; requires [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0) |
| **Self-Contained** | `publish\win-x64\Tf2MvmTracker.exe` | 58.36 MB | Bundles compressed .NET 9 runtime; works out of the box |

> To publish into a custom directory, run `.\publish.bat <output-directory>`.

---

## Repository Structure

```text
src/Tf2MvmTracker/
├── Assets/                  # Multi-size app.ico and 128px emblem.png
├── Models/                  # Config, status snapshots, rosters, difficulty, ratings, and update models
├── Services/                # Session tracking, Source RCON, log watcher, SQLite, themes, VPK audio, alerts, cloud sync, self-updater, and exporters
├── Themes/                  # Dynamic Dark (Mann Co. Foundry) and Light (Mann Co. Archive) resource dictionaries
├── Views/                   # Setup wizard, teammate details, local/cloud rating dialogs, alert/cloud settings, and updater UI
├── App.xaml                 # Global styles, tier/difficulty badges, and industrial control templates
└── MainWindow.*             # Four-view roster, search/sort, rating workflows, risk alerts, and update orchestration
tests/Tf2MvmTracker.Tests/   # 244 offline xUnit tests (session rules, out-of-order status & multi-key identity, proxy fallback, theme contrast, updates, ratings, VPK, exports)
cloud-admin/                 # Self-hostable community tier web platform (.NET 9 ASP.NET Core + SQLite + 56 integration tests)
docs/CLOUD_ADMIN_GUIDE.md    # Self-hosting and administration guide (Windows / Linux / Caddy HTTPS)
```

---

## License

Released under the [MIT License](LICENSE).
