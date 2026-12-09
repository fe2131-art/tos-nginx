# Nginx for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Nginx](https://github.com/nginx/nginx) — a fast web
server — for TerraMaster NAS devices running TOS 7.0+.

Single container serving a static website from the
`html` folder in the app data folder; a sample page
is created on first start. Server configuration in
the `conf.d` folder can be edited by advanced users
(for example to add a reverse proxy); restart the
app after editing. There is no login and the
protocol is plain HTTP, so anyone on the network
can view the site. Packaged from the official
Docker Hub image, `nginx:1.31.10-alpine`
(amd64 + arm64). No external database is needed.

## License

Nginx is released under the **BSD-2-Clause**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: use it only on a trusted LAN and never
expose it to the internet. The first download is
about 29 MB.

## Package contents

The submitted package (`nginx-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `nginx-fe2131art.lang` and
`nginx-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
