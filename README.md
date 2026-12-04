# PS5 Store

A full storefront for the PlayStation 5, built from scratch. Browse from the console, a laptop or a phone, press Download, and the PS5 fetches and installs the app itself.

**Made by [X3KLE](https://github.com/X3KLE)** · about 36,000 lines of C, TypeScript and JavaScript

> **Unofficial fan project.** It isn't made by, approved by or connected to Sony. PlayStation names, logos and game artwork belong to their owners.

![PS5 Store on a computer and a phone](images/browse-anywhere.png)

## See it in action

![Browsing, searching and opening a homebrew app](videos/walkthrough.gif)

*Sped up 2.5×. [Full video](videos/walkthrough.mp4)*

## A tour

**One click to install.** Pick a homebrew app and press Download. The console does the downloading itself and picks up where it left off if it's interrupted.

![RetroArch's page with a Download button](images/one-click-install.png)

**A full catalogue to browse.** Homebrew sits next to about 16,000 store listings with real names, prices, artwork and trailers.

![Homebrew and top sellers rows](images/full-catalogue.png)

**One search for everything.** The closest match comes first, and initials work too.

![Searching for doom](images/search.png)

| 376 community patches | Media apps and streaming |
|---|---|
| ![List of community game patches](images/community-patches.png) | ![Media and streaming apps](images/media-apps.png) |

**The same store on your phone.**

![Three phone screens](images/phone.png)

| Home | Homebrew | Installed on the console |
|---|---|---|
| ![Home page](images/home.png) | ![Homebrew row](images/homebrew-row.png) | ![Completed homebrew downloads](images/downloads.png) |

## How it's built

```mermaid
flowchart LR
  A["Storefront<br/>React and TypeScript"] -->|"browse and search"| B["Server<br/>Node.js and SQLite"]
  A -->|"install, pause, resume"| C["Engine on the PS5<br/>C"]
  C -->|"what to download"| B
  C --> D["Installed on the console"]
```

### 1. The engine on the PS5: about 18,800 lines of C

- **Downloads:** handles files split into many parts, resumes to the exact byte, and checks each part against its fingerprint when the server supplies one.
- **Installs:** unpacks everything to one side, then swaps it into place in a single step.
- **Library:** reads each installed game's own data to show what's on the console and how much space it uses.
- **Remote control:** offers a small web API, so the storefront can start, pause and follow downloads from any screen.
- **Background mode:** runs with no interface at all while you use the console for something else.
- **Its own interface:** the first version also had nine screens, an on-screen keyboard and controller support, all drawn by the app.

### 2. The storefront: about 10,800 lines of React, TypeScript and CSS

- Home page with a moving feature banner, trailers and scrolling rows
- Browse with filters, product pages with galleries, instant search, wishlist and cart
- Live download progress straight from the console
- Pages for patches, media apps, save tools and settings, plus a private admin page
- One design that adapts from a TV to a phone, and wakes the console's engine if it's asleep

### 3. The server: about 6,700 lines of Node.js, Express and SQLite

- A database whose structure is upgraded by numbered migrations
- Jobs that keep listings, artwork, prices and patches up to date
- Search that ranks exact names first, then popular titles, and matches initials
- Home page rows stored as data, so the front page can change without a new version of the app
- Download details kept out of the catalogue and sent only when an install needs them

## The hard parts

**Never leaving half an install.** Every step is written to a journal before it happens, so a crash or a power cut resumes the job. The old version of an app is moved aside first and removed only once the new one is in place. I tested this on the real console with twelve download scenarios, including a file in 50 parts. All twelve passed.

**60 fps without graphics acceleration.** The app had no graphics acceleration to use, so every pixel was drawn by the processor. I timed it on the real console: solid images were almost free, but 30 see-through ones cut the frame rate in half. So the app bakes shadows and fades into images ahead of time and keeps see-through drawing under a fixed limit.

**Huge artwork.** One game's background image was 12.7 MB, enough to freeze the screen while it loaded. Background threads now load artwork into a fixed amount of memory and drop the images you haven't seen for longest.

**A console stuck in 2012.** The PS5 started up with the wrong date, so every secure connection was rejected. The app now sets its own clock before connecting.

**An installer that said "done" and installed nothing.** One kind of archive failed to open, and the code treated that as an empty success. The app now counts what it unpacks, and an empty result is an error.

## Testing

In their last recorded runs, all 123 tests for the console engine and all 67 for the server passed. The engine's tests run on a normal computer, so most bugs are caught before they reach the PS5.

## Where it stands

It runs on my own PS5, which is set up for homebrew. It isn't released, and it won't work on a normal PS5.

## Built with

C, SDL2 and the open-source [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) · React, TypeScript and Vite · Node.js, Express and SQLite

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
