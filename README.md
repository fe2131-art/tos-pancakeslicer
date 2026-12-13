# pancakeslicer for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pancakeslicer 0.5.14,
packaged unmodified from the official upstream Docker image.
Official site: https://pancake.cooking/
Help / documentation: https://github.com/ZimengXiong/PancakeSlicer
Source repository: https://github.com/fe2131-art/tos-pancakeslicer
Publisher: fe2131-art

## Package contents

The submitted package (`pancakeslicer-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pancakeslicer-fe2131art.lang`, `pancakeslicer-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-pancakeslicer#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-only licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-pancakeslicer (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and the update check is disabled (empty ORCA_WEB_RELEASE_FEED), and printer network access is off (ORCA_WEB_PRINTER_NETWORK=off), so the server makes no outgoing requests of its own and works offline on your LAN. The only network traffic is the browser you connect to port 19056 yourself, links you choose to open from the page, and a model file fetched from a URL only when you explicitly use import-from-URL. Sign-in is one shared access token generated on first start into data/access-token.txt (mode 600, never logged); keep port 19056 on a trusted LAN only and never expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0-only
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and the update check is disabled (empty ORCA_WEB_RELEASE_FEED), and printer network access is off (ORCA_WEB_PRINTER_NETWORK=off), so the server makes no outgoing requests of its own and works offline on your LAN. The only network traffic is the browser you connect to port 19056 yourself, links you choose to open from the page, and a model file fetched from a URL only when you explicitly use import-from-URL. Sign-in is one shared access token generated on first start into data/access-token.txt (mode 600, never logged); keep port 19056 on a trusted LAN only and never expose it directly to the internet.
