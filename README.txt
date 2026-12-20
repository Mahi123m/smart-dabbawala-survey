SMART DABBAWALA 2.0 – iPHONE SURVEY WEB APP

This is an iPhone-friendly Progressive Web App (PWA) project, not an App Store IPA.
It supports:
- Interview entry and local saving in the browser
- Search saved interviews
- Voice recording and playback (microphone permission required)
- CSV export and JSON backup/restore
- Offline app shell after first successful load

IMPORTANT iPHONE SETUP:
1. Upload these files to an HTTPS website (for example, a GitHub Pages site).
2. Open the HTTPS website in Safari on your iPhone.
3. Tap Share -> Add to Home Screen -> Add.
4. Launch it from the new Home Screen icon.
5. Allow microphone access when Safari asks.

Microphone recording requires HTTPS and Safari microphone permission. The app saves data in that browser on that iPhone. Do not clear Safari website data before exporting a backup. Export CSV/JSON regularly.

To enable offline app loading, upload sw.js and add this script before </body> in index.html:
<script>if('serviceWorker' in navigator){window.addEventListener('load',()=>navigator.serviceWorker.register('./sw.js'));}</script>

This project is not yet published online, and the ZIP itself cannot be installed by tapping it. It must first be hosted on HTTPS.
