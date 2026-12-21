# WorkInYourSpace — Official Releases

**WorkInYourSpace** (`io.github.woiysdev.workinyourspace`) is a zero-internet, privacy-first Android focus launcher. It declares **no `INTERNET` permission** and works 100% offline with no accounts, ads, or cloud tracking.

## Download & Automatic Updates

### Option 1: Obtainium (Recommended for auto-updates)
If you use [Obtainium](https://github.com/ImranR98/Obtainium), tap the link below to add WorkInYourSpace in one step:

**[Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22io.github.woiysdev.workinyourspace%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fwoiys-dev%2Fwoiys-releases%22%2C%22author%22%3A%22woiys-dev%22%2C%22name%22%3A%22WorkInYourSpace%22%7D)**

*(Manual fallback: Open Obtainium → **Add App** → paste `https://github.com/woiys-dev/woiys-releases` → **Add** → **Install**.)*

### Option 2: Direct APK
Download `workinyourspacev1.0.apk` from the **[Latest Release](https://github.com/woiys-dev/woiys-releases/releases/latest)** page.

---

## Important Sideloading Notes

### 1. Play Protect warning ("App blocked to protect your device")
Because WorkInYourSpace uses Notification Access and is distributed outside Google Play, Play Protect may block direct browser/file-manager installs (especially in India). You can install safely via any of these methods:
- **Temporary toggle:** Turn off **Play Store → Profile → Play Protect → Settings → Scan apps with Play Protect**, install the APK, then turn it back on immediately.
- **ADB:** Connect to a PC (or use Wireless Debugging) and run `adb install workinyourspacev1.0.apk`.
- **Obtainium + Shizuku:** Allows smooth, silent installs and updates without Play Protect blocking.

### 2. Greyed-out Notification Access ("Restricted setting") on Android 13–16
Android disables Notification Access by default for sideloaded APKs:
1. Tap the greyed-out **Notification Access** toggle once so the popup appears.
2. Open **App info** for WorkInYourSpace → tap **⋮** (top right) → **Allow restricted settings**.
3. Return and turn on **Notification Access**.

---

## Verification
Every release APK is signed with the same `woiys-release` certificate. Always verify the SHA-256 hash listed in each release's notes before installing.

## Permissions (Strictly On-Device)
- **Usage Access:** Detects the active app locally to enforce Timebox focus locks.
- **Notification Access:** Silences distracting alerts during active focus sessions.
- **Display Over Other Apps:** Shows floating focus timers and the Emergency Peek overlay.
- **No `INTERNET` permission:** Data never leaves your device.

## Support & Pro Keys
Free tier includes up to 2 workspaces and 1 Emergency Peek per Timebox.  
Website: https://woiys-dev.github.io  
Support: woiys.dev@gmail.com
