# 🛡️ RKP & Keybox Monitor

**Created by `-=Rooney=-`**

A universal, ultra-lightweight root module with a 19-language WebUI and an automated Android background notification service to monitor your active `keybox.xml` / RKP certificate, Play Integrity status, and Google Play Protect certification.

---

## ✨ Key Features

### 📊 1. Real-Time Local Status Dashboard (Zero API Drain)
* **3 Play Integrity Indicators:** Displays `MEETS_BASIC_INTEGRITY`, `MEETS_DEVICE_INTEGRITY`, and `MEETS_STRONG_INTEGRITY` using local system caches without sending any background requests to Google servers (zero keybox wear).
* **Play Protect Shield (`🛡️`):** Instantly shows whether your device is certified in the Google Play Store.
* **Certificate & Vendor Inspector:** Parses `/data/adb/tricky_store/keybox.xml` to display:
  * **Vendor / Issuer:** Detects Xiaomi, OnePlus / Oppo, Google / Pixel, Motorola, and more.
  * **Certificate Type:** Distinguishes short-lived **RKP** chains from long-term **Static Factory Keyboxes**.
  * **Details & Countdown:** Shows the `DeviceID` source, Serial Number, exact validity dates, and live remaining countdown.

### 🌐 2. Manual Server Check Tab (Strictly On-Demand)
* **Google CRL Revocation Check:** Queries Google's official revocation status list (`https://googleapis.com`) strictly when you tap the button.
* **On-Demand Server Integrity Sync:** Manually triggers server-side Play Integrity / Play Protect verification only on button press.
* **Quick Shortcut:** One-tap button to open Google Play Store's Play Protect certification screen.

### ⏰ 3. Smart Scheduler & Quiet Hours (`service.sh`)
* **5 Independent Notification Channels:** Sends separate native Android status-bar notifications (`cmd notification post`) for:
  1. **Keybox / RKP Expiration** (24-hour advance warning + expired alert)
  2. **Basic Integrity** status changes
  3. **Device Integrity** status changes
  4. **Strong Integrity** status changes
  5. **Play Protect Certification** status changes
* **Customizable Schedule:** Toggle background monitoring ON/OFF, choose an hourly interval (`1h–24h`) or two exact daily check hours (default `09:00` and `18:00`), and configure a night **Quiet Hours / Do Not Disturb** window (default `22:00 – 08:00`) where alerts are held until morning.

### 🌍 4. Multi-Language WebUI
* Supports **19 languages** (including English, Hungarian, Serbian, Croatian, German, Russian, Chinese, Japanese, Korean, Arabic with RTL support, and more) with automatic `localStorage` language persistence.

---

## 📱 Compatibility

* **Root Solutions:**
  * **KernelSU** & **KernelSU Next** (native WebUI support)
  * **APatch** (native WebUI support)
  * **Magisk / Kitsune Mask** (background service works out of the box; install [KsuWebUIStandalone](https://github.com) to open the WebUI)
* **Companion Modules:** Works seamlessly alongside **TrickyStore**, **AlwaysStrong (Injected)**, or **Play Integrity Fork**.

---

## 🚀 Installation

1. Download **`RKP_Keybox_Monitor_v1.0.zip`** from the [Releases](https://github.com) page.
2. Flash the `.zip` module in **KernelSU Next / KernelSU / APatch / Magisk**.
3. **Reboot** your device.
4. Open the **WebUI** from your root manager to inspect your active certificate and customize your notification schedule.
