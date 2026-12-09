# Everyday Archives: A Museum of Race, Identity, and Belonging

A walk-through 3D museum for **CSER 1010 — Introduction to Comparative Ethnic Studies** (Columbia University).
Created by Diya Shah, Chinasa, Nike, Angel Rivera, and Brooke Schiano-Gonzalez.

The site is plain static files: no server, accounts, API keys, or paid services. It runs as-is on GitHub Pages.

---

## Folder structure

```
everyday-archives/
├── index.html              ← the 3D museum (start page)
├── list.html               ← "Explore as a list" + About + annotated bibliography
├── data/
│   └── exhibits.js         ← ALL TEXT AND FILE NAMES — edit this one file
├── assets/
│   ├── images/
│   │   ├── columbia-window.jpg     ← lobby window view (placeholder illustration)
│   │   ├── tiles/                  ← painted tile photos (to add)
│   │   ├── photovoice/             ← photovoice photos (filled from the planning doc)
│   │   └── objects/                ← personal/family object photos (filled)
│   ├── videos/
│   │   ├── tiles/                  ← painting time-lapses (to add)
│   │   ├── objects/                ← e.g. Diya's bindi video (to add)
│   │   └── photovoice/
│   └── audio/
├── css/style.css
├── js/                     ← museum code (no need to edit)
├── vendor/three/           ← three.js 3D library (MIT license)
└── fonts/                  ← EB Garamond + Inter (SIL Open Font License)
```

Every asset folder has an `ADD-FILES-HERE.txt` listing the exact file names it expects.

---

## Publish on GitHub Pages (about 5 minutes, all in the browser)

1. Sign in at **github.com** → click **+** (top right) → **New repository**.
2. Name it, for example, `everyday-archives`. Choose **Public**. Click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip `everyday-archives.zip` on your computer. **Open the `everyday-archives` folder** and drag **everything inside it**
   (`index.html`, `list.html`, and the `assets`, `css`, `data`, `fonts`, `js`, `vendor` folders) into the upload box.
   `index.html` must end up at the top level of the repository, not inside another folder.
5. Click **Commit changes** and wait for the upload to finish.
6. Go to **Settings** → **Pages** (left sidebar). Under **Build and deployment**:
   **Source:** *Deploy from a branch* → **Branch:** `main`, folder `/ (root)` → **Save**.
7. Wait 1–3 minutes and refresh the Pages settings. Your public link appears at the top:
   `https://YOUR-USERNAME.github.io/everyday-archives/`
8. Open that link in a private/incognito window to confirm it works without being signed in. Share that link with your professor.

All paths in the site are relative, so it works inside the `/everyday-archives/` subfolder (or any repository name).

**Updating later:** open a file on GitHub → pencil icon (**Edit**) → change it → **Commit changes**.
To replace or add a photo/video: open the folder on GitHub → **Add file** → **Upload files** → drop the file
with the exact name → **Commit**. The live site updates in 1–3 minutes (hard-refresh with Ctrl/Cmd+Shift+R).

**Size limits:** the browser uploader takes files up to **25 MB**. GitHub rejects any file over 100 MB.
Compress long time-lapses (e.g., 720p or 1080p MP4), or upload them to YouTube and paste the link
into `mediaLink` instead.

**Preview on your own computer (optional):** double-clicking `index.html` will *not* work, because browsers block 3D
textures from local files. In a terminal, run `python3 -m http.server` inside the folder and visit
`http://localhost:8000`. VS Code's "Live Server" extension also works.

---

## Where to replace images, captions, and videos

### Text (captions, titles, course connections, sources, project description)
Everything is in **`data/exhibits.js`**. Open it on GitHub, click the pencil, and edit the text between the backticks.
Leave a field empty and the museum shows a clearly marked "coming soon" placeholder.

| What | Where in `data/exhibits.js` |
|---|---|
| 300-word project description (entrance panel) | `about.description` |
| Tile caption / course connection | the `tile-NAME` entries → `caption`, `courseConnection` |
| Photovoice title, caption, course connection | the `photo-NAME` entries |
| Object title, caption, course connection | the `object-NAME` entries |
| Music/video explanation | `mediaTitle`, `mediaNote` on the exhibit |
| YouTube/Vimeo video | paste the link into `mediaLink` (shows a player; never autoplays) |
| Annotated bibliography | `bibliography.entries` → `citation`, `link`, `annotation`; set `exhibit: "photo-angel"` (or another id) to show it inside that exhibit's panel |
| Window photo credit | `window.credit` |
| Hide "Add file: …" hints before presenting | `site.showFileHints: false` |

Use `*asterisks*` for italics (book or journal titles).

### Images (no code changes needed; just use the exact file name)

| Exhibit | File |
|---|---|
| Painted tiles (to add) | `assets/images/tiles/diya-tile.jpg`, `chinasa-tile.jpg`, `nike-tile.jpg`, `angel-tile.jpg`, `brooke-tile.jpg` |
| Photovoice (filled) | `assets/images/photovoice/NAME-photovoice.jpg` |
| Objects (filled) | `assets/images/objects/NAME-object.jpg` |
| Lobby window | `assets/images/columbia-window.jpg` |

Tips: use JPG photos about 1500–2000 px wide (under ~2 MB). iPhone **HEIC** photos must be exported as JPG first.
File names are **case-sensitive** on GitHub Pages. `.jpeg`, `.png`, and `.webp` with the same name also work.

### Videos and audio

| What | File |
|---|---|
| Painting time-lapses | `assets/videos/tiles/NAME-tile-timelapse.mp4` (already listed in the data file, just add them) |
| Diya's bindi video | `assets/videos/objects/diya-object-video.mp4` (already listed) |
| Any other video | put it in `assets/videos/...`, then type its path into that exhibit's `video: ""` |
| Music / audio | put an `.mp3` in `assets/audio/`, then type its path into that exhibit's `audio: ""` |

Use MP4 (H.264). `.mov` and `.webm` with the same name are also tried, but MP4 plays in every browser.

### The Columbia window
`assets/images/columbia-window.jpg` is currently an **illustrated placeholder** of Low Library. Replace it with a landscape
photograph of Low Library or College Walk using the same file name, and update `window.credit`. Openly licensed photos are on
Wikimedia Commons (search "Low Memorial Library"). For example, *Low Memorial Library Columbia University College Walk
Court Yard 05.jpg* by Ad Meskens: check the license on its Commons page and credit it as the page instructs, e.g.
`Photo: Ad Meskens / Wikimedia Commons, CC BY-SA 3.0`.

---

## Before presenting: checklist

- [ ] Tile photos + time-lapse videos added (Dec 12)
- [ ] Tile captions and course connections filled in
- [ ] Course connections for the photos/objects that still show placeholders
- [ ] Angel's and Brooke's sources + annotations; Nike's annotation; the two shared photovoice sources
- [ ] Music/video components for Angel and Brooke; link for Chinasa's song (`mediaLink`)
- [ ] 300-word description in `about.description` (Dec 13)
- [ ] Real window photo + credit
- [ ] **Check:** Chinasa's syllabus week reads "Minority Myths" on page 1 of the planning doc but "Minority Rights" on page 6. The site currently uses "Minority Myths".
- [ ] **Check:** Nike's source and *Hair Love* video, and Chinasa's song, are attached to their object exhibits. The doc didn't say photo or item, so move them if needed.
- [ ] Short exhibit titles and photo descriptions (`imageAlt`) are working drafts. Edit freely.
- [ ] `site.showFileHints: false`
- [ ] Open the public link in a private window and click through every gallery

---

## Controls

- **Enter Museum**, then **WASD / arrow keys** walk (Shift = faster), **mouse** looks around
- Aim at an exhibit until it glows → **Space** or **click** opens its panel (image, caption, course connection, source, media)
- **Esc** or **Close** closes the panel. **Esc** while walking opens the menu with section jump buttons
- **1 / 2 / 3** jump to the galleries, **0** returns to the lobby
- **Explore as a list** (`list.html`) shows every exhibit without 3D, which also works on phones and for screen readers
- Phones/tablets: drag to look, on-screen arrows to walk, tap to view

---

## Credits

- 3D: [three.js](https://threejs.org) r187, MIT License (`vendor/three/LICENSE`)
- Fonts: EB Garamond and Inter, SIL Open Font License (`fonts/`)
- Walk-through gallery format inspired by Diya Hegde's *digital-art-gallery*. No code was copied (that repository has no license).
- Photographs and captions: the contributors named on each exhibit
