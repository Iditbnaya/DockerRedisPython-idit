# Docker, Redis, and Python Demo

A DevOps course project with a Flask web application, a Redis-backed page-hit counter, Docker Compose configuration, and Jenkins/Selenium examples.

## Run the web application

With Docker and Docker Compose available, run from the repository root:

```sh
docker compose up --build
```

Open <http://localhost:5000>. Refreshing the page increments a counter stored in Redis.

Stop and remove the demo containers with:

```sh
docker compose down
```

Redis persistence is not configured, so do not rely on the counter surviving container removal.

## Files

- `app.py`: Flask route and Redis counter.
- `Dockerfile`: application image, currently based on Python 3.7.
- `docker-compose.yml`: web and Redis services.
- `PythonProject2.py`: legacy Selenium browser check.
- `Jenkinsfile`: Windows batch-based Compose and browser-check stages.

## Limitations

Python 3.7 is end-of-life and Flask runs in debug mode. Review and update the environment before using this beyond a local demo.

The Jenkins pipeline uses the older `docker-compose` command. The Selenium script uses legacy APIs, a hard-coded ChromeDriver path, and a fixed server address; these require adaptation to your browser and environment.
