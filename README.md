# JSD Advanced Secret Calculator

A static, mobile-friendly calculator with a locally encrypted private notes vault.

## Features
- Calculator with basic and scientific operations
- HIDE trigger opens first-time setup or unlock
- Three-factor vault unlock: PIN + 9-dot pattern + recovery answer
- AES-GCM encrypted notes; PBKDF2-SHA-256 key derivation (310,000 iterations)
- Five failed attempts trigger a 60-second lockout
- Automatic lock after 2 minutes of inactivity
- GST and EMI mini-calculators
- Data stays in this browser's localStorage; it is not uploaded to GitHub

## GitHub Pages deployment
1. Create a GitHub repository named `jsd-advanced-calculator`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for the Pages deployment and open the URL shown in Settings → Pages.

## Important security notes
- Use the HTTPS GitHub Pages URL. Web Crypto requires a secure context.
- PIN, pattern, and recovery answer are all required to derive the encryption key. If all are forgotten, encrypted notes cannot be recovered.
- Lockout and local browser storage are deterrents, not tamper-proof server-side security. A user with developer tools or control of the browser profile may alter local app state.
- Biometric/passkey authentication is intentionally not falsely simulated. Secure WebAuthn verification requires server-side challenge and signature verification (or a properly designed passkey/PRF architecture). GitHub Pages alone is static hosting and cannot securely verify that flow.
- This is a personal local vault, not a substitute for a professionally audited password manager.
