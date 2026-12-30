# aerionic-agent

Aerionic's site agent. It runs on each site's server, next to the cameras, and connects that site to the Aerionic app
([aerionic](https://github.com/muscaa/aerionic)). It only ever connects out, so a site needs no open ports for it.

What it does:

- fetches the site's cameras and settings from the app, and hears about changes straight away (a server-sent event
  stream);
- sets up MediaMTX with the cameras' streams (live view, and the streams Frigate reads) and Frigate with the cameras
  (the camera AI);
- turns Frigate's alerts (over MQTT) into alarms in the app, and uploads their snapshot and clip straight to storage
  (R2), through upload links the app hands out;
- reports every minute that it's alive, and which cameras are streaming.

It keeps the last config and its queued work in `DATA_DIR`, so a site keeps running, and alarms raised while the app
is unreachable are delivered once it's back.

## Layout

| Path | What |
| --- | --- |
| `src/` | the agent (`index.ts` starts it) |
| `src/lib/shared/agent.ts` | what the app and the agent say to each other; a copy of the app's file (below) |
| `site/` | a site server: MediaMTX, Mosquitto, Frigate and the agent, as one compose file |
| `Dockerfile` | the agent's image, built by `.github/workflows/image.yml` on every push to `main` |

## The protocol, shared with the app

`src/lib/shared/agent.ts` is in both repositories, at the same path. Change it in one, copy it to the other. With both
checked out side by side (`~/Projects/aerionic` and `~/Projects/aerionic-agent`):

```sh
npm run check:protocol   # diffs the two copies
```

Agents at sites update later than the app, so the protocol only grows: a field an older agent doesn't send is optional
in the app, and nothing an older agent reads is renamed or removed.

## Development

```sh
npm install
cp .env.example .env     # AERIONIC_URL and AERIONIC_AGENT_KEY (the site's settings → Site server → Connect)
npm start                # builds dist/agent.cjs and runs it
npm run typecheck
npm run lint
```

By default it expects MediaMTX, Frigate and MQTT on this machine (see `.env.example`); running `site/` here gives it
all three.

## A site server

See the top of `site/compose.yml`. In short:

```sh
cd site
cp frigate/config.example.yml frigate/config.yml
cp agent.env.example agent.env   # the two lines the app shows when connecting the site server
docker compose up -d             # or `up -d --build` to build the agent from this checkout
```

Cameras are added in the app, not here: the agent sets them up within seconds.
