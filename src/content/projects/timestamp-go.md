---
title: Timestamp-go
summary: Two freeCodeCamp microservices rebuilt in Go with Gin, with middleware that logs every request's timing to MySQL.
stack: [Go, Gin, MySQL, Docker]
date: 2023-09-21
repo: https://github.com/ltouret/timestamp-go
---

## What it is

Two of freeCodeCamp's back-end projects, *Timestamp Microservice* and *Request Header Parser*, which the course expects in Node and Express. I wrote them in Go with Gin instead. Both live in one API under `/api/v1`:

- `GET /timestamp/:date` takes a `YYYY-MM-DD` date or Unix milliseconds and returns `{ unix, utc }`, or a `400` for anything else.
- `GET /timestamp/` returns the current time.
- `GET /header-parser/whoami` returns the caller's IP address, language and User-Agent.

## Going past the spec

The spec stops at the endpoints, so I added request analytics. A Gin middleware notes the time, lets the handler run, then writes the status code, response time, client IP, User-Agent and query to MySQL.

On startup the app creates its database and tables if they don't exist, so a fresh MySQL is enough to run it. I first made every column a `VARCHAR(255)`, then sized them to what they hold: a client IP is a `CHAR(39)`, the length of the longest IPv6 address.

The database handle reaches the routes through a small `AnalyticsService`, not a global, and credentials come from a `.env` file. A Docker image runs the app with `air` for live reload during development.

## Where it stands

The analytics insert runs inside the request, so every call waits for MySQL. My notes planned to move it to a goroutine, and I haven't done it yet. A third exercise, a URL shortener, is started on its own branch.
