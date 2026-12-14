# cloudcmd for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for cloudcmd 19.25.3,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/coderaiser/cloudcmd
Help / documentation: https://cloudcmd.io/
Source repository: https://github.com/fe2131-art/tos-cloudcmd
Publisher: fe2131-art

## Package contents

The submitted package (`cloudcmd-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `cloudcmd-fe2131art.lang`, `cloudcmd-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-cloudcmd#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-cloudcmd (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no automatic external calls except a startup version check against the npm registry (registry.npmjs.org, package name only, no personal data or telemetry; a failed check is ignored). The file manager, editor and console run entirely on this NAS. Dropbox, import and export integrations are off by default and are only contacted if you configure them yourself. Sign in as admin with the password generated on first start into .password in the app data folder (mode 600, never printed to the log); there is no default password. The in-app terminal is off in this package because its binary lives under /root and cannot run as the non-root app user. The connection is plain HTTP, so keep port 18710 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Cloud Commander project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no automatic external calls except a startup version check against the npm registry (registry.npmjs.org, package name only, no personal data or telemetry; a failed check is ignored). The file manager, editor and console run entirely on this NAS. Dropbox, import and export integrations are off by default and are only contacted if you configure them yourself. Sign in as admin with the password generated on first start into .password in the app data folder (mode 600, never printed to the log); there is no default password. The in-app terminal is off in this package because its binary lives under /root and cannot run as the non-root app user. The connection is plain HTTP, so keep port 18710 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Cloud Commander project.
