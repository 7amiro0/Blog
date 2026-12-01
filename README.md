# Blog

A small blog service written in Go. You can create posts (title, author, text), see all posts on one page and find a post by its title and author.

Posts are stored in **MongoDB**, and read requests are cached in **Redis** for 60 seconds, so repeated page loads don't hit the database every time.

## Features

- Create a post with a title, an author and a body (up to 200 characters)
- List all posts on the home page
- Find posts by title + author
- Cache list and search results in Redis (60 s lifetime)
- Server-side HTML rendering with Go `html/template`
- Structured logging with `zap`, log level set by config
- Graceful shutdown on `SIGINT`, `SIGTERM` and `SIGHUP`

## Tech stack

| Part | Technology |
|---|---|
| Language | Go 1.20 |
| HTTP | standard library `net/http` |
| Database | MongoDB (`go.mongodb.org/mongo-driver`) |
| Cache | Redis (`github.com/go-redis/redis`) |
| Logging | `go.uber.org/zap` |
| Deployment | Docker, Docker Compose, Make |

## Project structure

```
.
├── cmd/web/              # entry point: main.go, config from env variables
├── internal/
│   ├── app/              # interfaces: Logger, Storage, Cache
│   ├── cache/            # Redis cache
│   ├── logger/           # zap logger wrapper
│   ├── server/           # HTTP server and handlers
│   └── storage/          # MongoDB storage and Blog model
├── templates/index.html  # the only page (create, find, list)
├── docker/Dockerfile
├── deployments/          # docker-compose files and .env
└── Makefile
```

## Getting started

### Requirements

- Docker and Docker Compose
- A MongoDB instance (for example, a free MongoDB Atlas cluster or a local `mongod`). MongoDB is **not** started by Docker Compose, so you need to provide its connection string.

### 1. Clone the repository

```bash
git clone https://github.com/7amiro0/Blog.git
cd Blog
```

### 2. Configure

Edit `deployments/.env`:

```env
# Logger
LEVEL="info"

# Server
HOST="0.0.0.0"
PORT="8080"

# MongoDB
URI="mongodb+srv://<user>:<password>@<cluster>/"

# Redis
REDIS_ADDR="redis:6379"
REDIS_PASSWORD="your password"
```

| Variable | Description |
|---|---|
| `LEVEL` | Log level: `debug`, `info`, `warn`, `error` |
| `HOST` | Address the server listens on |
| `PORT` | Server port |
| `URI` | MongoDB connection string |
| `REDIS_ADDR` | Redis address (`redis:6379` inside Docker Compose) |
| `REDIS_PASSWORD` | Redis password (also used to start the Redis container) |

> Don't commit real passwords or connection strings to the repository.

### 3. Run

```bash
make up
```

This builds the app image and starts two containers: `web` (the Go server) and `redis`.

Open **http://localhost:8080/home** in your browser.

To stop everything:

```bash
make down
```

### Running without Docker

You need running MongoDB and Redis. Run the command from the repository root, because the template is loaded by the relative path `./templates/index.html`:

```bash
export LEVEL=info HOST=0.0.0.0 PORT=8080 \
       URI="mongodb://localhost:27017" \
       REDIS_ADDR="localhost:6379" REDIS_PASSWORD=""
go run ./cmd/web
```

## Usage

Everything happens on one route: `/home`.

| Method | Request | Result |
|---|---|---|
| `GET` | `/home` | Shows all posts |
| `GET` | `/home?title=<title>&author=<author>` | Shows posts with this title and author (both are required) |
| `POST` | `/home` with form fields `title`, `author`, `body` | Creates a post and shows all posts |

Example with `curl`:

```bash
# create a post
curl -X POST http://localhost:8080/home \
     -d "title=Hello" -d "author=Alex" -d "body=My first post"

# find it
curl "http://localhost:8080/home?title=Hello&author=Alex"
```

## How caching works

1. On a request the server first looks in Redis (key `blogs` for the full list, `title + author` for a search).
2. If the key is found, the page is rendered from the cache.
3. If not, the data is read from MongoDB (database `blogs`, collection `blogs`) and saved to Redis for 60 seconds.

Because the cache is not cleared when a post is created, a new post can take up to 60 seconds to appear in the list.

## Possible improvements

- Clear the `blogs` cache key after creating a post
- Add MongoDB to `docker-compose.yaml` so the project runs with one command
- Validate empty fields before saving a post
- Parse the template once at startup instead of on every request
- Add tests
