SAHIL'S WALLET — iPhone PWA starter

This is a browser-based prototype, not a native iOS app.

Included:
- Luxury monochrome interface
- Encrypted local vault using WebCrypto AES-GCM (256-bit) with PBKDF2 password derivation
- Cards and front/back images stored in browser IndexedDB on this device
- Online: add and view; offline: view only
- Service worker shell cache for offline opening after first successful online visit

Important limitations:
- This app does NOT currently provide Face ID / passcode integration. Use a strong wallet password.
- The app has not been security audited. Do not use real Aadhaar/PAN/bank documents until professionally reviewed.
- Never store CVV, PIN, OTP, passwords or payment credentials.
- Data is browser-local. Clearing Safari website data, deleting the browser profile, or losing the phone can erase it. No cloud backup/sync is provided.
- To install as a Home Screen web app, it must be hosted from an HTTPS origin. Opening index.html directly from Files is not enough for service worker/offline PWA support.
- Hosting the static app files does not upload wallet contents; the app code is served by the host, while vault records remain in local IndexedDB. Use a trusted static host and understand that host can change served code.
- For strongest privacy and biometric security, a native iOS app with audited encryption and Keychain/LocalAuthentication is preferable and requires an Xcode build environment.

Setup:
1. Host index.html, sw.js and manifest.json together on a trusted HTTPS static host.
2. Open the HTTPS URL in Safari on iPhone while online.
3. Create a strong wallet password.
4. Use Share > Add to Home Screen.
5. Reopen once online so the service worker can cache the app shell; then test airplane mode.
