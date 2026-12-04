# Clowy ClawClip AppImage

Standalone Linux x86_64 desktop client for the ClawClip Core reviewer UI.

## Build

Requirements: Node.js 20+, npm, x86_64 Linux and the system OpenSSH client for tunnel mode.

    npm ci
    npm run dist:appimage

Output: `release/0.8.6/Clowy-ClawClip-0.8.6-x86_64.AppImage`.

## Connection

Direct mode is restricted to loopback (defaults to `http://127.0.0.1:4317/`). SSH mode uses the operating-system `ssh` command for host-key discovery and forwarding to `127.0.0.1:4317` on the SSH server. The Core must listen on loopback there and expose `/healthz` and `/review`. The app contains no SSH credentials or reviewer token.

The first SSH connection displays the server's SHA-256 host-key fingerprint. Independently verify it before confirming. OpenSSH enforces strict checking against this app's separately stored pinned keys. Any optional account password is used only for that connection attempt through a private local Askpass socket.

Configuration, pinned keys and the Electron profile are stored in the ClawClip app's own user-data directory. Reviewer login and authorization remain the Core's responsibility. This app does not provide OpenClaw Gateway functions.
