# Kingstown Sound Tower Records

![NETZAR visitors](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fabacus.jasoncameron.dev%2Fget%2Fkingstown-sound-tower%2Fnetzar-visitors&query=%24.value&label=NETZAR%20visitors&color=black&cacheSeconds=300)

Website for Kingstown Sound Tower Records (independent record label) and NETZAR (marketing and connectivity), with a 3D logo, speaker tower and 3D PDF reader.

## Put it online

1. Create a new public repository on GitHub.
2. Choose **Add file > Upload files**, drop in all the files from the zip, then commit.
3. Open **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Icons and installing

- `favicon.ico`, `favicon-16.png`, `favicon-32.png`: browser tab icon.
- `apple-touch-icon.png`: iPhone and iPad home screen.
- `icon-192.png`, `icon-512.png` and the two `maskable` versions: installed app icon.
- `manifest.webmanifest`: app name, colours and icons.
- `sw.js`: keeps a copy of the site for offline use.

To install, open the live site. In Chrome or Edge use the **Install app** button or the install icon in the address bar. On iPhone or iPad, open it in Safari, tap **Share**, then **Add to Home Screen**.

Keep every file in the same folder as `index.html`.

## The visitor counter

The badge above counts people who open NETZAR from this website. Each browser is counted once.

- It reads as an error until the first visitor clicks through.
- The badge can take about 5 minutes to update.
- Exact number: https://abacus.jasoncameron.dev/get/kingstown-sound-tower/netzar-visitors
- It uses the free [Abacus](https://v2.jasoncameron.dev/abacus) counting service. It is a public counter, so treat the number as a guide. A counter unused for 6 months expires.
- People who go to NETZAR some other way are not counted.

## Change details

Email, NETZAR link and counter address are near the top of the `<script>` in `index.html`.

## Legal pages

Terms, copyright and privacy are in the "The small print" section of `index.html`. They are a starting draft, so have an attorney check them.

&copy; 2026 Kingstown Sound Tower Records and NETZAR. All rights reserved.
