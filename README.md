# stump for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for stump 0.1.14,
packaged unmodified from the official upstream Docker image.
Official site: https://stumpapp.dev
Help / documentation: https://github.com/stumpapp/stump
Publisher: fe2131-art

## Package contents

The submitted package (`stump-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `stump-fe2131art.lang`, `stump-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package makes no third-party API calls and sends no data off the NAS. Stump has optional metadata fetching from Hardcover, Open Library, AniList and ComicVine, and optional OIDC sign-in with an external identity provider; both are off by default and only contact the named service if the administrator configures them. No analytics or telemetry. Root-start exemption: the container starts as root only so the upstream entrypoint can chown /app, /config and /data to PUID/PGID 1000:1000 and the wrapper can create the initial administrator on first start; the entrypoint then drops to uid/gid 1000:1000 via su before execing the server, so the server itself never runs as root. Root only affects file ownership inside the mounted folders

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package makes no third-party API calls and sends no data off the NAS. Stump has optional metadata fetching from Hardcover, Open Library, AniList and ComicVine, and optional OIDC sign-in with an external identity provider; both are off by default and only contact the named service if the administrator configures them. No analytics or telemetry.
