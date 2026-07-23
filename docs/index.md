---
title: Orchestra
---

# Orchestra

Documentation hub for [Wordles with Friends](http://wordles.dev/) — a multi-repo project spanning a backend and three clients.

## Component repos

| Repo | Purpose |
| ---- | ------- |
| [scorekeeper](https://github.com/hannahscovill/scorekeeper) | Backend |
| [wordles-with-friends-client-web](https://github.com/hannahscovill/wordles-with-friends-client-web) | Web client |
| [wordles-with-friends-client-android](https://github.com/hannahscovill/wordles-with-friends-client-android) | Android client |
| [wordles-with-friends-client-ios](https://github.com/hannahscovill/wordles-with-friends-client-ios) | iOS client |

## Running locally

See the [orchestra README](https://github.com/hannahscovill/orchestra#readme) for the Docker Compose setup that runs the full stack end-to-end.

## Goals

- Spin up the backend and client(s) together with Docker Compose for local end-to-end testing.
- Make it easy to test changes across repos in combination (e.g. a backend branch against the web client).
- Eventually run as ephemeral CI environments for testing features across the stack before merge.
