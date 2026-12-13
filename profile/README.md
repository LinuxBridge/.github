<img width="400" height="300" alt="linuxbrige" src="https://github.com/user-attachments/assets/655a85a9-dc7f-42ce-974a-6c9cb27c15a7" />

# LinuxBridge Project

> Porting Windows apps to Linux

**LinuxBridge** is an open-source project to port and run Windows games and applications on Linux. The goal is simple: **if it runs on Windows, it should run on Linux.**


[LinuxBridge Website](https://linuxbridge.rf.gd)

---

## How It Works

LinuxBridge uses a layered approach depending on the app:

| Method | When we use it | Example |
|--------|----------------|---------|
| **Wine / Proton** | Most Windows apps and games | Direct `.exe` compatibility |
| **DXVK / VKD3D** | DirectX 9–12 titles | Translating DX to Vulkan |
| **Native ports** | When source is available | Recompiling for Linux |
| **Wrappers** | Legacy or stubborn apps | Custom launch scripts |
| **Waydroid** | Android builds of apps | Running android build |
| **Xodus** | Windows GDK Games | Downloading and Decrypting with Xodus|

---

## Compatibility Status

Each port is tagged with a status:

- 🟢 **Working** — runs out of the box
- 🟡 **Partial** — runs with known issues (see NOTES.md)
- 🔴 **Broken** — does not currently run
- 🔵 **Native** — recompiled or rewritten for Linux

See the full list in [docs/compatibility.md](docs/compatibility.md).

---

## Contributing

We welcome contributions of all sizes.

1. Fork the repo
2. Create a branch: `git checkout -b port/my-app`
3. Add your port under `apps/` or `games/`
4. Include a `manifest.yaml`, `install.sh`, and `NOTES.md`
5. Open a pull request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting.

---

## License

LinuxBridge is released under the **MIT License**. Individual ports carry the **MIT License**

---

## Acknowledgements

Without these wonderful project, LinuxBridge wouldn't exist

- [Wine](https://www.winehq.org/)
- [Proton](https://github.com/ValveSoftware/Proton)
- [DXVK](https://github.com/doitsujin/dxvk)
- [VKD3D](https://github.com/HansKristian-Work/vkd3d-proton)
- [Lutris](https://lutris.net/)
- [Bottles](https://usebottles.com/)
- [Xodus](https://github.com/xodus-gaming)
- [Waydroid](https://gtihub.com/waydroid)
- [WineGDK](https://github.com/Weather-OS/WineGDK)

---

## AI Usage

AI is used in our ports to help us. 
*just warning you*
