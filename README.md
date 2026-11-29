# Yachi — Retro Web Terminal

A personal portfolio presented as a retro-style terminal. The site combines a
static HTML/CSS interface, an interactive JavaScript command line, browser
information tools, and educational Python cryptography demonstrations that run
in the browser.

**Live site:** [Yachi Web Terminal](https://yachi-qwq.github.io/aboutme/)

> The site is a learning and portfolio project. Its cryptography and login
> examples are demonstrations only, not production security tools.

## Contents

- [Features](#features)
- [Terminal commands](#terminal-commands)
- [Cryptography demonstrations](#cryptography-demonstrations)
- [Local login demonstration](#local-login-demonstration)
- [Technology and architecture](#technology-and-architecture)
- [Run locally](#run-locally)
- [Repository layout](#repository-layout)
- [Limitations and security notes](#limitations-and-security-notes)

## Features

- Responsive, green-on-black terminal-inspired portfolio.
- Interactive command input with command suggestions, bold prompts, and
  `clear` / `cls` support.
- Short biography, skills overview, GitHub language-statistics image, and
  direct project links:
  - [Live-Camera-Recognition](https://github.com/Yachi-qwq/Live-Camera-Recognition)
  - [Lap-App](https://github.com/Yachi-qwq/Lap-App)
- Browser information display for values exposed by the current browser,
  including user agent, platform, language, time zone, screen size, selected
  hardware estimates, and WebGL renderer when available.
- Optional one-time location request through the browser's permission prompt.
- In-page cryptography playground with Python source and step-by-step results.
- In-memory login simulation that demonstrates password hashing without
  creating a real account or contacting a server.
- Footer interaction that reveals the `justflex.wat` source.

## Terminal commands

Enter `help` in the terminal to see the available commands.

| Command | Description |
| --- | --- |
| `help` | List available commands. |
| `about` | Display a short biography. |
| `projects` | Show links to selected GitHub projects. |
| `browser-info` | Display information the browser makes available to this page. |
| `browser-info location` | Ask the browser for a one-time device location. |
| `crypto-demo` | Open the cryptography playground. |
| `login-demo` | Open the local-only login and password-hashing simulation. |
| `clear` / `cls` | Clear the terminal output. |

The location command requires HTTPS or localhost and an explicit browser
permission grant. The coordinates are printed in the terminal only; this
command does not send or save them.

`browser-info` also does not save its results. Browser APIs may hide, reduce,
or change details such as device model, CPU architecture, memory, and GPU
renderer. A detected ad blocker is only a heuristic, not a definitive test.

## Cryptography demonstrations

Open the playground with `crypto-demo`, choose an operation, and enter sample
input. The output includes an explanation, execution timing, and the relevant
Python source. Do not enter sensitive data: the operations run in your browser,
but the examples are educational and some deliberately display keys or
intermediate values.

| Demo | Implementation | Important caveat |
| --- | --- | --- |
| Caesar cipher | Fixed shift of three for ASCII letters. | Easily broken; not secure encryption. |
| SHA-256 | Educational implementation using 32-bit operations and compression rounds. | A hash is one-way, not encryption; use a vetted library in real applications. |
| RSA signature | RSA-2048 with PSS padding and SHA-256 using the `cryptography` package. | Creates and verifies a signature; it does not encrypt. The temporary private key is discarded. |
| One-time pad | UTF-8 bytes XORed with a same-length key from Python's `secrets` module. | The demo reveals the key. A real pad must be secret, truly random, equal in length to the message, and never reused. |
| Repeating-key XOR | UTF-8 bytes XORed with a repeating user-provided key. | Repeated patterns leak information; not secure encryption. |
| Diffie–Hellman | Ephemeral values using RFC 3526 2048-bit MODP group 14. | Establishes a shared value but does not authenticate peers; vulnerable to man-in-the-middle attacks without authentication. |

The browser downloads the Pyodide runtime from jsDelivr on first use. The RSA
demo also downloads the Pyodide `cryptography` package when selected. The
application loads the selected Python source from the `crypto/` directory and
executes it locally in the browser.

## Local login demonstration

Run `login-demo` to open the account-creation and login UI. It generates a
random salt and derives a 256-bit PBKDF2-HMAC-SHA-256 verifier with 600,000
iterations using the Web Crypto API. The UI displays the salt and verifier as
hexadecimal and shows the implementation from `login-demo.js`.

This is **not authentication**:

- No server is contacted and no account exists outside the current page.
- Demo passwords must be 6–128 characters long.
- The demo account and verifier are held in memory and cleared when the panel
  is closed or the page is unloaded.
- The displayed hash is intentionally visible as a teaching aid.
- Never enter a real username or password.

## Technology and architecture

- **HTML** provides the page content, terminal, demos, and accessible form
  controls.
- **CSS** implements the retro palette, responsive layouts, and demo panels.
- **JavaScript modules** (`script.js` and `login-demo.js`) implement the
  command parser, browser API access, Pyodide integration, and login
  simulation.
- **Python** provides the cryptography examples under `crypto/`.
- **Pyodide** executes the cryptography examples in WebAssembly in the browser.
- **Web Crypto API** implements PBKDF2 in the local login simulation.
- **GitHub Actions** publishes the static
  website to GitHub Pages.

There is no application server, user database, PHP service, or Firebase
integration. GitHub Pages serves static files only.

## Run locally

Use a local HTTP server rather than opening `index.html` directly. JavaScript
modules, `fetch()`, and browser cryptography features work more consistently
over HTTP, and geolocation requires HTTPS or localhost.

With Python installed, run this from the repository root:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000/>. No Node.js package installation is needed.
The optional Pyodide runtime and RSA dependency are downloaded on demand.

## Repository layout

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml          # Build and deploy Pages
├── crypto/                    # Python cryptography demonstrations
│   ├── cesar.py
│   ├── sha256.py
│   ├── rsa_signature.py
│   ├── one_time_pad.py
│   ├── XOR.py
│   └── diffie_hellman.py
├── index.html                 # Main page and demo markup
├── script.js                 # Terminal and application behavior
├── login-demo.js             # In-memory login/PBKDF2 demonstration
├── styles.css                # Responsive retro terminal styles
├── justflex.wat              # Footer source shown by the footer interaction
└── README.md
```

## Limitations and security notes

- **No real login:** `login-demo` is purely educational and offers no account
  security or server-side identity.
- **No contact backend:** The static site has no private message submission
  service.
- **No global browser-information collection by the terminal:** `browser-info`
  reads values locally for display. The optional location command requires
  permission and does not submit the coordinates.
- **Third-party browser requests:** Pyodide and the RSA dependency are fetched from their CDNs
  when the corresponding cryptography demo is used. The GitHub language
  statistics image is also loaded from an external service.
- **Educational cryptography only:** The examples intentionally expose
  intermediate values and must not be used to protect real data.

For questions or project feedback, open an issue in the
[GitHub repository](https://github.com/Yachi-qwq/Yachi-qwq).
