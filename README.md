# Flying Face Game — launch instructions

This repository contains a single-page HTML game. Steps to open it in Chrome locally or publish via GitHub Pages:

1) Open locally (quick):

```bash
# from repository root
python3 -m http.server 8000
# then open http://localhost:8000/ in Chrome
```

2) Open file directly (works in Chrome but some browsers block local storage or image loading):

 - Open `index.html` from the repository root in Chrome (File → Open File).

3) Publish via GitHub Pages:

 - Push this repo to GitHub.
 - In repository Settings → Pages pick `main` branch and `/ (root)` folder, save.
 - Your site will be served at `https://<your-user>.github.io/<repo>/` within a minute.

Notes:

- The game references the image at `bird.png/8721a331-e00c-4560-b2f8-4bb5ed332a33.jpeg` which is already in the repo. If you prefer a simpler path, rename that file and update `index.html` accordingly.
- If you want me to also rename/move image files or remove the old `Bird game` file, tell me and I'll update the repository.
