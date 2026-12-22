# Known-good checkpoint — TCP / NMEA 0183 / port 10110

**Checkpoint date:** 2026-12-22  
**Status:** User-confirmed working connection with MaxSea TimeZero.

## Restore this exact working code

Use the branch:

`stable/tcp-10110-working-2026-12-22`

The branch points to tested app commit:

`d9275b3ed13a49e5b13bc71560ce29e9997ad131`

Do not delete or rewrite this branch when experimenting on `main`. Create future changes on `main` or another branch, and keep this branch as the known-good rollback point.

## Working connection settings

- Phone app: GPS FOR TimeZero — TCP build.
- Link: phone and Windows PC connected to the same Wi-Fi network / phone hotspot.
- Transport: TCP.
- Protocol: NMEA 0183.
- Port: **10110** on both the phone app and MaxSea.
- Phone IP: use the live IP displayed by the app; it can change when the hotspot/network changes.
- MaxSea: TimeZero 4.0.2, Connection Wizard, Distant IP Address = phone IP, Distant IP Port = 10110.

Start the phone app's TCP/NMEA sharing first, then connect from MaxSea. A successful TCP handshake alone is not enough: confirm that NMEA sentences are arriving and that MaxSea recognizes GPS data.

## Verified GitHub build

- Workflow run: [Build GPS FOR Time Zero APK — run 20](https://github.com/korimazigh-lab/GPS-FOR-Time-Zero-TCP/actions/runs/51157083500)
- Run result: success.
- APK artifact: `GPS-FOR-Time-Zero-TCP-debug-APK`.
- Artifact ID: `17590115849`.
- Artifact archive contains `app-debug.apk`.
- GitHub Actions artifact retention ends **2027-01-21 20:06 UTC**. Download and keep a local copy of the APK; the stable source branch does not expire with the artifact.

## Important

- The APK was confirmed working by the user on the real phone / MaxSea setup. This is stronger than a build-only check, but it is not a guarantee for different phones, networks, or MaxSea configurations.
- The phone IP is dynamic. Do not hard-code the example address from a previous session.
- Keep the original UDP source archive separately as a backup.
- This checkpoint is a debug APK/source snapshot, not a Play Store release.


## Floot source audit (2026-12-22)

A static scan of the packaged source archive completed successfully.

- No `.env` files were found in the archive.
- The scan found no high-confidence credential patterns (for example, GitHub tokens, bearer credentials, private-key blocks, or JWT-like strings).
- The scan found no credential-like assignments using its conservative, anchored assignment check. This is not a guarantee that every possible secret format is absent.
- Floot-related scaffolding remains, including the `app.floot...` Android application namespace, Floot-generated link-router / system-bar classes, the `floot-push-sw.js` file, build flags and a `FlootDevAccess` Capacitor config entry referencing a `sandbox.floot.app` origin.

These findings identify builder/platform residue, not proof that an AI model is running inside the app or that the phone is actively sending data to Floot. The `FlootDevAccess` entry deserves a separate runtime check before preparing a public/release build.

**Do not delete these files from the known-good branch.** Some generated classes, manifest entries, service workers or build settings may still be referenced by the app. Audit and remove candidates on a separate branch, then rebuild and retest GPS sharing before merging.

Audit workflow run: [run 20? audit run](https://github.com/korimazigh-lab/GPS-FOR-Time-Zero-TCP/actions/runs/51161358213).  
Audit report artifact ID: `17591241814` (temporary GitHub Actions artifact; expires 2027-01-21 20:25 UTC).


## Standalone build without Floot runtime (2026-12-22)

A separate cleanup branch now contains the source snapshot with Floot runtime integrations removed:

- Branch: `cleanup/remove-floot`
- Branch tip after source archive commit: `7fee797dcfbe9b9581b31e9f4599059585eee07c`
- Android application ID: `com.gpsfortimezero.app`
- User-facing app name remains: `GPS FOR Time Zero`
- TCP/NMEA default: `10110`
- Build workflow: [standalone cleanup run](https://github.com/korimazigh-lab/GPS-FOR-Time-Zero-TCP/actions/runs/51167104358)
- Artifact: `GPS-FOR-Time-Zero-STANDALONE-debug-APK`, ID `17592889609`, expires **2027-01-21 20:54 UTC**.

The standalone APK build succeeded. A post-build static scan checked 37 HTML/JavaScript/JSON/XML runtime files and found no remaining Floot strings; the NMEA bundles still contain port 10110, the corrected TCP-port binding and 1-second GPS update configuration.

**Testing note:** This standalone APK has passed source checks and Android debug compilation, but it has not yet been confirmed by the user on the real phone with MaxSea. Keep the previously user-confirmed stable branch unchanged until the standalone APK is installed and the TCP/NMEA link is verified again.
