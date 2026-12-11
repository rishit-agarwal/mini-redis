# Mini Redis

Mini Redis is a Redis-inspired, in-memory key-value store written in C++20. It comes with a terminal client and a browser dashboard that connects to the TCP server through a Node.js WebSocket bridge.

## Features

- Concurrent TCP clients and a line-based command protocol
- String keys and values, per-key expiration, and integer counters
- Least-recently-used eviction, periodic snapshots, and a write log
- Optional primary-to-replica synchronization
- Browser CLI, key explorer, client session map, and shared activity feed

## Quick start with Docker

From the repository root, run these commands with Docker in Linux container mode.

```sh
docker build -t mini-redis .
docker run --rm -p 127.0.0.1:5173:5173 mini-redis
```

Open [http://localhost:5173](http://localhost:5173) and enter commands in the **Browser CLI**. The container publishes the dashboard port and keeps the backend port internal.

## Run from source

Use Linux, macOS, or WSL with a C++20-capable `g++`, `make`, and Node.js 20 or newer. The dashboard uses Node.js built-in modules.

In a terminal at the repository root, build and start the TCP server on port `8080`.

```sh
cd MiniRedis
make
./app
```

In a second terminal at the repository root, start the dashboard on port `5173`.

```sh
cd web-dashboard
npm start
```

Open [http://localhost:5173](http://localhost:5173). To use the terminal client, run `./client` from `MiniRedis/` while the server is running.

## Try it

Run these commands in the dashboard or the terminal client.

```text
SET project mini-redis
GET project
SET session active EX 60
TTL session
SET counter 1
INCR counter
DECR counter
EXISTS counter
DEL counter
```

`GET project` returns `mini-redis`, and `INCR counter` returns `2`. The `EX` option sets the expiration in seconds. Open the dashboard in a second browser tab to see another client session connected to the same store.

## Project layout

| Path | Purpose |
| --- | --- |
| [`MiniRedis/`](MiniRedis/) | C++ server, terminal client, command parser, and key-value store |
| [`web-dashboard/`](web-dashboard/) | Node.js bridge and browser UI |
| [`Dockerfile`](Dockerfile) | Builds and runs the backend and dashboard in one container |
| [`render.yaml`](render.yaml) | Render deployment configuration |
| [`Images/`](Images/) | Project screenshots and benchmark images |

See the [running manual](RUNNING_MANUAL.md) for replication, persistence, and troubleshooting.
