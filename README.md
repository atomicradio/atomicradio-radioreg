<div align="center">
  <a href="https://atomic.radio"><img src=".github/assets/readme-banner.png" alt="atomicradio. The future of radio is here." width="100%" /></a>
  <br /><br />
  <p>Sends what's playing on atomicradio to RadioReg.<br />Every space shows its current and next track in the directory, live.</p>
  <p>
    <a href="https://atomic.radio"><strong>atomic.radio</strong></a>&nbsp;&nbsp;·&nbsp;
    <a href="https://radioreg.net">RadioReg</a>&nbsp;&nbsp;·&nbsp;
    <a href="https://atomic.radio/streams">Streams</a>&nbsp;&nbsp;·&nbsp;
    <a href="https://discord.gg/ZvYGRS57cs">Discord</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Node.js-LTS-212325?style=flat-square&logo=nodedotjs&logoColor=a9f923&labelColor=131517" alt="Node.js LTS" />
    <img src="https://img.shields.io/badge/Socket.IO-4-212325?style=flat-square&logo=socketdotio&logoColor=a9f923&labelColor=131517" alt="Socket.IO 4" />
    <img src="https://img.shields.io/badge/Docker-ghcr.io-212325?style=flat-square&logo=docker&logoColor=a9f923&labelColor=131517" alt="Docker image on ghcr.io" />
  </p>
</div>

## What it does

[RadioReg](https://radioreg.net) is a directory for web radios. This script keeps the atomicradio streams there up to date, so listeners see the track that is playing right now and the one that comes next.

1. On start, it loads the atomicradio streams from RadioReg.
2. It connects to the atomicradio gateway at `api.atomic.radio`.
3. Whenever a space changes its track, it sends the title, artist and cover of the current and the next track to the matching RadioReg stream.

If the streams cannot be loaded from RadioReg, the script stops.

## Getting started

You need [Node.js](https://nodejs.org) (LTS) and the RadioReg API key of the atomicradio organisation.

```bash
npm ci
cp .env-template .env
```

Put the key into `.env`, then start the script:

```bash
node index.js
```

## Configuration

| Variable  | Description                                                 |
| --------- | ----------------------------------------------------------- |
| `API_KEY` | RadioReg API key of the atomicradio organisation. Required. |

## Docker

Every push to `master` and every `v*` tag builds an image with [`.github/workflows/docker.yml`](.github/workflows/docker.yml) and publishes it to `ghcr.io/atomicradio/atomicradio-radioreg`.

```bash
docker run -d \
  --name atomicradio-radioreg \
  --restart unless-stopped \
  --env-file .env \
  ghcr.io/atomicradio/atomicradio-radioreg:latest
```

## Adding a space

A space is matched to its RadioReg stream by name. The stream name, without spaces and dashes and in lowercase, has to be the space ID. A stream called `K-POP` belongs to the space `kpop`, for example.

When no stream matches, the script logs `Stream not found` with the space ID and skips the update.

## Community

Reach the team on the [official Discord server](https://discord.gg/ZvYGRS57cs), or see the [open positions](https://atomic.radio/apply) if you want to contribute.
