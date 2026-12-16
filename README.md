# 🎉 Holiday Countdown & Arcade

![Version](https://img.shields.io/badge/version-4.0.0-ff6b6b?style=for-the-badge)
![Holidays](https://img.shields.io/badge/holidays-60%2B%20Global-4ecdc4?style=for-the-badge)
![Arcade Games](https://img.shields.io/badge/arcade%20games-6%20Playable-ffe66d?style=for-the-badge&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-Single%20File-e34f26?style=for-the-badge&logo=html5&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-2ecc71?style=for-the-badge)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-d63031?style=for-the-badge)

A rich, single-file interactive web application that counts down to **60+ global, cultural, seasonal, and fun holidays** in real time—complete with automatic timezone detection, a custom greeting card designer & print studio, an ambient seasonal particle engine, a Web Audio jukebox, and a 6-game Holiday Arcade.

---

## ✨ Key Features

### ⏰ Real-Time Global Countdown Engine
- **Automatic Timezone Detection:** Automatically detects your local IANA timezone (`Intl.DateTimeFormat`) with live UTC offset and real-time clock, plus a quick **Timezone Preview Switcher** (New York, London, Tokyo, Sydney, and more).
- **60+ Built-In Holidays Across All 12 Months:** Supports both fixed-date holidays (New Year's Day, Valentine's Day, Halloween, Christmas) and dynamically calculated movable holidays (Easter, Thanksgiving, Lunar New Year, Diwali, Hanukkah, Eid al-Fitr, Mardi Gras, etc.).
- **Upgraded Interactive Cards:** Each holiday card displays a live second-by-second timer, seasonal SVG backdrop patterns, a live year-progress ring (`%`), cultural descriptions, historical facts, and quick-action buttons (`Pin`, `Design`, `Print`).
- **Multiple Views & Filters:** Switch between **Grid View** and **Month-by-Month Timeline View**, filter by category (`Major`, `Cultural & Religious`, `Seasonal`, `Fun & Observances`, `My Cards & Events`), or search by holiday name, description, or month.

### 🎨 Custom Card Designer & Print Studio
- **Design Custom Cards & Personal Countdowns:** Create custom holiday greeting cards or personal countdown events (birthdays, anniversaries, vacations) and save them directly to your live countdown feed.
- **Image & Sticker Customization:** Upload your own photos from your device or choose from built-in curated festive backdrops, then decorate with stickers and themes.
- **Typography Controls:** Customize card titles, front headlines, and inside greeting messages across 4 font styles (*Festive Serif*, *Modern Sans*, *Playful Display*, *Handwritten Script*) and custom text colors.
- **High-Resolution Print & PNG Export:** Print clean, physical greeting cards via a dedicated `@media print` layout (with optional fold/cut guides) or download shareable PNG postcards.

### 🕹️ Holiday Arcade (6 Built-In Mini-Games)
Earn **Festive XP** and unlock milestone **Badges** across six playable mini-games with synthesized Web Audio sound effects and persistent high scores:
1. **Holiday Trivia Challenge** — Streak-based global holiday quiz with fun explanations.
2. **Festive Gift & Treat Catcher** — HTML5 Canvas arcade game with 4 seasonal themes and keyboard/mouse/touch controls.
3. **Holiday Memory Match** — Card-matching puzzle with multiple seasonal decks and move tracking.
4. **Holiday Word Scramble** — Timed festive word unscrambler with clues and letter shuffling.
5. **Sky Festival Fireworks Show** — Interactive timing game where you detonate rising rockets inside the Golden Supernova Zone for combo multipliers.
6. **Holiday Emoji Charades** — Guess the holiday or celebration from emoji clues.

### 🎶 Ambient Atmosphere & Jukebox
- **Dynamic Seasonal Particles:** Background canvas automatically renders falling snow, spring cherry blossom petals, summer fireflies, or autumn leaves based on the next upcoming holiday.
- **Web Audio Holiday Jukebox:** Synthesizes classic seasonal melodies (*Jingle Bells*, *Auld Lang Syne*, *Spooky Midnight*, and *Springtime Waltz*) directly in the browser with zero external audio dependencies.

---

## 🚀 Getting Started

No build tools, package managers, or backend servers are required!

1. Open `holiday_countdown.html` in any modern web browser (Chrome, Edge, Firefox, Safari).
2. All custom cards, pinned favorites, high scores, XP, and badges are automatically saved in your browser's `localStorage`.

---

## 🛠️ Built With
- **HTML5 & Canvas API** — Ambient weather effects, arcade mini-games, and high-resolution PNG card rendering.
- **Tailwind CSS (CDN) & Custom CSS** — Responsive glassmorphic UI, seasonal themes, and `@media print` greeting card layouts.
- **Vanilla JavaScript (ES6+)** — Dynamic astronomical/movable holiday date calculations, `Intl.DateTimeFormat` timezone engine, and `localStorage` persistence.
- **Web Audio API** — Procedural music synthesizer and arcade sound effects.

---

## 🔒 License & Copyright

**Copyright © 2026. All Rights Reserved.**

This software and its source code are proprietary and confidential. **No redistribution, copying, modification, public hosting, sublicensing, or commercial use** of this software or any portion of its files is permitted without explicit prior written permission from the author.
