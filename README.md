# Station Dispatch Display releases

Built programs for the Station Dispatch Display. The source is kept elsewhere.

## Tablet app

`update.json` tells the tablet app which version to install. Each tablet checks it once a day (and from
Settings, Updates, "Check for updates now").

- **stable**: what every tablet installs. Version 2.1.4 since 12/10/2026.
- **test**: test versions, only for tablets set to the Test update channel.

A tablet installs a version only when:

- its file matches the SHA-256 listed in `update.json`;
- it is signed with the same key as the app already on the tablet;
- it is newer than the version already on the tablet;
- no call card is up.

The APK files are attached to the releases on this page.
