# RideSync — Live Helmet Intercom & Shared Music

A light-themed, mobile-friendly WebRTC helmet intercom web app built for testing across multiple phones via **GitHub Pages (HTTPS)**.

## How to Host on GitHub Pages (Free HTTPS)

1. Create a new public repository on GitHub (e.g. `ridesync`).
2. Upload `index.html` (and optionally this `README.md`) to the root of the `main` branch.
3. Go to **Settings -> Pages -> Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` -> **Save**
4. Wait ~1 minute and open `https://<your-username>.github.io/ridesync/` on two phones!

## Testing Across Two Devices

1. **Phone 1 (Host):** Enter your name -> **Create Room** -> note the 4-digit PIN -> tap **Start Live Room** and allow Microphone permission.
2. **Phone 1:** Tap **Share Link** to send the `?pin=XXXX` invite link to Phone 2 (or tell them the PIN).
3. **Phone 2 (Friend):** Open the link, enter their name, and tap **Join Live Room** -> both riders appear live!
4. **Mic & Music:** Tap **Tap Helmet Mic to Talk** (or Spacebar / Bluetooth headset button) to toggle voice, or test **Local MP3 / Test Beat / Tab Audio** (desktop Chrome/Edge for Spotify/YT Music tab audio).
