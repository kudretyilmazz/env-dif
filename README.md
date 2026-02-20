# .env Diff

A single-page web tool for comparing two `.env` files side-by-side. Instantly spot differences, missing keys, and matching values between environment configurations.

## Features

- **Side-by-side comparison** — Paste two `.env` files and see results instantly
- **Live diffing** — Results update as you type with debounced rendering
- **Filter results** — Toggle between All, Only Left, Only Right, Different, and Same
- **Clipboard copy** — Copy individual lines, left/right values, or entire sections
- **Swap panels** — Quickly swap left and right inputs with one click
- **Example data** — Load sample `.env` files to see the tool in action
- **Stats bar** — See totals for each category at a glance
- **Responsive design** — Works on desktop and mobile

## Usage

Open `index.html` in any modern browser. No server or build step required.

1. Paste your first `.env` content in the left panel
2. Paste your second `.env` content in the right panel
3. View the comparison results below, grouped by category
4. Use filter buttons to focus on specific difference types
5. Click the copy button on any row to copy it to your clipboard

## Tech Stack

Pure HTML, CSS, and JavaScript — zero dependencies.
