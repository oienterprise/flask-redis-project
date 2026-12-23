# Flask + Redis Visit Counter (Docker Compose)

A small two-container app I built to learn how containers talk to each other: a Python Flask web app backed by Redis, wired together with Docker Compose. Every visit to `/count` increments a counter stored in Redis, so the count persists across requests instead of resetting like it would in the app's own memory.

## How it works

- **Flask app** (`count.py`) — serves two routes:
  - `/` returns a welcome message
  - `/count` increments the `visits` key in Redis and returns how many times the page has been visited
- **Redis** — stores the counter. The Flask app reaches it by the service name `redis` (Docker Compose gives each service DNS by name on the shared network).
- **Docker Compose** (`compose.yaml`) — builds the web image, maps port `5002`, and starts Redis first via `depends_on`.

## Project structure

```
.
├── count.py          # Flask app with / and /count routes
├── requirements.txt  # Python dependencies (flask, redis)
├── Dockerfile        # Python 3.12 slim image
├── compose.yaml      # web + redis services, healthcheck, volume
└── screenshots/      # build screenshots
```

## How to run it

```bash
docker compose up --build
```

Then visit:

- http://localhost:5002/ — welcome message
- http://localhost:5002/count — refresh it and watch the counter go up

Stop everything with:

```bash
docker compose down
```

## Screenshots


Starting both services with `docker compose up` — Redis image pulling, web image building:

![Docker Compose starting the web and Redis services](screenshots/01-compose-up.png)

Troubleshooting the Dockerfile: the build failed on the first line, and the start command pointed at `app.py` instead of `count.py`:

![Dockerfile build error](screenshots/02-dockerfile-troubleshooting.png)

Dockerfile fixed, with the built images listed in the terminal:

![Fixed Dockerfile and Docker images](screenshots/03-dockerfile-fixed-and-images.png)

The app running — welcome page served on port 5002, with the `GET /` request returning 200 in the container logs:

![Welcome page working on port 5002](screenshots/04-welcome-page-working.png)

Pushed to GitHub:

![Project pushed to GitHub](screenshots/05-pushed-to-github.png)

## What I learned

- Containers on a Compose network find each other by **service name** — the app connects to host `redis`, not an IP address.
- State belongs outside the app container: keeping the counter in Redis means it survives the web container restarting.
- `depends_on` controls start order, and port mapping (`5002:5002`) is what exposes the app to my machine.
- A Dockerfile is just a recipe: base image, working directory, copy code, install dependencies, expose port, run command.

## Future improvements

- Move dependencies into a `requirements.txt` and install them before copying the app code, so Docker layer caching makes rebuilds faster.
- Add a Redis **healthcheck** so the web service waits until Redis actually answers `PING`, not just until the container starts.
- Add a **named volume** for Redis data, so the counter survives `docker compose down`.
- Update the base image from Python 3.8 to a newer slim release.
