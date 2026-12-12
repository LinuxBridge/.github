# Compatibility List

This document tracks the status of every application and game ported under the **LinuxBridge Project**.

**Status legend:**

- 🟢 **Working** — runs out of the box
- 🟡 **Partial** — runs with known issues (see notes)
- 🔴 **Broken** — does not currently run
- 🔵 **Native** — recompiled or rewritten for Linux

---

## Games

| App | Status | Method | Repo Link |
|-----|--------|--------|-------|
| Minecraft Bedrock Edition | 🟢 Working | Native launcher, WineGDK, umu-launcher, and Xodus. |  Repo Link: [freebel-launcher](https://github.com/LinuxBridge/freebel-launcher) |

### Minecraft Bedrock Edition

- **Status:** 🟢 Working
- **Method:** Native launcher, WineGDK, umu-launcher, and Xodus.
- **Repo Link:** [freebel-launcher](https://github.com/LinuxBridge/:freebel-launcher)

**About**

Minecraft Bedrock Edition runs on Linux via **freebel-launcher**, a dedicated open-source launcher maintained under the LinuxBridge Project. It handles downloading, updating, and launching Bedrock Edition without requiring Wine.


**Requirements**

- A Linux distribution (Arch, Debian/Ubuntu, Fedora, etc.)
- A Microsoft account 
- Python

**Known issues**

- See the [freebel-launcher issue tracker](https://github.com/LinuxBridge/freebel-launcher/issues) for the latest known issues.

---

## Applications

_No applications ported yet. Check back soon._

---

## Contributing a compatibility entry

When you add a new port, include a row in the relevant table above and a short section with install/run instructions. Use the status legend at the top of this file.
