# Printer Services (`PrintServices.exe`)

Local Windows printing service (`1.0.0.0`) by **Cyberzilla Dev ([github.com/cyberzilla](https://github.com/cyberzilla))** - companion host for the **Printer Services** Browser Extension (Edge / Chrome).

Supports silent direct printing from authorized web applications to:
- **Windows Printers (GDI Driver)** - PDF documents, structured JSON documents, receipts, barcodes (`Code128`, `Code39`, `EAN-13`, `EAN-8`, `UPC-A`, `ITF`), and QR codes
- **Thermal / Label / Dot-Matrix Printers (`WinSpool RAW`)** - `ESC/POS`, `ZPL`, `TSPL`, `ESC/P`, and raw passthrough
- **Network TCP (`:9100`)** & **Serial (`COM` port)** printers

---

## Quick Installation (Windows 10 / 11 x64)

1. Download **`PrintServices.exe`** from [Releases](https://github.com/cyberzilla/PrintServices/releases/latest).
2. Double-click **`PrintServices.exe`** and confirm **Yes** on the Windows Service installation prompt (Auto-Start on `127.0.0.1:18765`).
   - *(Tip: To uninstall or stop later, double-click `PrintServices.exe` again or run `PrintServices.exe --uninstall-service`.)*
3. Open the **Printer Services** Chrome Extension popup - status will switch automatically to **Listening**.

---

## Licensing & Auto-Trial

- **Auto-Trial (Built-in):** Includes **50 free prints** out of the box with no serial key required.
- **Paid Plans:** Hardware-bound offline serial keys (`PS1-...`) for **Monthly (30 days)**, **Custom timed durations**, **Annual (365 days)**, or **Permanent (Lifetime)**.
- **Activation:**
  1. Copy your **Device Machine ID** (`PSHW-XXXX-XXXX-XXXX-XXXX`) from the Extension **Settings** tab (or run `PrintServices.exe --machine-id`).
  2. Activate your serial key directly in **Extension -> Settings -> License & Activation**, or via CLI:
     ```powershell
     PrintServices.exe --activate "PS1-..."
     ```

---

## License FAQ

1. **What is free out of the box?**
   `PrintServices.exe` includes a built-in **50-print Auto-Trial** with no login, account, or serial key required.
2. **How do I get a paid Serial Key (`PS1-...`)?**
   1. Install and run `PrintServices.exe` on your Windows PC, then copy your **Device Machine ID** (`PSHW-XXXX-XXXX-XXXX-XXXX`) from **Extension -> Settings -> License & Activation** (or run `PrintServices.exe --machine-id`).
   2. Choose your preferred plan: **Monthly (30 days)**, **Custom timed duration**, **Annual (365 days)**, or **Permanent (Lifetime)**.
   3. Send your **Device Machine ID** and selected plan to order a serial key:
      - **WhatsApp:** [+62 823-5055-0603](https://wa.me/6282350550603) (`+6282350550603`)
      - **Email:** [abydzakiyyah@gmail.com](mailto:abydzakiyyah@gmail.com)
   4. Once you receive your `PS1-...` key, paste it into **Extension -> Settings -> License & Activation -> Activate** (or run `PrintServices.exe --activate "PS1-..."`).
3. **Can one serial key be used on multiple PCs?**
   No. Each serial key is cryptographically bound offline to one PC's **Device Machine ID** (`PSHW-...`). Separate PCs require separate serial keys.
4. **Does license activation require an internet connection?**
   No. Verification uses offline ECDSA P-256 cryptography built into `PrintServices.exe` — it works on offline or isolated LAN systems.
5. **What happens when Auto-Trial or a timed license expires?**
   Printing returns `TRIAL_EXHAUSTED` or `LICENSE_EXPIRED` while keeping all settings, whitelists, and print history intact. Activating a new or renewal serial key resumes printing immediately.
6. **Will reinstalling `PrintServices.exe` or updating the extension reset my license?**
   No. License and Auto-Trial quota state are preserved locally inside Windows DPAPI-sealed storage (`%ProgramData%\PrintServices\license.dat` and local vault entries). *(On timed plans, keep the Windows system date/time accurate to avoid `LICENSE_CLOCK_TAMPERED`.)*

---

## CLI Reference

```text
PrintServices.exe                      Interactive Install / Manage Windows Service
PrintServices.exe --install-service    Install & start Windows Service (Auto-Start)
PrintServices.exe --uninstall-service  Stop & remove Windows Service
PrintServices.exe --status             Show Windows Service & listener port status (JSON)
PrintServices.exe --console            Run HTTP/WebSocket server in foreground console
PrintServices.exe --port <number>      Override localhost port (default: 18765)
PrintServices.exe --lang <en|id>       Set UI/response language (default: en)
PrintServices.exe --machine-id         Print hardware Machine ID (PSHW-...)
PrintServices.exe --license-status     Show current license & remaining quota (JSON)
PrintServices.exe --activate <serial>  Activate timed, Annual, or Permanent serial key
PrintServices.exe --deactivate         Remove active serial (preserves used trial count)
PrintServices.exe --version            Show version
```

- **Local Health Check & Demo Dashboard:** `http://127.0.0.1:18765/` and `http://127.0.0.1:18765/health`

---

## Privacy & Release Package

- **Privacy Policy:** Included in [PRIVACY_POLICY.md](./PRIVACY_POLICY.md) - 100% local loopback operation with zero external telemetry or data collection.
- **Included Files:** `PrintServices.exe`, `Readme.md`, and `PRIVACY_POLICY.md`.

---

## Release Integrity

- **File:** `PrintServices.exe`
- **Version:** `1.0.0.0` (Windows x64)
- **Config:** `Release`
- **Size:** `758,784` bytes
- **SHA-256:** `412974F44B895AE9F96919ED0D8DA2F7DBCB5FB1CDC08FC976209A06ED33CA63`

Verify in PowerShell:
```powershell
Get-FileHash .\PrintServices.exe -Algorithm SHA256
```
