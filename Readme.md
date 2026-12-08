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
- **Size:** `750,080` bytes
- **SHA-256:** `1177BF593D360EE83EF022E1CB4179453AAB1B8C81F0F032F698D70F08CC9E77`

Verify in PowerShell:
```powershell
Get-FileHash .\PrintServices.exe -Algorithm SHA256
```
