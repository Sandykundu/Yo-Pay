# Yo Payout (#01) — Live Website + Auto-Update (OTA) APK Architecture

## How This Works (Zero Re-Install Updates!)
1. **`website/` Folder (Your Central Live Website):**
   - Upload all files inside `website/` (`index.html`, `version.json`, `manifest.json`, `icons/`, and `backend/bankupg_bridge.php`) to your hosting/domain (e.g., Hostinger, Vercel, Netlify, or cPanel).
   - It has the exact same `#01` Dark Emerald interface, custom `Y₹P` logo, 20 live orders connected to BankUPG Gateway, Live Bank Settlements feed, complete Profile tab, and 5-tap Stealth Admin Console (`998877`).
2. **`apk_wrapper/` Folder (Your Android APK Wrapper):**
   - Open `apk_wrapper/capacitor.config.json` and `apk_wrapper/config.xml` and replace `https://YOUR-LIVE-WEBSITE-DOMAIN.com` with your actual live website domain.
   - Compile `apk_wrapper/` into an `.apk` once (via VoltBuilder or Android Studio).
3. **Instant Future Updates:**
   - Whenever you edit `website/index.html` on your hosting and bump `"version"` in `website/version.json` (e.g., `"1.0.1"`), every installed Android APK automatically detects the update and loads your new code immediately!
