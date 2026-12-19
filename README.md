# Fog Mirror

A dreamy, interactive mirror that lets you clear condensation, draw with your finger, and bring the fog back using facial gestures.

## Live demo

After enabling GitHub Pages, your project will be available at:

`https://<your-username>.github.io/<repository-name>/`

Replace the placeholders with your GitHub username and repository name.

## Features

- **Open palm:** clears the mirror with a soft expanding wipe.
- **Index finger:** wipes away fog as you move your finger.
- **Fist:** hides the hand from the mirrored preview and pauses drawing.
- **Open mouth:** adds fog back to the glass.
- **Ambient sound:** generates subtle sound effects locally in the browser.
- **Responsive interface:** adapts to desktop and smaller screens.

## Run locally

Camera access requires a secure context. Use `localhost` rather than opening `index.html` directly from your file system.

For example, if Python is installed:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in a supported browser.

## Deploy with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment to finish and open the published URL.

GitHub Pages serves this project over HTTPS, which is required for webcam access.

## Requirements

- A modern browser with webcam support.
- A webcam.
- Camera permission granted for the site.
- An internet connection on first load so the browser can fetch MediaPipe's JavaScript/WASM files and hand/face landmark models.

## Privacy

The camera feed is processed in the browser and is not recorded or uploaded by this app. The page downloads MediaPipe runtime files from jsDelivr and model files from Google-hosted storage. Those requests require an internet connection. The app does not include analytics or an application backend.

## Notes

- Camera access generally works on `localhost` and HTTPS sites. It will not work on an ordinary insecure HTTP origin.
- If tracking does not load, check your connection and retry.
- Gesture recognition can vary with lighting, camera quality, hand position, and browser/device performance.

## Built with

- HTML, CSS, and JavaScript
- Canvas 2D
- MediaPipe Tasks Vision
- WebRTC camera access (`getUserMedia`)
- Web Audio API
