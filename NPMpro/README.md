## Description

This example shows you [NPMpro](https://github.com/TheBlackBush/NPMpro), a hardened fork of nginx-proxy-manager with the CrowdSec bouncer built in.

This example contains multiple containers:
* npmpro : The NPMpro container, writing its nginx logs to `/opt/npmpro/nginx/logs`
* crowdsec : Reads the NPMpro logs from the mounted folder (collection `TheBlackBush/npmpro`) and runs AppSec for the NPMpro bouncer

You also need to create an API key for the bouncer in CrowdSec and hand it to NPMpro:

```bash
sed -i 's|"TZ=.*"|"TZ=<your-timezone>"|g' compose.yaml # set your time zone here, for example Europe/Berlin
docker compose up -d
docker exec crowdsec cscli hub update && docker exec crowdsec cscli hub upgrade # make sure the latest parser versions are installed
echo "CROWDSEC_API_KEY=$(docker exec crowdsec cscli bouncers add npmpro -o raw)" > .env # creates the bouncer key
docker compose up -d # recreates NPMpro with the key
docker restart crowdsec # reads the log files NPMpro has created meanwhile
```

Keep `.env` out of version control: it holds the API key.

Check that it works: `docker exec crowdsec cscli metrics` should show the access log lines as parsed, `docker exec crowdsec cscli bouncers list` should list `npmpro`, and a request to `/.env` on one of your proxy hosts should be answered with 403. The NPMpro web UI shows the active bans under Monitoring, CrowdSec. More details: https://github.com/TheBlackBush/NPMpro/wiki/CrowdSec-Install

### Better for a lasting setup: the web UI

The `CROWDSEC_*` variables make this example work without a click, but they lock their fields in the NPMpro web UI. Managing the connection there is the better way: **Settings**, **CrowdSec** tests the connection before it saves, applies changes without a restart, and holds all other bouncer settings. To switch:

1. Remove the comment and the four `CROWDSEC_*` lines from `compose.yaml` and delete `.env`. Note the API key first.
2. Run `docker compose up -d` to recreate the container.
3. Enter LAPI URL, API key and AppSec URL under **Settings**, **CrowdSec**, turn on **Enable the bouncer**, click **Test connection** and save.

The parser also reads `tls.log`. NPMpro writes it once **TLS handshake log** is on under **Settings**, **Logs & monitoring**; restart CrowdSec once after that. Until then CrowdSec logs `No matching files` for it.

**Prerequisites:** [Docker](https://docs.docker.com/engine/install) / [Docker Compose](https://docs.docker.com/compose/install)
