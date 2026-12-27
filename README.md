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

Version 1.31.10-1 runs Nginx as the `nginx` user
(uid 101, non-root). Inside the container it
listens on port 8080; the host port is 18195,
unchanged from 1.31.10.

## Licence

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

## Privacy policy

Privacy policy: this package runs a plain Nginx web server. It creates
no user accounts, sets no cookies and performs no analytics. The only
personal data it handles is the web server access log (client IP
address, requested URL, user agent, response status), which is written
to the container's standard output/error stream and retained under the
NAS Docker log settings; no data is sent to any third party. To delete
all data, uninstall the app and delete its data folder
(`data/html` and `data/conf.d` under the app data folder).

Retention period: the access log is retained under the NAS Docker log
settings; application data is retained only until the user deletes it
or uninstalls the app with data deletion. User rights: users can
access and delete all of their data at any time through the NAS file
manager. Deletion channel: uninstall the app and delete its data
folder in the NAS file manager. Third-party sharing: no data is shared
with third parties. Security measures: keep the NAS and this
application updated, protect the NAS account with a strong password,
and use the application on a trusted network. Privacy policy URL:
https://github.com/fe2131-art/tos-nginx#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API
calls and sends no data off the NAS by default. Nginx itself performs
no telemetry and no update checks. Only endpoints configured by the
user (for example a reverse proxy target in conf.d) would be
contacted, with DNS resolved through the container's resolver settings.

## Upgrade

Upgrade from 1.31.10: version 1.31.10-1 runs Nginx as the nginx
user (uid 101, non-root) and listens on port 8080 inside the
container (host port 18195 is unchanged). On upgrade, the packaged
default.conf is migrated automatically from listen 80 to listen
8080. Configuration files you edited yourself are left untouched;
if one of them still listens on port 80, the app logs the file name
and the required change instead of starting.
