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
