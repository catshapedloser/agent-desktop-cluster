# DIY Agent Stack

Run jobs across one to seven Linux machines and watch their desktops in a browser. Your agent talks to a local Model Context Protocol (MCP) server. The server reaches each worker over SSH.

[Offline demo](#try-the-offline-demo) · [Connect a host](AIAGENT_SETUP.md) · [Features](docs/FEATURE_STATUS.md)

## Try the offline demo

Use a Debian-based Linux host with Python 3.11 or newer and a working systemd user manager. From the repository root, create a virtual environment and install the desktop and MCP components.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[mcp,desktop]'
```

Run the offline tests, then launch Desktop Studio with simulated screens.

```sh
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/diy-stack viewer --fixture
```

Open the loopback URL printed in your terminal. You should see a sample desktop with no connected host. The demo sends no input. Keep the URL private because it contains a temporary viewer key.

If you have Node.js 18 or newer, run `node tests/test_motion.mjs` to check cursor behavior. The Python stack runs without Node.js.

## What you can control

| Task | How it works |
| --- | --- |
| Run jobs | Dispatch up to four ordinary requests at once. Inspect bounded output and persistent receipts. Jobs never replay automatically. |
| Coordinate work | Reserve a host for one agent. Reservations coordinate trusted agents and provide no isolation. |
| Watch desktops | View fresh X11 screenshots or use authenticated noVNC. Screenshots and native input start disabled. |
| Take control | Pause agents from the viewer. You decide when they resume. Input grants expire and focus checks guard each action. |
| Stage a login | Unlock Bitwarden privately on the host. The CLI stages fields as short-lived, single-use references. Automated typing requires a separately reviewed origin and focus adapter. |

Input cancellation has a separate channel for up to four requests. See [media and passkeys](docs/MEDIA_AND_PASSKEYS.md) for limits on Together mode, audio, video and passkeys. Workers in this release run on Linux only.

## Connect a real machine

**An agent with `machine_start` can run shell commands as the configured Linux user.** Only connect agents you trust. A process running as that user can access the same files, including vault runtime files. Use a dedicated account or a reviewed broker if you need isolation.

1. Check [host requirements](docs/HOST_SETUP.md). Debian x86-64 and Raspberry Pi OS ARM64 are intended targets. Keep the first setup separate from services you depend on.
2. Follow the [setup guide](AIAGENT_SETUP.md) to create private configs, verify SSH trust and register the local server over standard input and output.
3. Run the [acceptance checks](docs/ACCEPTANCE.md) on your own hardware before granting input. The [offline test results](docs/TEST_EVIDENCE.md) cover simulated hosts.

Enter secrets on the host or in the official vault interface. Keep passwords, session data, browser profiles and account exports out of prompts and the repository. Review screenshots and command output before sharing them.

You control desktop startup, vault login, input grants and approval for consequential actions. Installation creates no persistent service and leaves firewall, DNS and login settings unchanged. No cloud account or public HTTP endpoint is required.

[Operations and rollback](docs/OPERATIONS.md) · [Security](SECURITY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [MIT license](LICENSE)
