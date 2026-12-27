# Le cahier — update files

This public repository holds only the files the sideload app uses for in-app updates:

- `cahier-sideload.apk` — signed release APK for phones (sideload).
- `version.json` — update manifest (version, versionCode, notes, size, hash, certSha256).

Files are published by the private source repository's `Release` workflow on each `vX.Y.Z` tag.
The source code is not in this repository.
