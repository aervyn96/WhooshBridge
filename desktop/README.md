# Desktop development

User documentation: [English](../README.md) · [Français](../README.fr.md).

## Architecture

`native/swift/` → private JSON-lines pipes → `whoosh-engine` → worker thread → MyWhoosh web helper / FIT editor / Garmin sidecar.

- `native/swift/`: native SwiftUI interface, navigation, accounts, destination, transfer receipts, consent and Sparkle integration. Targets macOS 14+ and follows system light/dark appearance.
- `src/bin/whoosh-engine.rs`, `src/lib.rs`: private engine protocol. Only activity IDs cross back from the UI; FIT download references stay in the engine. MFA and cancellation remain responsive during work. No credentials in arguments or protocol logs.
- `main.rs`, `design.rs`: retained egui reference, not packaged as the main app.
- `worker.rs`: shared workflow, independent of the rendering framework.
- `i18n.rs`, `locales/en.json`: render-time translations. French is the source
  language. Initial language follows macOS; a menu override is saved in local preferences.
  Activity names, email addresses and numeric identifiers are not translated.
- `mywhoosh.rs`, `web_session.rs`, `bin/whoosh-web-login.rs`: official-site WebKit
  sign-in, persistent website session, activity listing and downloads. Website
  UI/consent language remains controlled by MyWhoosh.
- `garmin.rs`, `bridge/garmin_bridge.py`: JSON-lines subprocess protocol using
  garminconnect/garth. Credentials and tokens travel through private pipes,
  never process arguments. Uploaded/duplicate/received are distinct outcomes.
- `session_store.rs`: macOS Keychain service `com.mywhooshbridge.sessions`;
  `garmin` and `mywhoosh.credentials` accounts. Recorder/language preferences use
  `~/Library/Application Support/Whoosh Bridge/preferences.json` (atomic writes,
  mode 0600). The legacy `garmin.device_preferences` item is read once for migration
  and retained; a denied migration never overwrites existing preferences.
  Startup reads run on the worker, not the UI thread. MyWhoosh credentials are
  loaded only after its website session requires authentication.
- `fit.rs`, `fit_summary.rs`, `fit_identity.rs`: binary FIT parsing, validation,
  conservative summary repair and recorder identity normalization.
- `devices.rs`: Edge catalogue and declared firmware; source links and audited
  identifiers are in `tests/device_catalog_audit.json`.

The app requires macOS 14+ for the persistent WebKit store. The UI is SwiftUI, the engine is Rust:
the Garmin sidecar is Python, bundled in release apps. The historical Python CLI is no longer included.

## FIT behavior

The original file's CRC, size and activity file type are checked before edits.
Measurements, unknown/developer data and accessory identities are preserved.
For MyWhoosh files, missing/invalid/zero session averages are repaired from valid
record samples (zero power/cadence retained, zero heart rate excluded). Multiple
sessions use their own time windows. Virtual record temperatures become FIT's
invalid temperature value. Unusual compressed session summaries are not rewritten.

`file_id`, recorder `device_info` (index 0), and identifiers in `training_file`
use the selected manufacturer/product/Unit ID. A MyWhoosh device_info without an
index is also recognized. Names/descriptors and declared software are consistent;
missing fields are inserted, shared local definitions are restored, and stale
hardware revisions are invalidated. Nonzero accessory indices remain unchanged.
`device_info.software_version` uses scale 100; `file_creator.software_version`
contains the raw release integer. Header and file CRCs are regenerated.

After Garmin confirms an upload with an activity ID, the MyWhoosh ride name is
applied to that activity with a separate Garmin Connect rename request. When
Garmin returns only a receipt, Whoosh Bridge watches recent activities for a
newly listed ride matching the MyWhoosh start time, then applies the title to
that new activity. Existing and duplicate activities are never renamed. A
rename failure keeps the confirmed import and reports a title warning; if the
new activity cannot be matched, the receipt remains unconfirmed.

This does not calculate or fabricate Training Effect, VO₂max or training load.
Real Garmin physiological processing must be verified independently of local tests.

## Build

Run the commands below from the repository root. Build prerequisites are listed
in the [main README](../README.md#requirements).

```bash
WHOOSH_PYTHON="$(command -v python3.12)" bash desktop/scripts/build-macos.sh
```

The app is produced at `desktop/target/macos/Whoosh Bridge.app` for the local
architecture. The script uses Cargo.lock, bundles a Python sidecar, includes the
icon and dependency notices, and ad-hoc signs the bundle. Developer ID signing
and notarization are not configured.

To regenerate the icon on macOS:

```bash
swift desktop/scripts/generate-icon.swift
```

The script writes `desktop/assets/icon.svg`, `desktop/assets/icon.png`, and
`desktop/assets/WhooshBridge.icns`.
The editable paths are original project artwork. The system font is loaded from
macOS at runtime; no Apple font is copied into the bundle or repository.

## Offline checks

Install `desktop/requirements-test.txt` in the root `venv`, Node.js (CI uses 22),
and the Rust `rustfmt` and `clippy` components first. `bash scripts/check.sh` runs
all checks below.

```bash
cargo fmt --manifest-path desktop/Cargo.toml --check
cargo test --manifest-path desktop/Cargo.toml --locked
cargo clippy --manifest-path desktop/Cargo.toml --locked --all-targets -- -D warnings
venv/bin/python -m unittest discover -s desktop/tests -v
# Requires desktop/requirements-test.txt and built Rust dependencies:
venv/bin/python desktop/tests/check_fit_identity.py
node --test desktop/tests/*.test.cjs
```

Independent FIT checks decode 26 synthetic exports (13 Edge models, both byte
orders) with fit-tool and compare identities, versions, samples, accessories and
CRCs. Account/network operations are mocked or avoided in these tests.

Synthetic SwiftUI previews (separate app; no account restoration, telemetry or transfers):

```bash
bash desktop/scripts/preview-swiftui.sh
open "desktop/target/preview/Whoosh Bridge Preview.app"
```

For alternate states, run the preview executable with `WHOOSH_UI_PREVIEW=empty|rides|confirm|error|mfa|consent|loading`
and `WHOOSH_UI_LANGUAGE=en|fr`. Preview environment variables are ignored by release builds.
`bash desktop/scripts/test-swiftui.sh` verifies the native model against synthetic engine events.
`bash desktop/scripts/build-swiftui.sh` compiles just the UI using the installed macOS SDK.
The packaging script compiles the release SwiftUI executable and includes `whoosh-engine`
and `whoosh-web-login` beside it. The egui reference remains available through
`cargo run --manifest-path desktop/Cargo.toml --bin whoosh-bridge`.

The main window cannot close or quit during an operation. Stop requests allow an
already-started upload to settle. Receipt history lasts for the current app session;
refreshing the ride list does not erase ambiguous receipts. There are no automatic
upload retries. Transfer confirmation includes the selected recorder and Unit ID.

## Diagnostics and storage

Logs: `~/Library/Logs/Whoosh Bridge/connection.log`. Only fixed operation categories
and validated HTTP statuses are logged, not raw service responses or secrets.
Keychain write failures are shown without turning an already-confirmed upload
into an apparent failure. Identical Garmin tokens are not rewritten; a failed
save is not repeatedly retried during that session. Transient network errors preserve sessions.

Unit IDs are saved after 800 ms without typing, on focus loss, before transfer and
on normal exit. Clearing the field removes that model's saved ID. A Keychain read
failure during migration prevents overwriting preferences. Account logout preserves device preferences.

Never add real FIT files, logs, cookies, token stores, `.env`, Keychain dumps or
account screenshots to the repository. Use synthetic fixtures and preview mode.

## PostHog installation counts

`src/telemetry.rs` uses the existing reqwest dependency and the public EU project
ingestion token; no SDK or private API credential is bundled. A startup modal asks for consent until `telemetry_decision` is recorded as true
or false in device preferences. No telemetry runs before acceptance. The menu
can change either choice. Legacy `telemetry_enabled: true` is treated as accepted;
legacy false or absent values prompt once because they did not distinguish a
refusal from the default. Persistence failures keep the prompt open. Preview
mode never starts telemetry. A dedicated thread checks once per minute, including
across UTC midnight. The private atomic telemetry file stores a random 128-bit
installation ID and last attempted UTC day. A failed request is not retried that
day; invalid local state disables sending without overwriting it. Requests have
a five-second timeout and do not follow redirects. No service responses are logged.

In PostHog EU, create a Trends insight for `app_active`, aggregation **Unique users**,
date range **Last 30 days**, display **Number**, and save it as **Active installations
— 30 days**. Count unique identifiers across the entire period, not the sum of daily
unique counts. A second daily line chart can show the trend; `app_version` provides
a version breakdown. Under Project settings, keep IP data capture disabled.
The public ingestion token can send events but cannot create dashboards or read
results; these require a signed-in PostHog session or a separately authorized API.

Only consenting installations of this build or later can appear. Offline use,
failed requests, and opt-outs reduce counts; deleting the local telemetry file
creates a new identity. HTTP acceptance alone is not proof of dashboard ingestion.
