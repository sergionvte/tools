# Tools

English · [Español](README.es.md)

The tools I’ve made, and what each one is for. Every tool lives in its own repository, with its full documentation.

| Tool | What it’s for | Works on | Languages | Get it |
|---|---|---|---|---|
| [**Meri**](#meri) | YouTube, X and Instagram without distractions | Safari for Mac | English, Spanish | [Download](https://github.com/sergionvte/Mediafari/releases/latest) |
| [**Brisa**](#brisa) | The little things your Mac was missing | macOS 26 or later | English, Spanish | [Download](https://github.com/sergionvte/Brisa/releases/latest/download/Brisa.dmg) |
| [**Tapiz**](#tapiz) | Wallpapers that fit your screen exactly | Any browser | English, Spanish | [Open](https://sergionvte.github.io/tapiz/) |
| [**Silueta**](#silueta) | Profile pictures with a new background | Any browser | English, Spanish | [Open](https://sergionvte.github.io/silueta/) |
| [**Avatar-pic**](#avatar-pic) | Black-and-white ink avatars | Any browser | English, Spanish | [Open](https://sergionvte.github.io/avatar-pic/) |
| [**Mock**](#mock) | Carousels to recommend iPhone apps | Any browser | Spanish | [Open](https://sergionvte.github.io/mock/) |
| [**apigen**](#apigen) | Secure APIs from a YAML file | Python 3.12 or later | Spanish; generated APIs in English or Spanish | [View the code](https://github.com/sergionvte/api-template) |

They have something in common: **your data stays with you**. None of the apps has accounts, ads or analytics.

## For Mac

### Meri

**[Download the latest version](https://github.com/sergionvte/Mediafari/releases/latest)**

<img src="https://raw.githubusercontent.com/sergionvte/Mediafari/main/docs/imagenes/popup.png" width="280" alt="Meri popup with its playback settings">

A Safari extension that removes what gets in the way on YouTube, X and Instagram, and adds what’s missing. Each option can be turned on or off separately.

- **YouTube:** hides Shorts, chat, comments and more; skips ads and sponsors; keeps the original audio and titles; sets the quality, and remembers the speed of each channel.
- **X and Instagram:** hides ads, trends, Reels and suggestions, and adds buttons to download videos and watch them in PiP.
- **On all three:** any Google Fonts typeface, and a picker to hide whatever you point at.

**Good to know:** the downloadable version isn’t notarized by Apple, and Safari turns it off every time it quits. For daily use, install it from source, which needs Xcode. YouTube videos can’t be downloaded.

[Repository](https://github.com/sergionvte/Mediafari) · [Installation](https://github.com/sergionvte/Mediafari#installation) · [Changes](https://github.com/sergionvte/Mediafari/blob/main/CHANGELOG.md)

### Brisa

**[Download the latest version](https://github.com/sergionvte/Brisa/releases/latest/download/Brisa.dmg)**

<img src="https://raw.githubusercontent.com/sergionvte/Brisa/main/docs/imagenes/home.png" width="640" alt="Brisa’s home screen with the space you can free up and what will happen">

Scrolling that feels right on both mouse and trackpad, shortcuts along the edges and notes within reach, without installing an app for every small thing. Each tool has its own switch and its own settings. And when you need it, it cleans and tidies, too. It uses next to nothing: with the window closed, around 0.03% of one processor core and between 45 and 66 MB of memory.

It always shows you what’s going to happen before doing it, only connects to the internet when you ask it to check for updates or install one, and doesn’t ask for the administrator password.

- **Trackpad edges:** slide a finger along an edge, tap a corner twice or move in from an edge, and it does what you choose: volume, brightness, music, tabs, windows, pasting something you copied, a timer and more. It can be different in each app.
- **Mouse and windows:** window switching with previews, like Alt + Tab, trackpad gestures with a mouse, middle click and reverse scrolling.
- **At the edge of the screen:** notes with the formatting of the Notes app, which can sync with your iPhone through it; a pocket to keep files at hand while you move them around, and a clipboard history that pastes what you choose and is deleted when you quit.
- **Mac:** keep it awake, hide menu bar icons behind an arrow and lock the keyboard so you can clean it.
- **Clean:** caches, temporary files, logs, Xcode leftovers and development folders such as `node_modules`. What apps create again is deleted right away, so the space is free in two clicks. Each group says whether it can be recovered before you select it.
- **Organize:** sorts files by type or projects by technology, and can be undone. Downloads, Desktop and Documents can also be organized from the menu bar.
- **Apps:** shows which ones use the most memory and uninstalls them along with their leftovers.

**Good to know:** it’s free for personal use and source available: its code can be read and modified, but [not for commercial use](https://github.com/sergionvte/Brisa/blob/main/LICENSE.md). The downloadable version isn’t notarized by Apple, so macOS may block it on other Macs. Some utilities need the Accessibility permission, the window previews need Screen Recording, syncing the notes needs permission to use the Notes app, and hiding menu bar icons asks you to choose a macOS settings folder.

[Website](https://sergionvte.github.io/Brisa/) · [Repository](https://github.com/sergionvte/Brisa) · [Installation](https://github.com/sergionvte/Brisa#installation) · [Changes](https://github.com/sergionvte/Brisa/blob/main/CHANGELOG.md)

## In the browser

Nothing to install. They work on the computer and on the phone, and what you make stays in your browser.

### Tapiz

<img src="https://raw.githubusercontent.com/sergionvte/tapiz/main/cover.webp" width="640" alt="Six Tapiz wallpapers in different styles">

Draws wallpapers at the exact resolution of your phone, tablet, Mac or monitor.

- Five styles: patterns, layered shapes, abstract, gradients and type.
- 35 palettes with dark and light versions, or your own colors, and text in 20 typefaces.
- Saves as PNG or WebP, or as a dynamic wallpaper that changes with the Mac’s light and dark mode.

**Good to know:** Safari can’t save as WebP. Favorites don’t sync between devices.

[Open Tapiz](https://sergionvte.github.io/tapiz/) · [Repository](https://github.com/sergionvte/tapiz)

### Silueta

<img src="https://raw.githubusercontent.com/sergionvte/silueta/main/cover.webp" width="640" alt="A cut-out silhouette over a geometric background">

Cuts out a person, pet or object from a photo and adds a background, frame, outline and shadow. The photo never leaves your device.

- Automatic cut-out, with a brush to touch it up.
- 17 quick styles previewed with your own photo, and backgrounds from Tapiz.
- 8 frame shapes, with the option to let the head pop out.
- PNG or JPG up to 2048 px.

**Good to know:** the first time, it downloads a model of 40 to 80 MB.

[Open Silueta](https://sergionvte.github.io/silueta/) · [Repository](https://github.com/sergionvte/silueta)

### Avatar-pic

<img src="https://raw.githubusercontent.com/sergionvte/avatar-pic/main/docs/imagenes/avatares.png" width="640" alt="Eight black-and-white ink avatars">

Draws avatars with thick ink lines, part by part or at random.

- Faces, hair, beards, glasses, hats and clothes, with 9 kinds of stroke.
- A pixel art mode with parts drawn by hand.
- Locks to keep what you like while chance changes the rest.
- PNG up to 2048 px, with an optional transparent background, or SVG.

**Good to know:** pixel art has fewer parts than the ink style.

[Open Avatar-pic](https://sergionvte.github.io/avatar-pic/) · [Repository](https://github.com/sergionvte/avatar-pic)

### Mock

<img src="https://raw.githubusercontent.com/sergionvte/mock/main/docs/imagenes/plantillas.png" width="640" alt="Mock’s two carousel templates, with an iPhone in each">

Makes Instagram and TikTok carousels to recommend iPhone apps, with your screenshots on an iPhone 16 drawn to scale.

- Fills in the app’s details from the App Store.
- Two templates and four formats, with arrows, circles and notes.
- Exports 1080 px images: to Photos on the iPhone, or as a .zip on the computer.

**Good to know:** the app is only in Spanish.

[Open Mock](https://sergionvte.github.io/mock/) · [Repository](https://github.com/sergionvte/mock)

## For developers

### apigen

Turns a YAML file into a complete API with FastAPI: models, routes, database migration, permissions, tests and documentation.

- Protected from the start against the OWASP API Top 10, with controls for SOC 2 and ISO 27701.
- Login, accounts, email, background tasks and rate limiting included.
- Export and erasure of personal data, and encryption of sensitive fields.

**Good to know:** the command line and the internal documentation are in Spanish.

[Repository](https://github.com/sergionvte/api-template) · [Quick start](https://github.com/sergionvte/api-template#quick-start)
