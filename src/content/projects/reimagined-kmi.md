---
title: Reimagined-KMI
summary: A pastebin for the terminal in one PHP file, with no framework and no database. Pipe text to curl and get a link back.
stack: [PHP, Docker, Bash]
date: 2024-10-20
repo: https://github.com/ltouret/reimagined-kmi
url: https://kmi.ltouret.dev
---

## What it is

My own take on a command-line pastebin. You run `cat file | curl -F 'kmi=<-' <domain>` and get back a link with a random 10-character ID. There are no accounts. It's plain PHP with no dependencies, served by PHP's built-in server, and it runs as one of the live demos on my [home lab](/projects/home-lab/).

## Keeping it small on purpose

The whole app is one `index.php`, split into a router at the bottom and service functions above it. The router started as nested `if`s, and I replaced it with a `switch` on the HTTP method once there were enough cases to get lost in.

There's no database. Each paste is a file in `uploads/`, named by its ID. A paste over 512 KB gets a `413`, and an empty one a `400`. Once there are more than 1000 files, each new upload deletes an old one, so the disk can't fill up. Errors are thrown with their HTTP status as the exception code and turned into responses in one place.

## Built for curl first

`GET /` returns help text laid out like a man page. When the User-Agent is curl, the server colors it with ANSI codes. A browser gets the same text without them.

## Testing it

There's no test suite. When I suspected a memory leak, I wrote Bash scripts that send 1000 uploads and 1000 reads in a row so I could watch the server under load, plus one to empty the uploads folder afterwards.
