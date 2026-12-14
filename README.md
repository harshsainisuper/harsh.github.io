# harsh.edit: portfolio site

Plain HTML/CSS/JS, no build step, no framework. About 55 KB of your own code.
YouTube players load only when someone clicks a video, which is why it's fast.

## Files
- `index.html`: page structure and copy
- `style.css`: all styling
- `app.js`: **edit the `CONFIG` block at the top** (email, LinkedIn, X, Instagram), plus the `VIDEOS` and `COMMENTS` lists
- `portrait.css`: your portrait, stored inside a stylesheet that loads after the page appears. To change the photo, ask Claude to regenerate it. If this file is missing, a styled "H" placeholder shows. (The original images are in the local `assets/` folder, which is not uploaded.)

## Add or remove a video
In `app.js` → `VIDEOS`, add a line:
`["YOUTUBE_ID","Title","Channel","gaming" | "talking" | "reaction", optionalStartSecond],`

## Preview locally
```
python -m http.server 5178 --directory C:/Users/User/portfolio-site
```
Then open http://localhost:5178

## Deploy for free (pick one)
- **Netlify Drop**: go to app.netlify.com/drop and drag the `portfolio-site` folder in. You get a live URL in seconds; add a custom domain later.
- **Vercel**: `npx vercel` inside the folder.
- **GitHub Pages**: push the folder to a repo → Settings → Pages → deploy from branch.

## Interactions
- The fixed timeline at the bottom: drag the red playhead to scrub the page, or click a clip to jump
- `J` / `L`: previous / next section · `K`: auto-play scroll · `?`: shortcuts
- `C` razor / `V` select / `Del` delete in the "Try my job" playground (on-screen buttons work on phones)
