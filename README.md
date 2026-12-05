# Computer Science Revision Hub – Cambridge IGCSE (0478)

One self-contained HTML revision resource per chapter (three for Chapter 7, five for Chapter 8). The hub page (`index.html`) links to every resource; each resource lives in its own folder as `index.html`.

| Folder | Resource | Chapter |
|---|---|---|
| `ch1-binary-loom/` | The Binary Loom | 1 Data Representation |
| `ch2-packet-post/` | Packet Post | 2 Data Transmission |
| `ch3-repair-bench/` | The Repair Bench | 3 Hardware |
| `ch4-software-symphony/` | Software Symphony | 4 Software |
| `ch5-citadel-of-the-web/` | Citadel of the Web | 5 The Internet and its Uses |
| `ch6-red-planet-outpost/` | Red Planet Outpost | 6 Automated and Emerging Technologies |
| `ch7-drawing-office/` | The Drawing Office | 7 Algorithm Design (planning) |
| `ch7-signal-box/` | The Signal Box | 7 Algorithm Design (algorithms) |
| `ch7-code-factory/` | Code Factory | 7 Algorithm Design (testing) |
| `ch8-byte-arcade/` | Byte Arcade | 8 Programming (foundations) |
| `ch8-track-day/` | Track Day | 8 Programming (loops) |
| `ch8-port-of-arrays/` | Port of Arrays | 8 Programming (nesting and arrays) |
| `ch8-code-kitchen/` | The Code Kitchen | 8 Programming (subroutines) |
| `ch8-summit-push/` | Summit Push | 8 Programming (files and the 15-mark question) |
| `ch9-data-detective/` | Data Detective | 9 Databases |
| `ch10-logic-gate-quest/` | Logic Gate Quest | 10 Boolean Logic |

## Adding a new resource
1. Create a new lowercase folder, e.g. `ch11-new-resource/`.
2. Put the resource file in it and rename it to `index.html`.
3. Add a card for it in the root `index.html`.

Folder names are case-sensitive on GitHub Pages, so keep them lowercase.

## Course bar and saved progress

Every resource's `index.html` has three small additions. Keep them if a file is ever replaced, or add them again:

- a `<nav id="cshub-bar">` straight after `<body>` – "All chapters", "Reset progress" and "Next" links, with its `<style id="cshub-style">` in the `<head>` (plus the tab icon and link-preview `<meta>` tags);
- a `<script>window.CSHUB=…</script>` straight after the bar, naming the course, folder and save key;
- a `<script id="cshub-progress">` just before `</body>` that saves and restores progress in this browser (key `cshub-igcse-<folder>-v1`) and writes a short summary to `localStorage['cshub-progress']`, which the hub pages and https://draper1974.github.io/ read to show progress bars.

`404.html` is the "page not found" page.
