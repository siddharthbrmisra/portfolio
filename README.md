# Portfolio site

Plain HTML + CSS, no build step. Hosted free on GitHub Pages.

## Editing
- **Projects:** in `index.html`, copy an `<article class="project">` block. Set `data-video` to the embed link:
  - YouTube: `https://www.youtube.com/embed/VIDEO_ID` (the part after `watch?v=`)
  - Vimeo: `https://player.vimeo.com/video/VIDEO_ID` (the number in the Vimeo URL)
- **Hover clips:** put a short muted loop for each project in `clips/` and point `data-clip` at it (see "Making hover clips" below). The site turns them black & white automatically.
- **Colors/fonts:** the variables at the top of `style.css`.
- **Domain:** replace the text in `CNAME` with your domain (e.g. `sidfilms.com`, no `https://`).

## Publishing
1. Create a public repo on GitHub and upload these files (Add file → Upload files).
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Settings → Pages → Custom domain: enter your domain, Save.
4. At your domain registrar, add DNS records:
   - Four `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` → `YOURUSERNAME.github.io`
5. Wait for DNS (minutes to a few hours), then tick **Enforce HTTPS** in Settings → Pages.

Every time you upload a change to the repo, the site updates within a minute or two.

## Making hover clips
Each clip should be 2–4 seconds, 640px wide, no audio, ideally under ~1 MB.

**From Premiere/Resolve:** export the section you want as H.264 MP4, 640×360, no audio, low bitrate (~1.5 Mbps).

**Or with ffmpeg** (one command per clip; `-ss` = start time, `-t` = length):

```
ffmpeg -ss 00:00:12 -t 3 -i "Cooking Short.mov" -vf "scale=640:-2,hue=s=0" -an -c:v libx264 -crf 28 -preset slow -pix_fmt yuv420p -movflags +faststart clips/cooking-short.mp4
```

- `hue=s=0` bakes in the black & white (smaller file). Drop it to keep colour in the file. The CSS also greys it out regardless.
- `-an` strips audio, `-movflags +faststart` lets it start playing before fully downloaded.

Pick moments with movement and a clear subject: they read better than wide static shots at this size. Make the loop seamless by cutting on a matching frame or a hard cut.

Placeholder test-pattern clips are in `clips/` — replace them with yours.
