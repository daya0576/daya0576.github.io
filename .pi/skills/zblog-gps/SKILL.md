---
name: zblog-gps
description: Check zblog media for GPS before publishing or clean location metadata.
---

Check `git config --get core.hooksPath` and `test -x .githooks/pre-push`. The hook requires Python 3 and ExifTool (`brew install exiftool` on macOS). It checks the destination tree and outgoing history, not staged or untracked files. For a manual deploy from a clean checkout, run `printf 'HEAD %s refs/heads/main %s\n' "$(git rev-parse HEAD)" "$(git rev-parse HEAD)" | .githooks/pre-push` and deploy only that exact commit. Never upload a stale `public/` directory.

- Back up originals outside the repo in private storage. For photos use `exiftool -overwrite_original -GPS:all= '-XMP-exif:GPS*=' FILE` on a copy. Check `-ImageDataHash` before and after; preserve orientation and color profiles. Avoid publishing `_original` files under `static/`.
- Re-scan with `exiftool -ee -a -G1 -s '-GPS*' '-*Latitude*' '-*Longitude*' FILE` privately; never log coordinates. PNG can carry both EXIF and XMP; wildcard deletion may leave unknown XMP GPS reference fields. Inspect remaining tag names, remove only those XML elements in a copy of the XMP packet and recheck. Do not assume GPS is gone just because a write succeeded.
- Hugo serves unreferenced static media too. Verify deployed bytes against cleaned files at the original URLs. For historical cleanup, inventory all branches by blob, including deleted media. Use an isolated clone and verified backup, verify rewritten trees and scan reachable media again. Get explicit approval before any force push. Old PR refs, forks, caches and other clones need separate handling.
