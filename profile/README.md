<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=YUZU+%2F%2FFORK+INSTALL;SIDE+BY+SIDE+%2F%2FSHARED+KEYS;PER+GAME+BUILD+%2F%2F+ROLLBACK" alt="yuzu fork install">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+DETECTING+FORKS...;%3E+PROFILES+SEPARATED;%3E+KEYS+SHARED;%3E+READY" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ many forks // one clean machine ✦</h2>

<p align="center">
  a free windows manager for yuzu-based forks. each build in its own folder with its own settings, keys and firmware shared from one place, and a build chosen per game instead of per mood.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

forks multiply: one gets a fix for a title, another breaks audio, a third is four months old and still the only one that boots your save. keeping three of them by hand means three config folders and a lot of guessing. the manager gives each build its own sealed directory and a shared shelf for keys and firmware, so installing a new fork never touches an old one.

picking a build is explicit. every title records which fork and which build last ran it well, and a launch uses that pair instead of whatever is newest. an update that ruins a game is one rollback away, with the previous folder kept until you delete it.

cleanup is part of the deal: orphaned shader caches, duplicated keys and dead log folders are listed by size and removed on approval. one free build, windows 10 or 11, run as administrator.

<details>
<summary>📑 Contents</summary>

1. [Forks](#-forks)
2. [Shared Shelf](#-shared-shelf)
3. [Builds and Rollback](#-builds-and-rollback)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About Yuzu Forks](#-about-yuzu-forks)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-FORKS-00C853?style=for-the-badge"> FORKS

- 🧩 **isolated installs** — every fork unpacks into its own directory with its own config, so two builds never share a settings file.
- 🏷️ **fork labels** — installs are named by source and build date, not by a hash in a folder name.
- 🔀 **parallel run** — two forks can sit installed at once, with the manager remembering which one owns which profile.
- 🧯 **broken fork repair** — an install that will not start is sniffed for missing files and repaired in place.

### <img src="https://img.shields.io/badge/02-SHARED_SHELF-00B8D4?style=for-the-badge"> SHARED SHELF

- 🔑 **one keys copy** — keys live in a single folder and are linked into every fork, so a replacement updates all of them.
- 💿 **firmware source** — one firmware image referenced by each install, with the version read once and reported everywhere.
- 🧾 **link check** — forks pointing at a missing key or firmware file are flagged before a launch fails.
- 🔒 **write guard** — a fork that tries to rewrite the shared keys gets a copy instead of the original.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-BUILDS_%26_ROLLBACK-7C4DFF?style=for-the-badge"> BUILDS AND ROLLBACK

- 🎯 **per-game build** — each title remembers the fork and build that last ran it well.
- ↩️ **update rollback** — a bad update restored from the kept previous folder in one press.
- 🕘 **build history** — installed builds listed with their date and the titles tested on them.
- 🧹 **space audit** — caches, logs and duplicates listed by size for removal on approval.

<p align="center">
  <img src="https://img.shields.io/badge/PER-GAME-BUILD-FF00D4?style=flat-square">
  <img src="https://img.shields.io/badge/ROLLBACK-ONE-KEY-00D9FF?style=flat-square">
  <img src="https://img.shields.io/badge/SPACE-AUDIT-00FF88?style=flat-square">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF9100,50:FF00D4,100:7C4DFF&height=3&section=header" width="100%">
</p>

## 📋 MODULE OVERVIEW

| Module | What it does | Hotkey |
|--------|--------------|--------|
| Fork Install | Unpacks a fork into its own directory | F1 |
| Fork Labels | Names installs by source and date | F2 |
| Parallel Run | Keeps two forks installed at once | F3 |
| Fork Repair | Fixes a fork that will not start | F4 |
| Keys Shelf | Links one keys copy into every fork | F5 |
| Firmware Source | References a single firmware image | F6 |
| Link Check | Flags missing keys or firmware | F7 |
| Write Guard | Copies the keys instead of editing them | F8 |
| Per-Game Build | Remembers the build that ran a title | Mouse4 |
| Rollback | Restores the previous build folder | Mouse5 |
| Space Audit | Lists caches and duplicates by size | INSERT |

## 🚀 why choose yuzu fork install

- ✅ installs never collide, because every fork is sealed in its own folder.
- ✅ keys and firmware live in one place instead of three copies drifting apart.
- ✅ the build that works for a game is the build that launches it.
- ✅ every module is open on a free install, with no paid tier.

## 💡 why use it

- 🎮 a working build is kept, not replaced by whatever shipped this week.
- 🔍 a missing key link is a warning before launch, not a crash after it.
- 🧭 one keys folder means one update whenever keys change.
- ⚡ the space audit usually finds several gigabytes worth deleting.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,100:00FF88&height=3&section=header" width="100%">
</p>

## 🎮 about yuzu forks

| Field | Details |
|-------|---------|
| Original project | yuzu |
| Type | Nintendo Switch emulator |
| Forks | Community builds based on the yuzu core |
| Platforms | Windows, Linux, Android builds |
| Setup | keys file, firmware, game folder |
| Shared data | prod keys, firmware image, shader cache |

yuzu-based forks keep the same core and the same setup requirements, which is why several of them can be installed side by side from one shared shelf of keys.

## ❓ FAQ

**do i need to run it as administrator?**
yes — admin rights are required for the folders and the key links.

**does it include yuzu or the forks?**
no, it manages builds you provide and organises them without collisions.

**is it free?**
yes, every module downloads at no cost and nothing sits behind a paid version.

**can two forks share the same save folder?**
they can share a save directory on purpose, but each fork keeps its own copy by default.

**does it run on windows 11?**
yes, it targets windows 10 and 11 on 64-bit builds.

## 🔎 SEO KEYWORDS

yuzu fork install, switch emulator forks, yuzu forks manager, install yuzu fork, yuzu build manager, citron sudachi torzu, switch emulator keys, shared prod keys, switch firmware, per game emulator build, yuzu rollback, emulator folder isolation, switch emulator windows, yuzu free tool, fork comparison, emulator cleanup, yuzu fork update, switch emulator profiles, yuzu fork windows, yuzu fork install download

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:FF00D4&height=4&section=header" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=27&duration=2000&pause=500&color=00FF88&center=true&vCenter=true&width=750&lines=READY+TO+DOWNLOAD%3F;YUZU+FORK+INSTALL;SEAL+%2F%2F+SHARE+%2F%2F+LAUNCH" alt="Download now">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">⬇ get yuzu fork install</a>
</p>
