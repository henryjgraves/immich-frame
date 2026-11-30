# Immich Frame

An embedded web application designed to run on a Raspberry Pi and turn it into a digital photo frame for your [Immich](https://immich.app) library.

> **Status: Work in Progress 🚧**
> This project is in early development. The core architecture, deployment strategy, and packaging are not yet finalized — see [Roadmap](#roadmap) and [Open Questions](#open-questions) below.

## What it does

The goal is simple: point a Raspberry Pi (connected to a screen) at this web app, and it becomes a self-updating digital photo frame that displays photos from your self-hosted Immich server.

```
┌──────────────┐         ┌─────────────────┐         ┌───────────────┐
│ Raspberry Pi │  HTTP   │  Immich Frame   │  API    │ Immich Server │
│  (browser /  │ ──────► │  web app + API  │ ──────► │  (self-hosted)│
│  kiosk mode) │         │  (this repo)    │         │               │
└──────────────┘         └─────────────────┘         └───────────────┘
```

## Current state

Right now the repository contains a **web client** (`web-client/`) that talks to an Immich server. That's the whole picture for the moment — the surrounding infrastructure (packaging, auto-launch, updates) is still being designed.

## Tech Stack

The stack is not hard-defined yet, but the current implementation uses:

- **Runtime:** [Bun](https://bun.com)
- **Frontend:** React 19 + TypeScript
- **Dev/Prod server:** Bun's built-in server (`src/index.ts`)

Additional components (backend services, container images, etc.) may be added as the architecture settles.

## Development

Requires [Bun](https://bun.com) v1.4.4+.

```bash
cd web-client

# Install dependencies
bun install

# Start the development server (hot reload)
bun dev

# Production build
bun build

# Run in production
bun start

# Type check
bun check

# Format code
bun fmt
```

## Roadmap

Rough plan, in no particular order:

- [ ] Core web app: display photos from an Immich server (slideshow, transitions, etc.)
- [ ] Configuration UI / config file for Immich server URL and API key
- [ ] Packaging the app for the Pi (decision pending — see Open Questions)
- [ ] Auto-launch on boot (kiosk-mode browser, systemd service, or similar)
- [ ] Automatic updates when new versions are released
- [ ] Container image + instructions for easy deployment
- [ ] Documentation for setup from a fresh Raspberry Pi OS install

## Open Questions

Architecture decisions that haven't been made yet:

- **How does the app launch on the Pi?** Auto-launch script? Kiosk-mode browser via systemd? Something else?
- **How will it receive updates?** Docker container with periodic `docker pull`? A daemon that checks for new releases on startup and/or on a schedule? Git-based pull? Not yet decided.
- **Containerized or bare-metal?** Is a Docker/Podman container the right deployment unit for a Pi photo frame, or is a simpler native install better?
- **Client/server split:** how much logic lives in the browser vs. a local backend service?

Contributions and ideas on any of the above are welcome!

## Contributing

This is a personal WIP project, but feedback, issues, and PRs are appreciated — especially thoughts on the architecture questions above.

## License

TBD
