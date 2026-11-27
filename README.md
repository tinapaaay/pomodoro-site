# Pomodoro Timer

A focus timer you press like a physical button. A soft, neumorphic dial counts down your work sessions and breaks, a task queue keeps track of what you're working on, and a sidebar shows your daily goal, weekly stats and session history. Everything stays in your browser: no account, no sign-up, no cloud.

**Live site:** [tinapaaay.github.io/pomodoro-site](https://tinapaaay.github.io/pomodoro-site/)

![The timer running: the dial is pressed in, a small dot pulses under 24:58, and the task field reads "Read chapter 4"](docs/screenshots/running.webp)

<p>
  <img src="docs/screenshots/sidebar.webp" alt="The sidebar open next to the timer, showing the profile card, goal beads, weekly stats and a task queue" width="68%">
  &nbsp;
  <img src="docs/screenshots/phone.webp" alt="The timer on a phone, with the hint 'Push to start' at the top of the dial plate" width="28%">
</p>

## Features

- **Push to start, push to pause.** The dial sinks in while the timer runs, and a small dot pulses under the countdown so you can tell at a glance.
- **Focus and break cycles** with adjustable lengths, automatic long breaks, optional auto-start and saved presets.
- **Task queue.** Pick the task you're focusing on, set a daily session target, and tick tasks off when they're done.
- **Progress you can see.** Goal beads fill up as you finish sessions, plus a calendar of past sessions, weekly totals and a daily streak. Past sessions can be edited or deleted.
- **Mini window.** A small, synchronized timer that stays on top of other windows where the browser supports it.
- **Ambient sound.** Rain, jazz, a coffee shop, a beach, a fireplace or white noise, loaded only when you press Play.
- **Notifications** when a session ends, and an optional one-minute warning.
- **Backup and restore.** Export your data as a JSON file and import it on another browser or device.
- **Keyboard and accessibility.** Space starts or pauses, R resets, focus rings are visible everywhere, screen readers hear each change once, and reduced-motion settings are respected.

## Your data

Your profile, tasks and history are saved in this browser for this site only. Clearing site data deletes them, and they don't move between browsers or devices on their own: use **Edit Profile → Backup & Restore** to export and import. Only one tab runs the timer at a time, so two tabs can't overwrite each other's progress. See [Privacy & saved data](https://tinapaaay.github.io/pomodoro-site/privacy.html) and [Help](https://tinapaaay.github.io/pomodoro-site/help.html) for details.

## Built with

- HTML, CSS and vanilla JavaScript, with no framework and no build step to run the site
- Short Stack and Inter from Google Fonts
- Tone.js for the timer sounds, loaded only when needed
- Web Locks, so only one tab runs the timer at a time. This needs a recent browser over HTTPS or on localhost.

## Run locally

From the repository root:

```sh
python3 -m http.server 5500
```

Then open [localhost:5500](http://localhost:5500). VS Code Live Server works too. Saved data belongs to the exact address, so `localhost:5500` and the live site each keep their own data.

## About this repository

This repository holds the published website only. Development, tests and the design system live in a separate private repository, and each release is built there and copied here. See [Development and maintenance](docs/DEVELOPMENT.md) for how files are organized and how updates are published. Audio sources and licenses are listed in [audio credits](audio/credits.html).
