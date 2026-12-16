# server-stack

[![Build Status](https://circleci.com/gh/pedbarbosa/server-stack.svg?style=shield)](https://app.circleci.com/pipelines/github/pedbarbosa/server-stack)

## Service list

This Docker Compose stack uses the following web services:

- [BGG](https://hub.docker.com/r/pedbarbosa/bgg) - BoardGameGeek collection page
- [HomeAssistant](https://hub.docker.com/r/homeassistant/home-assistant) - home automation
- [Immich](https://ghcr.io/immich-app/immich-server) - photo archive
- [Jellyfin](https://hub.docker.com/r/linuxserver/jellyfin) - private media streaming
- [Lidarr](https://hub.docker.com/r/linuxserver/lidarr) - music management
- [ProjectSend](https://hub.docker.com/r/linuxserver/projectsend) - private file sharing
- [qBittorrent](https://hub.docker.com/r/linuxserver/qbittorrent) - torrent handling (backed by a [gluetun](https://hub.docker.com/r/qmcgaw/gluetun) VPN client)
- [Radarr](https://hub.docker.com/r/linuxserver/radarr) - movie management
- [Seerr](https://ghcr.io/seerr-team/seerr) - Movie and TV show request handling
- [Sonarr](https://hub.docker.com/r/linuxserver/sonarr) - TV shows management
- [Syncthing](https://hub.docker.com/r/linuxserver/syncthing) - backups for portable devices
- [Vaultwarden](https://hub.docker.com/r/vaultwarden/server) - password management

as well as the following support services:

- [Caddy](https://hub.docker.com/r/pedbarbosa/caddy) - web proxy and SSL certificate handler
- [Cloudflared](https://hub.docker.com/r/cloudflare/cloudflared) - secure tunnel to Cloudflare
- [Collectd Graph Panel](https://hub.docker.com/r/pedbarbosa/cgp) - collectd statistics viewer
- [DDclient](https://hub.docker.com/r/linuxserver/ddclient) - dynamic DNS updates
- [Grafana](https://hub.docker.com/r/grafana/grafana) - metrics and logs dashboards
- [KODI](https://hub.docker.com/r/matthuisman/kodi-headless) - headless KODI server
- [LibreSpeed](https://lscr.io/linuxserver/librespeed) - private speed testing
- [MariaDB](https://hub.docker.com/r/linuxserver/mariadb) - SQL server for HomeAssistant, Kodi and ProjectSend
- [Mosquitto](https://hub.docker.com/_/eclipse-mosquitto) - MQTT server
- [Postfix](https://hub.docker.com/r/pedbarbosa/postfix) - mail server
- [Prowlarr](https://hub.docker.com/r/linuxserver/prowlarr) - index manager for "arr" apps
- [qBittorrent age tagger](https://hub.docker.com/r/pedbarbosa/qbittorrent-age-tagger) - tags torrents older than 15 days
- [Sungather](https://hub.docker.com/r/pedbarbosa/sungather) - solar panel inverter metrics
- [Unpackerr](https://hub.docker.com/r/golift/unpackerr) - extracts archived downloads for Radarr and Sonarr
- [VictoriaLogs](https://hub.docker.com/r/victoriametrics/victoria-logs) - log storage for Grafana
- [VictoriaMetrics](https://hub.docker.com/r/victoriametrics/victoria-metrics) - metrics storage for Grafana
- [Zigbee2MQTT](https://hub.docker.com/r/koenkk/zigbee2mqtt) - Zigbee to MQTT bridge

## Usage

To use the stack, make sure to create a .env file, and populate it with the required variables:

```
cp .env_example .env
vim .env
```

If you're running the `networking` profile, also set up Caddy's and DDclient's config files, which are gitignored since they hold your real domain/credentials:

```
cp config/Caddyfile_example config/Caddyfile
vim config/Caddyfile

cp config/ddclient.conf_example config/ddclient.conf
vim config/ddclient.conf
```

### Start all services

```bash
docker compose --profile all up -d
```

### Start specific service groups using profiles

```bash
# Media services only
docker compose --profile media up -d

# Home automation stack
docker compose --profile home-automation up -d

# Networking services
docker compose --profile networking up -d

# Multiple profiles
docker compose --profile media --profile monitoring up -d
```

### Available Profiles

- `home-automation` - IoT and smart home services
- `immich` - Photo management with AI features
- `media` - Media management and streaming
- `monitoring` - Health and performance monitoring
- `networking` - VPN, proxy, SSL, dynamic DNS, and mail services
- `utilities` - Database and utility services

### Home Assistant: custom Tuya Local profiles

[Tuya Local](https://github.com/make-all/tuya-local) controls Tuya devices
over the LAN, using a profile per device model. For a device none of its
built-in profiles match, `config/tuya_local/` holds a custom one, and the
`homeassistant` service mounts it read-only into Tuya Local's `devices`
folder:

- `kogan_smarterhome_airpurifier.yaml`: Kogan SmarterHome 5-stage air purifier

Notes:

- **Install Tuya Local first** (from HACS/Marketplace). Otherwise Docker
  creates the `custom_components/tuya_local/devices/` path itself, which
  leaves Home Assistant a broken `tuya_local` folder.
- **After changing a profile, recreate the container**
  (`docker compose up -d homeassistant`): a file mount keeps pointing at the
  old file once `git pull` replaces it.
- **Updating Tuya Local logs "Could not create backup"**, because HACS can't
  delete the mounted file when it clears the integration's folder. The
  update itself still installs, and the profile stays in place.

## Tools

### Container security patcher

To update all containers' packages to their latest versions, run the script below. Please note that ALL containers running on the server will have their packages upgraded!

```
./patch_containers
```

To run it periodically, run the following to add it to your crontab:

```
crontab -l | { cat; echo -e "# Container patcher\n0 5 * * * $pwd/patch_containers"; } | crontab -
```

### Network devices certificate update

Check if your network devices need a certificate update by running:

```
./update_certs -v
```

It copies Caddy's certificate to each device in `NETWORK_DEVICES` whose certificate differs, and restarts its `uhttpd`. If a `slack-notify` command is installed (it posts its standard input to Slack), it reports updated certificates and failures there, and stays silent when everything is current. With `-v` it also prints each device's status and always sends a summary, which makes it a quick check that Slack messages get through.

To run it periodically, run the following to add it to your crontab:

```
crontab -l | { cat; echo -e "# Certificate checker\n0 6 * * * $pwd/update_certs"; } | crontab -
```

### Kodi: scan in files the library missed

Kodi sometimes leaves a new episode out of its library for good: when its
scraper's episode guide doesn't list the episode yet, Kodi still saves the
show's folder hash, so later library updates skip the show. To find files
under Kodi's sources that its database is missing, and make Kodi scan them in,
run:

```
./kodi_rescan_missing -v
```

It clears the saved hash of each folder holding a missing file and starts one
library update, after waiting for any running scan to finish (Kodi stops a
running scan, rather than queueing, when asked to scan during one). It skips
files changed in the last 30 minutes, which are left to the scan Sonarr and
Radarr start after an import. It also ignores files that scrapers often have
no details for:
- **Extras folders:** anything in an `Extras` folder below a show's or movie's
  own folder. A show called "Extras" is still checked.
- **TV specials:** season 0 or episode 0, judged from the file name (`S00E01`,
  `0x01`, `S03E00`, `13x00`) or the folder (`Season 0`, `Season 00`,
  `Specials`).

`-n` lists the missing files without changing anything.

If `slack-notify` is installed it reports the files that were added, and, once
each, files still missing after 24 hours (usually a name the scraper can't
match). It needs `docker` access to the `mariadb` container, and Kodi's web
server (see `KODI_*` in `.env_example`; the login defaults to `kodi`/`kodi`).

It maps Kodi's source paths to `VIDEO_PATH` by replacing `KODI_VIDEO_PATH`,
the path Kodi uses for that folder. It defaults to `/media`, where the `kodi`
container mounts it. If Kodi's sources are a network share instead (say
`smb://server/video/TV/`), set `KODI_VIDEO_PATH=smb://server/video`.

To run it periodically, run the following to add it to your crontab:

```
crontab -l | { cat; echo -e "# Kodi library check\n15 * * * * $pwd/kodi_rescan_missing"; } | crontab -
```

### Jellyfin with nvenc transcoding

To use nvenc transcoding in Jellyfin, on an Ubuntu host run the following:

Set up the libnvidia-container repository:

```
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

Install the Nvidia container toolkit and configure it:

```
sudo apt update
sudo apt install nvidia-container-toolkit nvidia-driver-580

sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

If not available or not required, remove the 'deploy' block from the 'jellyfin' container
