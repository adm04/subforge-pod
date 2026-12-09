# Deploying SUBFORGE Pod

The site is plain static files: two HTML pages, an MP3 and a cover image. There is no build step, so GitHub Pages can serve the repository as it is.

**Live URLs once deployed**

| Page | URL |
| --- | --- |
| 3D player | https://adm04.github.io/subforge-pod/ |
| Bass plugin | https://adm04.github.io/subforge-pod/plugin.html |

## 1. Turn on GitHub Pages (one time)

1. Open **Settings → Pages**: https://github.com/adm04/subforge-pod/settings/pages
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then press **Save**.
4. Wait one to two minutes. The page then shows *"Your site is live at https://adm04.github.io/subforge-pod/"*.

You can follow the deployment under the repository's **Actions** tab ("pages build and deployment").

## 2. Fill in the repository's About box (one time)

On the repository's main page, click the gear next to **About** and enter:

- **Description:** A 3D music player and a skeuomorphic bass plugin that play real audio in the browser. Spin the wheel, turn the knobs, drag the bass bands.
- **Website:** tick *Use your GitHub Pages website*, or paste `https://adm04.github.io/subforge-pod/`
- **Topics:** `webaudio` `threejs` `music-player` `audio-visualizer` `skeuomorphism` `github-pages`

## 3. Updating the site

Every push to `main` redeploys automatically:

```bash
git add -A
git commit -m "Describe the change"
git push origin main
```

To change the demo song, replace `assets/track.mp3` (and `assets/cover.jpg` for the artwork) and push. Keep the same file names, or update the paths in `index.html` and `plugin.html`.

## 4. Check the deployment

After the site is live, open both URLs and:

- Press play (or Space). The song should start and the screen should react.
- On the 3D player, drag to rotate and spin the wheel; the ring around it should change.
- Open the browser console (F12). There should be no red errors.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| 404 at the site URL | Pages is not on yet, or the first deploy is still running. Check step 1 and the Actions tab. |
| Page loads but no sound | Browsers only start audio after a click or key press. Press play. |
| "track load failed" in the console | `assets/track.mp3` is missing or renamed. Make sure it is committed. |
| 3D player is blank | The Three.js script comes from `cdnjs.cloudflare.com`. A network or ad blocker may be stopping it. |
| Opening `index.html` from disk plays nothing | Browsers block `fetch` on `file://`. Run `python3 -m http.server 8000` and open http://localhost:8000. |

## Hosting somewhere else

Any static host works the same way: upload the whole folder.

- **Netlify:** drag the folder onto https://app.netlify.com/drop, or connect the repo with no build command and `/` as the publish directory.
- **Vercel:** import the repo, choose *Other* as the framework, no build command, output directory `.`.
- **Cloudflare Pages:** connect the repo, no build command, output directory `/`.
