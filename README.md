# docker-registry for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for docker-registry 3.1.3-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/distribution/distribution
Help / documentation: https://github.com/distribution/distribution
Source repository: https://github.com/fe2131-art/tos-docker-registry
Publisher: fe2131-art

## Package contents

The submitted package (`container-registry-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `container-registry-fe2131art.lang`, `container-registry-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-docker-registry#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-docker-registry (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no automatic external calls and sends no telemetry; images are pushed and pulled only by your own clients. Pull-through caching to a remote registry and webhook notifications are off by default and are used only if you configure them.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no automatic external calls and sends no telemetry; images are pushed and pulled only by your own clients. Pull-through caching to a remote registry and webhook notifications are off by default and are used only if you configure them.
