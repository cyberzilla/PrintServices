# Privacy Policy — Printer Services

**Last Updated:** December 8, 2026  
**Publisher:** Cyberzilla Dev ([https://github.com/cyberzilla](https://github.com/cyberzilla))  
**Applies To:** Printer Services Browser Extension (Microsoft Edge & Google Chrome, Manifest V3) and the optional local Windows Companion Service (`PrintServices.exe`)

## 1. Overview
Printer Services enables explicitly authorized web applications (such as POS, clinic, ERP, warehouse, and queue systems) to send silent print jobs directly from Microsoft Edge or Google Chrome to local Windows printers, network TCP (`:9100`) printers, and serial (`COM`) printers via the local **PrintServices** Windows Service (`PrintServices.exe`).

## 2. Information We Do Not Collect (Zero Telemetry)
- **No external analytics, tracking, or profiling:** Printer Services does **not** collect, monitor, track, rent, or sell your browsing history, page DOM content, cookies, credentials, personally identifiable information, or printed document contents to Cyberzilla Dev or any third party.
- **No remote code execution:** All JavaScript and UI assets required for the extension to function are bundled directly inside the signed extension package.
- **No silent background updates or telemetry calls:** The extension never sends usage metrics, crash dumps, or heartbeat pings to external servers.

## 3. Data Stored and Processed Strictly Locally
All configuration and runtime data remain on your own device:

- **Extension Settings (`chrome.storage.local`):**
  - Local service port (`127.0.0.1`, default `18765`), interface language (`en`/`id`), theme, default printer name, transport mode (`auto`, `gdi`, `spooler`, `tcp`, `serial`), protocol, TCP/serial target parameters, override flag, temporary archive settings (`saveTemporary`, `tempSaveDir`, `tempRetentionMinutes`), progress dialog and popup close preferences, sync status (`pendingConfigPush`), last blocked hostname indicator (`lastBlockedDomain`), and your user-managed domain whitelist (`allowedDomains`, defaulting to `localhost` and `127.0.0.1`).
- **Recent Print Job History (`jobHistory`):**
  - Up to the **30 most recent** local job records (`id`, `time`, `stage`, `ok`, `error_code`, `message`, `printer`, `bytes_written`, `pages`, `doc_name`, and optional local `temp_file`/`output_file` path), stored only in `chrome.storage.local` to render the extension **History** tab.
- **Print Payloads (`PDF`, `JSON`, `RAW`) & Explicitly Requested Document URLs:**
  - Print payloads from authorized pages are transmitted strictly over local loopback (`ws://127.0.0.1:<port>/ws`) to the user-installed `PrintServices.exe` service on the same Windows machine.
  - If an authorized page explicitly instructs Printer Services to print a document by URL (`source: "url"`), `PrintServices.exe` fetches only that requested `http://` or `https://` URL (with any web-app-provided headers) directly from its destination server using Windows `WinHTTP`. Requests are never routed through Cyberzilla Dev servers.
- **Optional Temporary Print Archive:**
  - Disabled by default (`saveTemporary: false`). Files are saved to your local folder only when you explicitly turn on *Save Temporary* in Settings, and automatically cleaned based on your configured retention interval.
- **Offline License & Auto-Trial State (`PrintServices.exe`):**
  - Serial keys (`PS1-...`), hardware Machine IDs (`PSHW-...`), and Auto-Trial print counters are processed and sealed offline on Windows using DPAPI (`%ProgramData%\PrintServices\license.dat` and local Windows Registry/vault entries) without external activation or phone-home servers.
  - Webpages on whitelisted domains never receive your serial key or Machine ID; only non-identifying license quota/tier status (`valid`, `tier`, `status_code`, usage counts, and expiry summary) is returned via `window.PrintServices`.

## 4. Browser Permissions Explained
- **`storage`:** Stores extension settings, allowed domains whitelist, and up to 30 recent local job summaries in `chrome.storage.local`.
- **`activeTab`:** Reads only the currently active browser tab's URL/hostname—and only at the moment you click **Allow Active Tab Domain** in the Whitelist tab. It is never used to inspect background tabs or browsing history.
- **`http://127.0.0.1/*` (Host Permission):** Allows the extension background service worker to run local `/health` checks and open a loopback WebSocket bridge (`ws://127.0.0.1:<port>/ws`) to `PrintServices.exe`.
- **Content Scripts (`http://*/*`, `https://*/*`, `file:///*`):** Broad URL matching is required so users can authorize custom intranet, LAN, localhost, self-hosted ERP/POS web domains, or local `file://` print templates without modifying the extension package. The content script does **not** scrape page content or track visits; it exposes only the explicit `window.PrintServices` messaging bridge and optional Shadow-DOM print progress dialog, while the background service worker denies all unwhitelisted origins with `DOMAIN_NOT_ALLOWED`.
- **User-Initiated External Links:** Clicking **Download PrintServices.exe** or **All Releases** inside the extension popup opens GitHub Releases (`https://github.com/cyberzilla/PrintServices/releases/latest`) only when clicked by the user.

## 5. Companion Windows Service (`PrintServices.exe`)
Because browser extensions cannot access Windows GDI, WinSpool `RAW`, or serial `COM` ports directly, users separately download and install `PrintServices.exe`. It binds strictly to `127.0.0.1`, restricts WebSocket/print origin headers to extension origins (`chrome-extension://` and `extension://`), stores synced settings in local `config.json`, and sends print data only to the Windows printer, local TCP `:9100` printer, or `COM` port selected for the job.

## 6. Third-Party Disclosure & Limited Use
We do **not** sell, rent, transfer, or disclose any user data to third parties, advertisers, or data brokers. Data accessed or stored locally by Printer Services is used solely to perform the local printing workflow requested by the user and is **never** used for targeted advertising, behavioral profiling, credit evaluation, or AI/ML model training.

## 7. User Control, Retention & Data Deletion
You retain full local control and can delete stored data at any time:
- **Clear Print History:** Click **Clear** in the Extension Popup **History** tab.
- **Revoke Domain Access or Reset Preferences:** Remove domains in **Whitelist**, or click **Reset to Defaults** in **Settings**.
- **Delete Temporary Archives:** Disable *Save Temporary* and click **Clean Temporary Folder Now** (or remove the temporary folder on disk).
- **Uninstall Completely:** Remove the extension from Microsoft Edge (`edge://extensions`) or Google Chrome (`chrome://extensions`) to erase `chrome.storage.local`, and uninstall `PrintServices.exe` via **Windows Settings -> Installed Apps** or by running `PrintServices.exe --uninstall-service`.

## 8. Policy Updates
Any updates to this Privacy Policy will be published with an updated **Last Updated** date alongside future releases.

## 9. Contact
- **Publisher:** Cyberzilla Dev
- **GitHub:** [https://github.com/cyberzilla](https://github.com/cyberzilla)
- **Releases & Support:** [https://github.com/cyberzilla/PrintServices/releases/latest](https://github.com/cyberzilla/PrintServices/releases/latest)
