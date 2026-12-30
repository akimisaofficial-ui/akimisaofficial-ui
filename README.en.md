[Russian](README.md) · **English**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Akimisa · Aoi Studio" width="100%">
</picture>

I’m Akimisa, a developer at Aoi Studio. I build Android and Windows apps,
backend services and games.

[Project website](https://akimisaofficial-ui.github.io/)

## Aoi Music

A music service in development since March 2026. The player highlights
lyrics word by word. You can change themes, adjust the equalizer,
listen together and set a sleep timer.

<p>
  <img src="assets/aoi-music-lyrics-theme-gold.jpg" alt="Player with a line highlighted in gold" width="46%">
  <img src="assets/aoi-music-lyrics-word-by-word.jpg" alt="The highlight moving through the current word" width="46%">
</p>

Android uses Kotlin, Jetpack Compose and Media3.
Windows uses Compose Desktop. The clients share code via
Kotlin Multiplatform. The backend uses NestJS and PostgreSQL, with a
separate Python service built with FastAPI. The admin app uses Vue 3
and Capacitor.

[More about Aoi Music (in Russian)](projects/aoi-music/README.md)

## AoiVPN

AoiVPN is a Flutter and Dart network client forked from FlClashX. I
redesigned the interface and integrated the client with the control panel.

The panel is a fork of mikan and the network core is a fork of
Citrus/mihomo. Both are written in Go.

<img src="assets/aoivpn-mark.jpg" alt="Hummingbird against a shield in a frame from the AoiVPN promo video" width="52%">

*Frame from the AoiVPN promo video.*

[More about AoiVPN (in Russian)](projects/aoivpn/README.md)

## Raccoon Run

A 3D stealth game for phones, tablets and PCs. To stay hidden, the raccoon
has to keep out of sight of guards and surveillance cameras. Footstep
noise and darkness also affect detection. Godot 4.8, GDScript.

<img src="assets/raccoon-run-hero.jpg" alt="The hero of Raccoon Run, a raccoon wearing a backpack" width="62%">

[More about Raccoon Run (in Russian)](projects/raccoon-run/README.md)

## Other projects

### Apps and services

- **AoiCLI** — an Android terminal for AI agents with tabs and a session
  library. Android keeps the terminal service running when the app is in
  the background. Kotlin.
- **AI character chat** — a personal Android app backed by my own
  SillyTavern server. Chats open instantly from a local copy, and if you
  leave the app, the reply finishes in the background and arrives as a
  notification. Java, JavaScript.

### Client work

- **Store loyalty program** — guests get a QR membership card, earn points
  and move up through tiers. The owner uses a Vue 3 dashboard and staff
  use a Kotlin app for Android. NestJS, PostgreSQL and a first prototype
  in Flutter.
- **Café loyalty program** — a separate product built on the store
  program’s foundation. The café has its own rules, design and server.

### Games

- **Cat Wars** — a strategy game with a capital city, squads, commanders
  and a campaign. Version 0.29 pairs a Godot client for Android and
  Windows with a custom server.
- **Morsavel** — a fantasy RPG prototype at version 0.4, built in Unreal
  Engine 5.9. The project includes a detailed design document on the
  world, races, classes and combat system, a Rust library for calculations
  and modifications to a third-party character editor.

### Translations and mods

- **Love and Deepspace Russian translation** — an unofficial fan
  translation of the mobile game, covering text, lettering in images and
  fonts. The Android app installs the translation without root access,
  resumes interrupted downloads, restores the original and accepts player
  edits. Kotlin, Compose and Python scripts.

  Unaffiliated with Papergames. The rights to the game belong to its
  creators.

- **Family Photo for The Sims 4** — gathers selected Sims where you click,
  lines them up in rows and poses them. Python.
- **Sims Statue Maker** — a Windows app that turns a Sim into a marble,
  gold, bronze or stone statue. C#.
- **The Sims 4 Family Tree** — turns an exported family tree into a
  website with portraits. Python, HTML.

### Modules and utilities

- **Aoi Discord Mic** — an LSPosed module that plays audio through
  Bluetooth headphones and uses the phone’s microphone for voice input.
  Java.
- **Aoi Side Key** — a Magisk/KernelSU module for OnePlus phones. The side
  button turns on the flashlight and switches noise cancellation modes.
  Java.
- **Aoi Charge NoLimit** — a Magisk/KernelSU module that manages the
  software charging limit based on temperature and restores it at 45 °C.
  Shell.
- **Termux Zone** — an Android service that changes the phone’s time zone
  while Termux is running. Shell.
- **Roblox automation** — a small utility written in Go.

### Networking and servers

- **Control panel** — a fork of mikan written in Go. I modified the panel
  and integrated the AoiVPN client with it.
- **Network core** — a fork of Citrus/mihomo in Go with my modifications.
- **TLS library** — a fork of uTLS in Go with my modifications.
- **Custom transport protocol** — an experiment in Go. Sessions survive
  individual connection failures, and the protocol uses only standard
  ciphers.
- **Telegram subscription bot** — an archived Python project.
- **Infrastructure** — several Linux VPS instances in different countries.
  I use Docker and nginx, monitor the servers, make backups and deploy
  with scripts.

### Video

- **Promotional videos** — vertical videos at 60 fps. JavaScript draws
  each frame on a canvas, and the edits are timed to the music.

## Stack

- **Clients** — Kotlin, Compose, Media3, Flutter, Dart, Vue 3, Capacitor.
- **Services** — NestJS, PostgreSQL, Python, FastAPI, Go.
- **Games and mods** — Godot 4.8, GDScript, Unreal Engine 5.9, Rust,
  Python, C#.
- **Servers** — Linux, Docker, nginx. Multiple VPS instances in different
  countries, backups and monitoring.

## Contact

GitHub · [@akimisaofficial-ui](https://github.com/akimisaofficial-ui)
