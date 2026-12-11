# Station Dispatch Display releases

Built programs for the Station Dispatch Display. The source is kept elsewhere.

## Tablet app

`update.json` tells the tablet app which version to install. Each tablet checks it once a day (and from
Settings, Updates, "Check for updates now").

- **stable**: what every tablet installs. Version 2.1.8 since 12/11/2026.
- **test**: test versions, only for tablets set to the Test update channel.
- **wifiLock**: the Wi-Fi network the tablets stay on (version 2.1.8 and later). A tablet takes it unless the name was
  typed or cleared by hand in its Settings. Only the network name is here, never its password.

A tablet installs a version only when:

- its file matches the SHA-256 listed in `update.json`;
- it is signed with the same key as the app already on the tablet;
- it is newer than the version already on the tablet;
- no call card is up.

The APK files are attached to the releases on this page.

## Windows setups

`update.json` also tells the Windows programs (the Station Dispatch Display, the Station Dispatch Call Alert and the
CAD collector) which version to install. Each PC checks once a day at its check hour (config.ini `[updates]`).

- **stable**: what every PC installs.
- **test**: only PCs set to the test channel see it, a few days before the others.

A PC installs a version only when the setup file matches the SHA-256 listed in `update.json`, the version is newer
than its own, and no call card is up. The update replaces program files only; settings, the logo and the CAD password
are kept. The setups are attached to the `windows-<version>` releases on this page.
