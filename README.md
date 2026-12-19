# VorPilot web demo

The VorPilot web UI on fictional clusters, running entirely in your browser:
**https://demo.vortilis.com**

It is the real interface of a released version — resource tables, details,
Cluster Health, upgrade readiness, topology, Helm releases and the admin area —
answered by an in-page simulation instead of a server. Helm upgrades and
rollbacks run in the simulation; other changes are not available. Nothing leaves
the page, and everything resets when the tab is reloaded.

Get VorPilot: https://vortilis.com/download

## What is here

This repository publishes the demo; it holds no source code. Each release
carries the built site as `vorpilot-demo-v<version>.tar.gz` with its SHA-256
checksum, and the `pages` workflow checks the archive and deploys it to GitHub
Pages. To check a release yourself:

```sh
base=https://github.com/vortilis/demo/releases/download/v<version>
curl -fLO "$base/vorpilot-demo-v<version>.tar.gz" -fLO "$base/vorpilot-demo-v<version>.tar.gz.sha256"
sha256sum -c vorpilot-demo-v<version>.tar.gz.sha256
```

The site is static: unpack the archive and serve it over HTTP from the root of
a host to run it locally, for example `python3 -m http.server` in the unpacked
directory.
