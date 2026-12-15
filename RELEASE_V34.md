# V3.4 beta — release notes
Based on V3.3 ZIP. Existing sample database and favorites retained. New session photo database.
Implemented: drag existing pose joints; shoulder/hip and limb adaptation (single person); approximate face ROI lighting; sensor level line; custom queue up to 20 built-in poses; persistent session photos; burst ranking with recent optional pose/eye data; center crop, rotate, brightness, saturation; JSON sample/favorite merge backup; partial English toggle; adaptive inference interval; stop sensors and delete saved data.
Not delivered: 200 licensed reference photographs (no verified source assets); full localization; session backup; atomic restore; exact per-shot eye/pose inference; arbitrary crop; native device testing. Existing 137 schematic variants remain. Do not market as production ready.
Backup is plaintext, contains personal images; keep private. Restore skips existing IDs; interruption can leave partial import. Deleting saved data does not remove downloaded photos or revoke browser permissions.
## Beta checklist (not executed on devices)
Android Chrome and iOS Safari HTTPS: permission grant/deny, front/rear switch, background/foreground, capture orientation, pose alignment, sensor permission and landscape rotation, face ROI, burst, queue completion, session persistence after reload, backup roundtrip, quota errors, offline reload, language coverage, battery/thermal behavior. Record OS/device/browser and expected vs actual. Test with consented subjects only.
## Tests
node tests/pose-test.mjs; node tests/intelligent-test.mjs; node tests/upgrade-test.mjs. Static syntax and HTML ID checks. No browser integration tests performed.
