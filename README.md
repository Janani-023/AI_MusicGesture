# AI PartyBox – Mobile Chrome Web App

## What it does
- Uses MediaPipe Hand Landmarker in the browser.
- Reads one hand from the phone's front camera.
- Maps gestures to HTML audio controls.
- Supports direct online audio URLs.
- Includes a simple air-drawing canvas and party-mode visual toggle.

## Requirements
- Android phone with a recent Chrome browser.
- Internet connection to load MediaPipe JavaScript, WebAssembly and the hand model.
- Website served over HTTPS (camera access is blocked on ordinary HTTP sites).
- Permission to use the camera.

## Run locally on a computer
1. Extract this folder.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`.
4. Open `http://localhost:8000` on that computer.

For an Android phone, `localhost` means the phone itself, not your computer. To test on the phone, deploy the folder to an HTTPS static host (for example GitHub Pages or Netlify), then open the HTTPS URL in Chrome.

## Add online music
Paste a direct audio-file or audio-stream URL using HTTP/HTTPS, such as a URL ending in `.mp3`, `.m4a`, `.ogg`, or `.wav`. Some streaming endpoints do not expose a playable direct URL, require authentication, or block browser playback. YouTube and Spotify webpage URLs are not direct audio sources.

Tap the Play button once to initiate playback from a user gesture. After that, test gesture controls. Browser autoplay policies can still vary by device and Chrome version.

## Gesture mapping
- THUMBS UP: Play / resume
- OPEN PALM: Pause
- TWO: Next track
- ONE: Air drawing
- THREE: Toggle party mode
- FIST: Stop and clear drawing

## Notes and limitations
- This is a browser prototype, not an installed APK.
- The hand detector runs on-device after the model and runtime are downloaded.
- The model/runtime are downloaded from Google's and jsDelivr's CDNs when the page loads.
- Camera access requires HTTPS (or localhost).
- Gesture recognition is a simple landmark heuristic adapted from the supplied Python code. It assumes the hand is generally upright and visible. Test both hands and adjust thresholds if necessary.
- For low-end phones, the app processes at most about 11 frames per second at 640x480. Lowering the requested camera resolution or increasing `DETECT_INTERVAL_MS` can improve performance.
- Air drawing and hand landmarks share one canvas; drawing strokes remain until cleared or the fist gesture clears them.
