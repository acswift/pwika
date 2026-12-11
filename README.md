
<!-- vim: set foldmethod=marker fmr=###,--- :-->

# Pwika

**Pwika** is a radical new way to build websites, using the power of **Adobe Illustrator** to generate precision SVG pages.

With Pwika, building a website is **incredibly fast**, and you can create amazing content that would be impossible with other tools.

**"I really, really, really, really, really, really, really, really LOVE THIS. Thank you for making this!"**  
*—A Space Cowboi*

You'll love **Pwika** too:

- if you know Illustrator, you're already an expert
- build websites in 80-90% less time
- the techniques of professional design work natively, in the page
- no debugging or verification necessary
- compelling animation with no programming

Pwika sites are **real websites**:

- Google-indexable
- accessible
- selectable text
- linked images

**"The workflow behind this is super innovative — from your SVG program directly to the web… for a new idea, damn!"**  
*—Geena T.*

---
### The structure of Pwika

There are basically three elements to Pwika:
1. the Illustrator panel that saves SVG files
2. the server application that displays the SVG files as a website
3. a sync application that uploads the SVG files to the server (macOS only)

---
### 1. The Illustrator Panel

[pwika-panel](https://github.com/acswift/pwika-panel)

This repo contains everything you need to build Pwika from scratch.

---
### 2. The Server

In order of use:

1. [pwika-server](https://github.com/acswift/pwika-server): to configure a new Debian server
2. [pwika-cloud](https://github.com/acswift/pwika-cloud): the Pwika server application, including Pwika Cloud
3. [pwika-admin](https://github.com/acswift/pwika-admin): to install/delete/modify Pwika sites
4. [pwika-sites](https://github.com/acswift/pwika-sites): default sites for a new installation
5. [pwika-update](https://github.com/acswift/pwika-update): to update a Pwika server to a newer version
6. [pwika-animation](https://github.com/acswift/pwika-animation): the javascript animation component of Pwika Cloud

---
### 3. Sync Options

[pwika-sync](https://github.com/acswift/pwika-sync)

Pwika works by keeping a folder called `SYNC` on your computer permanently synchronized with a `SYNC` directory on your server.

There are three options:
- **Pwika Sync**, a macOS application that acts as a hub for your Pwika project
- **pwika-sync.command**, a bash script for macOS that provides a lightweight synching service
- **WinSCP** for Windows users, an FTP client that monitors the `SYNC` folder and transmits changes automatically

![Pwika Sync's main window, with one site selected](images/sync_main.png)

---
### 4. Extras

- [Illustrator Templates](https://github.com/acswift/templates-cool-extras)
- [Illustrator Scripts](https://github.com/acswift/scripts-presets)
