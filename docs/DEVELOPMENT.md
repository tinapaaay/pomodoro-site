# Development and maintenance

## Run locally

From the repository root, run `python3 -m http.server 5500`, then open [localhost:5500](http://localhost:5500). Python 3 is only a development-server option; VS Code Live Server also works. Stop the server with Ctrl+C. No package installation or build is required to serve this checkout.

## Implementation and boundaries

Public static release of the browser-local Pomodoro timer. This repository contains deployable assets, without package.json or the development test/build scripts. Scripts separate tab ownership, storage recovery, timer/tasks/history, Mini, audio, and backup tooling. Data belongs to this browser and origin; there are no accounts or cloud sync. Web Locks requires a supported browser on localhost or HTTPS.

## Make changes

For maintainers with access to the development project, edit and check the source there, then copy only generated public assets into this repository. Preserve README, docs, `.git`, `.nojekyll`, and audio credits. Avoid committing development-only or private files.

## Source map

- [`.nojekyll`](../.nojekyll)
- [`ambient.js`](../ambient.js)
- [`base.css`](../base.css)
- [`data-tools.js`](../data-tools.js)
- [`favicon.svg`](../favicon.svg)
- [`help.html`](../help.html)
- [`history-editor.js`](../history-editor.js)
- [`index.html`](../index.html)
- [`mini-timer.js`](../mini-timer.js)
- [`privacy.html`](../privacy.html)
- [`script.js`](../script.js)
- [`site-info.css`](../site-info.css)
- [`site.webmanifest`](../site.webmanifest)
- [`storage-safety.js`](../storage-safety.js)
- [`style.css`](../style.css)
- [`tab-coordination.js`](../tab-coordination.js)

## Verification

No automated test command is provided by this repository. The following manual checks are a checklist, not a claim that browser QA has been completed.

1. Start/pause/resume a short timer, refresh, and confirm completion is recorded once.
2. Open a second app tab and verify it waits for ownership. Check Mini, task/history editing, and ambient playback.
3. Export a backup before restore/reset tests; use a disposable browser profile. Verify Help, Privacy, and Audio credits on the release URL.
4. Inspect the browser console and Network panel for missing assets or script errors; check keyboard access, phone width, and 200% zoom.

## Deployment

Serve the tracked HTML, CSS, JavaScript, and required assets from a static host, preserving relative paths and filename case. There is no application server or environment-variable configuration in this checkout. Verify the actual deployment URL, external resources, and the checks below after publishing. A repository existing on GitHub does not by itself prove Pages is enabled.

## Keep documentation current

Update the README and this guide when entry points, dependencies, behavior, or deployment steps change. Record commands actually run and distinguish them from pending manual checks.
