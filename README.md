# @minatotechx/minato-baileys

**An ESM wrapper around [@whiskeysockets/baileys](https://www.npmjs.com/package/@whiskeysockets/baileys), maintained by LORD MINATO.**

[![npm version](https://img.shields.io/npm/v/@minatotechx/minato-baileys)](https://www.npmjs.com/package/@minatotechx/minato-baileys)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-ESM-green.svg)](https://nodejs.org/)

## Overview

`@minatotechx/minato-baileys` is an ESM-compatible wrapper around the original Baileys WhatsApp Web API library.

It provides a convenient interface for creating WhatsApp connections, managing sessions, handling authentication, and building automation projects while retaining access to the underlying Baileys functionality.

**Created and maintained by LORD MINATO.**

## Features

- ESM-compatible imports.
- Built on `@whiskeysockets/baileys`.
- WhatsApp connection management.
- QR-code and pairing-code authentication support.
- Single-session and multi-session support.
- Persistent authentication state.
- Configurable connection behavior.
- Optional newsletter auto-follow functionality.
- Optional channel reaction functionality.
- Event-driven message handling.
- Suitable for bots, automation tools, and custom integrations.

### Explicit opt-in features

The following features are disabled unless explicitly enabled in configuration:

| Feature | Configuration | Default |
|---|---|---|
| Newsletter auto-follow | `autoFollow.newsletters` | `false` |
| Channel reactions | `channelReact` | `false` |

These features do not run automatically when disabled. No hidden newsletter-following or channel-reaction behavior is performed.

## Installation

### Standard installation

```bash
npm install @minatotechx/minato-baileys
```

### Drop-in alias installation

If your existing project imports Baileys using `@whiskeysockets/baileys`, you can install this package as an npm alias:

```bash
npm install @whiskeysockets/baileys@npm:@minatotechx/minato-baileys
```

This allows existing imports to resolve through the installed wrapper package.

## Quick Start (Single Session)

Create a basic WhatsApp connection using the ESM interface.

```js
import {
  makeWASocket,
  useMultiFileAuthState
} from "@minatotechx/minato-baileys";

const { state, saveCreds } = await useMultiFileAuthState(
  "./sessions/default"
);

const sock = makeWASocket({
  auth: state,
  printQRInTerminal: true
});

sock.ev.on("creds.update", saveCreds);

sock.ev.on("connection.update", (update) => {
  const { connection, lastDisconnect, qr } = update;

  if (qr) {
    console.log("Scan the QR code to connect.");
  }

  if (connection === "open") {
    console.log("WhatsApp connected successfully.");
  }

  if (connection === "close") {
    console.log("WhatsApp connection closed:", lastDisconnect);
  }
});

sock.ev.on("messages.upsert", async ({ messages, type }) => {
  if (type !== "notify") return;
  if (!messages || messages.length === 0) return;

  const message = messages[0];

  if (!message?.message || message.key.fromMe) return;

  console.log("New message from:", message.key.remoteJid);
  console.log("Message:", message.message);
});
```

Run your application:

```bash
node index.js
```

**Note:** Authentication credentials are stored in `./sessions/default`. Keep this directory private and never commit session credentials to a public repository.

## Multi-Session (`SessionManager`)

For applications that need multiple independent WhatsApp connections, use `SessionManager`.

```js
import { SessionManager } from "@minatotechx/minato-baileys";

const manager = new SessionManager();

const session = await manager.createSession("session-1");

session.ev.on("connection.update", (update) => {
  if (update.connection === "open") {
    console.log("Session 1 connected.");
  }

  if (update.connection === "close") {
    console.log("Session 1 disconnected.");
  }
});
```

Each session should use its own authentication directory to prevent credential conflicts.

> **API note:** The exact constructor options and session-management methods depend on the implementation exported by the installed version. Refer to the package source for additional supported methods.

## Configuration (`config/minato.config.js`)

The package can be configured through a centralized configuration file.

Example structure:

```js
export default {
  session: {
    directory: "./sessions",
    usePairingCode: false
  },

  autoFollow: {
    newsletters: false
  },

  channelReact: false
};
```

### Configuration options

| Option | Type | Default | Description |
|---|---|---|---|
| `session.directory` | `string` | `"./sessions"` | Authentication storage directory. |
| `session.usePairingCode` | `boolean` | `false` | Enables pairing-code authentication when supported by the implementation. |
| `autoFollow.newsletters` | `boolean` | `false` | Explicitly enables newsletter auto-follow functionality. |
| `channelReact` | `boolean` | `false` | Explicitly enables channel reaction functionality. |

### Newsletter auto-follow

Newsletter auto-follow is strictly opt-in.

```js
autoFollow: {
  newsletters: true
}
```

When enabled, the wrapper may perform its implemented newsletter auto-follow functionality.

### Channel reactions

Channel reactions are also strictly opt-in.

```js
channelReact: true
```

When enabled, the wrapper may perform its implemented channel reaction functionality.

**Both options remain disabled by default.**

## Examples

Example applications are provided in the `examples/` directory.

| File | Description |
|---|---|
| `examples/headless-pair.js` | Headless WhatsApp authentication and pairing workflow. |
| `examples/express-server.js` | Express server integration. |
| `examples/telegram-pair-bot.js` | Telegram-based pairing workflow integration. |

### Run examples

```bash
node examples/headless-pair.js
```

```bash
node examples/express-server.js
```

```bash
node examples/telegram-pair-bot.js
```

Ensure the required dependencies and environment variables for each example are configured before running it.

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 LORD MINATO.

See the [LICENSE](LICENSE) file for details.

---

**@minatotechx/minato-baileys**  
Developed and maintained by **LORD MINATO**.
