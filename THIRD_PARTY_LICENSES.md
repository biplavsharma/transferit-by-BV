# Third-Party Licenses

`transferit-by BV` includes the following open-source components:

## Bundled Open-Source Wireless AirDrop Engine (GPL-2.0)
- **NekoDrop (`nekodrop-engine.exe`)** — **GPL-2.0 License**
  - Upstream source: https://github.com/zheznanohana/nekodrop
  - Bundled in `resources/airdrop/nekodrop-engine.exe` with full upstream license texts preserved in `resources/airdrop/licenses/`.
  - Note: Redistribution of GPL-2.0 / GPL-3.0 components carries copyleft obligations under the GNU General Public License (source code must be made available to recipients).
- **Related upstream notices included in `resources/airdrop/licenses/`:**
  - `nekodrop-GPL-2.0.txt`
  - `awdld-GPL-3.0.txt`
  - `airdrop-engine-MIT.txt`
  - `owly-airdrop-MIT.txt`
  - `winawdl-MIT.txt`
  - `wintun.txt`
  - `iwlwifi-firmware.txt` / `mediatek-firmware.txt` / `rtlwifi-firmware.txt` / `qca-wcn7850-firmware.txt`

## Bundled Permissive Runtime Dependencies
- **Electron** — MIT License (`https://github.com/electron/electron`)
- **React & React DOM** — MIT License (`https://github.com/facebook/react`)
- **Lucide React** — ISC License (`https://github.com/lucide-icons/lucide`)
- **sql.js** — MIT License (`https://github.com/sql-js/sql.js`)
- **qrcode** — MIT License (`https://github.com/soldair/node-qrcode`)

## Build & Dev Dependencies
- **Vite** — MIT License
- **TypeScript** — Apache-2.0 License
- **Tailwind CSS** — MIT License
- **electron-builder** — MIT License

## External (Not Bundled) System Services
- **Apple Mobile Device Service / iTunes** — Proprietary Apple software (user-installed).
- **NekoDropService kernel-proxy driver (`winawdl_regproxy`)** — Installed via NekoDrop setup for direct Wi-Fi radio handoff to `awdl0`.
