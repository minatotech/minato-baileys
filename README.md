# @minatotechx/minato-baileys

<p align="center">
  <img src="https://img.shields.io/npm/v/@minatotechx/minato-baileys?style=for-the-badge&color=36d9f5&label=NPM" alt="NPM Version">
  <img src="https://img.shields.io/npm/dm/@minatotechx/minato-baileys?style=for-the-badge&color=a78bfa&label=DOWNLOADS" alt="NPM Downloads">
  <img src="https://img.shields.io/npm/l/@minatotechx/minato-baileys?style=for-the-badge&color=4ade80" alt="License">
  <img src="https://img.shields.io/node/v/@minatotechx/minato-baileys?style=for-the-badge&color=f59e0b" alt="Node Version">
</p>

<p align="center">
  <strong>A modern ESM wrapper around WhatsApp Baileys.</strong>
  <br>
  Simplified connections. Organized sessions. Flexible configuration.
  <br><br>
  <a href="https://minato-baileys.vercel.app">Documentation</a> ·
  <a href="https://www.npmjs.com/package/@minatotechx/minato-baileys">npm Package</a> ·
  <a href="https://github.com/minatotech/minato-baileys">GitHub Repository</a>
</p>

---

## ✦ Overview

**Minato Baileys** is an ESM-compatible wrapper around [`@whiskeysockets/baileys`](https://github.com/WhiskeySockets/Baileys), designed to provide a convenient development experience for building WhatsApp automation applications, bots, and integrations.

Maintained by **LORD MINATO**, this package brings together connection management, authentication workflows, multi-session support, configurable features, and event-driven functionality in a developer-friendly interface.

Whether you're developing a single-session WhatsApp bot or an application that manages multiple connections, Minato Baileys provides a foundation for organizing your project.

## ✦ Features

| Feature | Description |
|---|---|
| ESM Support | Modern ECMAScript module imports. |
| Baileys Integration | Built around the upstream Baileys library. |
| Pairing Authentication | QR-code and pairing-code authentication support. |
| SessionManager | Organize multiple independent WhatsApp sessions. |
| Persistent Authentication | Store authentication credentials between restarts. |
| Custom Configuration | Centralized configuration for supported features. |
| Smart Buttons | Interactive message functionality with fallback support where implemented. |
| Newsletter Auto-Follow | Optional newsletter functionality. |
| Channel Reactions | Optional channel reaction functionality. |
| Event-Driven Architecture | Handle connections, messages, and credential updates. |
| Signal Key Caching | Additional signal-key caching support. |

### Explicit opt-in features

Privacy and predictable behavior matter.

The following optional features are disabled by default:

| Feature | Configuration | Default |
|---|---|---|
| Newsletter Auto-Follow | `autoFollow.newsletters` | `false` |
| Channel Reactions | `channelReact` | `false` |

Neither feature should perform its associated actions unless explicitly enabled.

---

## ✦ Requirements

Before installing, make sure your environment meets these requirements.

- **Node.js:** `>=20.0.0`
- **Package Manager:** npm (or another compatible package manager)
- **Module System:** ESM
- **Runtime:** A supported Node.js environment with internet connectivity.

---

## ✦ Installation

### Standard installation

Install Minato Baileys directly from npm:

```bash
npm install @minatotechx/minato-baileys
```

### Drop-in alias installation

Already have a project importing `@whiskeysockets/baileys`?

You can install Minato Baileys as an npm alias:

```bash
npm install @whiskeysockets/baileys@npm:@minatotechx/minato-baileys
```

This allows existing imports using the upstream package name to resolve through the installed wrapper.

### ESM configuration

If you're creating a new Node.js project, configure your `package.json` to use ESM:

```json
{
  "name": "my-minato-bot",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "@minatotechx/minato-baileys": "^0.1.0"
  }
}
```

---

## ✦ Quick Start — Single Session

Create your first WhatsApp connection using Minato Baileys.

### 1. Create `index.js`

```javascript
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

// Save updated authentication credentials
sock.ev.on("creds.update", saveCreds);

// Connection events
sock.ev.on("connection.update", (update) => {
  const { connection, lastDisconnect, qr } = update;

  if (qr) {
    console.log("Scan the QR code to connect.");
  }

  if (connection === "open") {
    console.log("WhatsApp connected successfully!");
  }

  if (connection === "close") {
    console.log("Connection closed:", lastDisconnect);
  }
});

// Incoming messages
sock.ev.on("messages.upsert", async ({ messages, type }) => {
  if (type !== "notify") return;
  if (!messages?.length) return;

  const message = messages[0];

  if (!message?.message || message.key.fromMe) return;

  console.log("New message:", message.key.remoteJid);
  console.log("Message content:", message.message);
});
```

### 2. Start your application

```bash
node index.js
```

Follow the authentication instructions displayed by your application.

**Important:** Your authentication directory contains sensitive session credentials. Never publish or commit it to a public repository.

---

## ✦ Pairing Code Authentication

Minato Baileys supports pairing-code authentication through the underlying Baileys connection API.

Example:

```javascript
import {
  makeWASocket,
  useMultiFileAuthState
} from "@minatotechx/minato-baileys";

const { state, saveCreds } = await useMultiFileAuthState(
  "./sessions/pairing"
);

const sock = makeWASocket({
  auth: state,
  printQRInTerminal: false
});

sock.ev.on("creds.update", saveCreds);

// Request a pairing code when the connection
// is ready for pairing-code authentication.
const phoneNumber = process.env.WHATSAPP_PHONE;

if (!phoneNumber) {
  throw new Error("WHATSAPP_PHONE is required.");
}

const code = await sock.requestPairingCode(phoneNumber);

console.log("Your pairing code:", code);
```

Set your phone number through the runtime environment:

```env
WHATSAPP_PHONE=YOUR_PHONE_NUMBER
```

Use the phone-number format required by the upstream Baileys API.

Pairing-code requests should be made at the appropriate stage of the authentication lifecycle. Consult the upstream Baileys documentation for version-specific requirements.

---

## ✦ Multi-Session Management

Applications that need multiple independent WhatsApp connections can use the exported `SessionManager`.

### Basic example

```javascript
import { SessionManager } from "@minatotechx/minato-baileys";

const manager = new SessionManager();

// Create a session
const session = await manager.createSession("session-1");

// Listen for connection updates
session.ev.on("connection.update", (update) => {
  if (update.connection === "open") {
    console.log("Session connected!");
  }

  if (update.connection === "close") {
    console.log("Session disconnected.");
  }
});
```

### Multiple sessions

```javascript
import { SessionManager } from "@minatotechx/minato-baileys";

const manager = new SessionManager();

const primary = await manager.createSession("primary");
const secondary = await manager.createSession("secondary");

primary.ev.on("connection.update", (update) => {
  console.log("Primary:", update.connection);
});

secondary.ev.on("connection.update", (update) => {
  console.log("Secondary:", update.connection);
});
```

### Session management recommendations

- Use unique session identifiers.
- Keep authentication directories separate.
- Protect session credentials.
- Avoid sharing authentication state between independent connections.
- Handle connection events independently.
- Implement appropriate cleanup and reconnection behavior for your application.

Refer to the installed package implementation for additional supported session-management methods and constructor options.

---

## ✦ Configuration

Minato Baileys supports centralized configuration through `config/minato.config.js`.

### Example configuration

```javascript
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

### Configuration reference

| Option | Type | Default | Description |
|---|---|---|---|
| `session.directory` | `string` | `"./sessions"` | Authentication storage directory. |
| `session.usePairingCode` | `boolean` | `false` | Enables pairing-code authentication when supported by the implementation. |
| `autoFollow.newsletters` | `boolean` | `false` | Enables optional newsletter auto-follow functionality. |
| `channelReact` | `boolean` | `false` | Enables optional channel reaction functionality. |

### Newsletter auto-follow

Newsletter auto-follow is strictly opt-in.

```javascript
export default {
  autoFollow: {
    newsletters: true
  }
};
```

The feature remains disabled unless explicitly enabled.

#### Environment variable

You can configure deployment-specific newsletter settings using:

```env
MINATO_NEWSLETTERS=
```

Keep the value in your runtime environment rather than hardcoding private configuration into published source files.

The accepted value and parsing behavior should match the implementation of your installed package version.

### Channel reactions

Channel reactions are also opt-in.

```javascript
export default {
  channelReact: true
};
```

Keep this setting disabled if your application does not require channel reaction functionality.

---

## ✦ Examples

The repository includes example applications demonstrating different integration approaches.

| Example | Description |
|---|---|
| `examples/headless-pair.js` | Headless authentication and pairing workflow. |
| `examples/express-server.js` | Express server integration. |
| `examples/telegram-pair-bot.js` | Telegram-based pairing workflow integration. |

### Running examples

Clone the repository:

```bash
git clone https://github.com/minatotech/minato-baileys.git
```

Enter the project directory:

```bash
cd minato-baileys
```

Install the required dependencies:

```bash
npm install
```

Run an example:

```bash
node examples/headless-pair.js
```

Other examples:

```bash
node examples/express-server.js
```

```bash
node examples/telegram-pair-bot.js
```

Make sure the dependencies and required environment variables for each example are configured before running it.

---

## ✦ Package Exports

Minato Baileys provides dedicated subpath exports.

| Export | Import |
|---|---|
| Main | `@minatotechx/minato-baileys` |
| Configuration | `@minatotechx/minato-baileys/config` |
| Session Manager | `@minatotechx/minato-baileys/session-manager` |

### Main package

```javascript
import {
  makeWASocket,
  useMultiFileAuthState,
  SessionManager
} from "@minatotechx/minato-baileys";
```

### Configuration module

```javascript
import * as config from "@minatotechx/minato-baileys/config";
```

### Session manager module

```javascript
import { SessionManager } from "@minatotechx/minato-baileys/session-manager";
```

Refer to the package exports and installed version for the exact named exports available in each module.

---

## ✦ Security & Best Practices

WhatsApp authentication data is sensitive. Protect it accordingly.

**Recommended practices:**

1. Never commit authentication directories to GitHub.
2. Never publish session credentials to npm.
3. Store private configuration in environment variables.
4. Never expose authentication data through public HTTP endpoints.
5. Keep API credentials out of client-side JavaScript.
6. Use separate authentication directories for independent sessions.
7. Validate incoming application requests.
8. Keep your Node.js runtime and dependencies updated.

### Recommended `.gitignore`

```gitignore
# Authentication and session data
sessions/
auth/
auth_info/
creds.json/

# Environment variables
.env
.env.*
!.env.example

# Dependencies
node_modules/

# Debug logs
npm-debug.log*
*.log
```

### Environment example

Create a `.env.example` file containing only non-secret configuration keys:

```env
WHATSAPP_PHONE=
MINATO_NEWSLETTERS=
```

Never include real credentials or private session information in this file.

---

## ✦ Underlying Technology

Minato Baileys is built around:

- **[Baileys](https://github.com/WhiskeySockets/Baileys)** — The underlying WhatsApp Web API library.
- **[Node.js](https://nodejs.org/)** — JavaScript runtime.
- **[npm](https://www.npmjs.com/)** — Package distribution.

Minato Baileys is an independent wrapper and is not an official WhatsApp product.

---

## ✦ Documentation & Resources

| Resource | Link |
|---|---|
| Official Documentation | [minato-baileys.vercel.app](https://minato-baileys.vercel.app) |
| npm Package | [@minatotechx/minato-baileys](https://www.npmjs.com/package/@minatotechx/minato-baileys) |
| GitHub Repository | [minatotech/minato-baileys](https://github.com/minatotech/minato-baileys) |
| Upstream Baileys | [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) |
| Node.js | [nodejs.org](https://nodejs.org/) |

---

## ✦ Contributing

Contributions, bug reports, suggestions, and improvements are welcome.

If you discover a bug or want to suggest an improvement:

1. Check the existing repository issues.
2. Open an issue describing the problem or proposed change.
3. Provide reproducible examples when reporting bugs.
4. Submit a pull request with a clear explanation of your changes.

Please keep contributions focused, readable, and compatible with the project's supported Node.js version.

---

## ✦ License

This project is licensed under the **MIT License**.

Copyright © 2026 **LORD MINATO**.

See the [LICENSE](https://github.com/minatotech/minato-baileys/blob/main/LICENSE) file for the complete license text.

---

## ✦ Credits

**Minato Baileys**

Designed, developed, and maintained by:

### LORD MINATO

- GitHub: [@minatotech](https://github.com/minatotech)
- npm: [@minatotechx](https://www.npmjs.com/~minatotechx)
- Package: [@minatotechx/minato-baileys](https://www.npmjs.com/package/@minatotechx/minato-baileys)

Built with dedication for the WhatsApp developer community.

<p align="center">
  <strong>MINATO BAILEYS</strong>
  <br>
  <sub>Modern integrations. Organized sessions. Developer freedom.</sub>
  <br><br>
  <a href="https://minato-baileys.vercel.app">Documentation</a>
  ·
  <a href="https://github.com/minatotech/minato-baileys">Source Code</a>
  ·
  <a href="https://www.npmjs.com/package/@minatotechx/minato-baileys">npm</a>
</p>
