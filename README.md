<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=NEWJEANS&fontSize=54&fontColor=00F5D4&desc=Fan%20Archive%20%C2%B7%20Unofficial%20fan%20page&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="NEWJEANS" width="100%" />

# 🐰 NewJeans — Fan Archive

**An unofficial archive of NewJeans moments. Gallery, music videos, discography, stages and a guestbook on one page.**

<a href="https://bigad2007.github.io/New-Jeans/"><img src="https://img.shields.io/badge/Open_the_archive-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live site" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Non--profit_fan_project-9B5DE5?style=for-the-badge&labelColor=000000" alt="Fan project" />

</div>

---

## ⚠️ Important notice

> This is a **non-profit fan archive made purely out of fandom**.
>
> - Commercial use, redistribution and unauthorized reuse are **strictly prohibited**.
> - This site has **no connection whatsoever with ADOR · HYBE or any related rights holder**.
> - All music, images and video are the property of **ADOR · HYBE · NewJeans** and their respective rights holders.
> - If you fork or reference it, please keep it for the **same fan purpose** only.

---

## ✨ What is on the page

| Section | Content |
|---|---|
| 🎬 Hero | Type-led opening with a marquee strip |
| 📸 Gallery | Photo grid of the members |
| 🎥 Music videos | YouTube thumbnail cards → **play in a modal** |
| 👤 Members | Five profile cards |
| 💿 Discography | Albums and releases |
| 🕰️ Timeline | From debut to now |
| 🎤 Stages | Performance history |
| 🎵 Player | Mini player at the bottom (track list · play · seek) |
| 💌 Guestbook | Anonymous messages, one-hour cooldown |

---

## 🧠 How it works

A single static page. No server, no login; every interaction finishes inside the browser.

```mermaid
flowchart TD
    A["index.html loads"] --> B["Scroll reveal<br/>IntersectionObserver"]
    A --> C["Music video cards<br/>YouTube thumbnails"]
    A --> D["Initialise the mini player"]
    A --> E["Render the guestbook"]

    C -->|"card click"| C1["Open modal<br/>inject embed URL into an iframe"]
    C1 -->|"backdrop click / close"| C2["Clear the iframe src<br/>close the modal"]

    D --> D1["Play button"]
    D1 -->|"play"| D2["Tick progress every second<br/>advance at the end of a track"]
    D1 -->|"pause"| D3["Stop the timer"]
    D --> D4["Auto-advance every 30s<br/>(while not playing)"]
    D --> D5["Click the progress bar → seek"]

    E --> E1["Read the list from localStorage"]
    E1 --> E2{"Within the 1-hour cooldown?"}
    E2 -->|"yes"| E3["Show remaining time · lock input"]
    E2 -->|"no"| E4["Write a message → save<br/>start cooldown · refresh list"]
```

### Details that matter

1. **Scroll reveal** — `IntersectionObserver` adds a `visible` class only to elements entering the viewport. No scroll position maths, so it stays smooth.
2. **Video modal** — each card only holds a YouTube ID; the `iframe` is created the moment you click. Closing clears `src` so playback really stops.
3. **Player** — a simulated player driven by **track titles and durations** rather than audio files. It advances the position every second, and clicking the bar seeks to that point.
4. **Guestbook** — anonymous messages are stored in `localStorage`. They are visible only in the same browser, and a **one-hour cooldown** keeps spam out. The remaining time counts down every second.
5. **No language switcher in the page** — the on-screen copy is mostly Korean, with Latin labels (e.g. `Members`) used as decoration.

---

## 🗂️ Structure

```text
New-Jeans/
├── index.html   # markup · styles · all interaction (single file)
└── README.md
```

---

## 🚀 Run

```bash
git clone https://github.com/bigad2007/New-Jeans.git
cd New-Jeans
python3 -m http.server 8000
# http://localhost:8000
```

- No install, no build.
- Already deployed: <https://bigad2007.github.io/New-Jeans/>
- The guestbook uses `localStorage`, so it is **per browser**. You will not see other people's messages.

---

## ⚠️ Caveats

- Gallery images **reference external URLs** from news outlets and communities. If the original disappears, the image breaks.
- YouTube videos may not play depending on each video's visibility.
- With no server, guestbook messages stay **on your device only**. Clearing browser data erases them.
- This is not an official page. For announcements and schedules, check the official channels.

---

<div align="center">

### 🔗 Made by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> · non-profit fan project</sub>

</div>
