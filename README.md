# Docker Registry for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Docker Registry](https://github.com/distribution/distribution)
— a private container image registry for pushing and pulling
your own Docker/OCI images — for TerraMaster NAS devices
running TOS 7.0+.

Single container, no external database. Packaged from the
official Docker Registry container image, `registry:3.1.3`.
Pushed images are stored in the TOS data folder.

## License

Docker Registry is licensed under the **Apache License 2.0**;
see `upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

There is no web interface and no login: the port serves the
registry HTTP API, and anyone who can reach it can push and
pull images. It serves plain HTTP, so Docker clients must be
configured to trust this registry as an insecure (HTTP)
registry. Use it only on a trusted LAN and never expose it to
the internet. Image deletion through the API is disabled in
this package. Back the data folder up with the rest of the
NAS data.

Only the registry API port is published (18141 → 5000).

## Package contents

The submitted package (`container-registry-fe2131art.tar.gz`,
attached to this repository's Releases) follows the TOS 7
Application Development Guide: `config.ini`,
`container-registry-fe2131art.lang`,
`container-registry-fe2131art.svg` and `docker-compose.yml` at
the archive root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- Docker Registry project:
  https://github.com/distribution/distribution

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-docker-registry#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
