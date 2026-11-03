# Pomodoro Timer — public website

Public static release of the browser-local Pomodoro timer. This repository contains deployable assets, without package.json or the development test/build scripts. Scripts separate tab ownership, storage recovery, timer/tasks/history, Mini, audio, and backup tooling. Data belongs to this browser and origin; there are no accounts or cloud sync. Web Locks requires a supported browser on localhost or HTTPS.

## Development guide

See [Development and maintenance](docs/DEVELOPMENT.md) for setup, source files, implementation limits, editing instructions, verification, and deployment.

## Run locally

From the repository root, run `python3 -m http.server 5500`, then open [localhost:5500](http://localhost:5500). Python 3 is only a development-server option; VS Code Live Server also works. Stop the server with Ctrl+C. No package installation or build is required to serve this checkout.
