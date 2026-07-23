# orchestra

Orchestration repo for [Wordles with Friends](http://wordles.dev/). This repo doesn't contain application code — it houses the Docker Compose files, scripts, and configuration needed to run the full stack (backend + clients) locally as a single end-to-end environment, and will eventually drive CI testing of features in ephemeral environments.

Project documentation lives in [`docs/`](docs/index.md), published at [hannahscovill.github.io/orchestra](https://hannahscovill.github.io/orchestra).

## Layout

```
be/scores/    scorekeeper (backend)
fe/web/       wordles-with-friends-client-web
fe/android/   wordles-with-friends-client-android
fe/ios/       wordles-with-friends-client-ios
```

Each component lives one level deeper than you might expect (`be/scores/scorekeeper`, not `be/scorekeeper`). That's intentional: the outer folder (`be/scores/`, `fe/web/`, ...) is meant to stay on `main`, and any `git worktree` checkouts for feature branches live alongside the main clone as sibling directories in the same outer folder. This keeps all worktrees for a given component close to their parent repo instead of scattered elsewhere on disk.

`fe/` and `be/scores/` are gitignored — they're meant to hold local clones of the component repos below, not to be vendored into this repo. Each folder contains the checkout used by the compose files and any local run scripts.

## Component repos

| Path | Repo |
| ---- | ---- |
| `be/scores/` | [scorekeeper](https://github.com/hannahscovill/scorekeeper) |
| `fe/web/` | [wordles-with-friends-client-web](https://github.com/hannahscovill/wordles-with-friends-client-web) |
| `fe/android/` | [wordles-with-friends-client-android](https://github.com/hannahscovill/wordles-with-friends-client-android) |
| `fe/ios/` | [wordles-with-friends-client-ios](https://github.com/hannahscovill/wordles-with-friends-client-ios) |

## Setup

Clone each component repo into its corresponding folder:

```bash
git clone git@github.com:hannahscovill/scorekeeper.git be/scores/scorekeeper
git clone git@github.com:hannahscovill/wordles-with-friends-client-web.git fe/web/wordles-with-friends-client-web
git clone git@github.com:hannahscovill/wordles-with-friends-client-android.git fe/android/wordles-with-friends-client-android
git clone git@github.com:hannahscovill/wordles-with-friends-client-ios.git fe/ios/wordles-with-friends-client-ios
```

## Goals

- Spin up the backend and client(s) together with Docker Compose for local end-to-end testing.
- Make it easy to test changes across repos in combination (e.g. a backend branch against the web client).
- Eventually run as ephemeral CI environments for testing features across the stack before merge.
