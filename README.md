# Chiranth — Player One: The People's Favourite

A standalone, responsive friendship website created as a personal surprise.

## Run locally
Open `index.html` in a modern browser. No build step or framework is required.

## Add your photos
1. Open the website in a browser.
2. Tap any photo placeholder and select an image from your device.
3. Edit the caption beneath the image.
4. The preview is local to your browser session. To make photos permanent on the deployed website, copy your image files into `YOUR_PHOTOS_HERE/` and update the corresponding photo slot in `index.html` to use `<img src="YOUR_PHOTOS_HERE/your-file.jpg">`. See `YOUR_PHOTOS_HERE/README.md`.

## Add bundled music
Place your audio file in `music/`, then edit the audio player in `index.html` to set its `src` to `music/your-track.mp3`. Browsers generally require a user gesture before audio can play.

## Deploy
Push the contents of this folder to its own GitHub repository. It is a static site and can be deployed with GitHub Pages, Netlify, or Cloudflare Pages. For GitHub Pages, select the main branch and root folder in repository Settings → Pages.

All text is editable in `index.html`. Replace or revise any wording before publishing if you want to make it sound more like your own voice.
