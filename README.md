# SolarSync

A multi-page solar energy monitoring web dashboard built for an ICT lab project using **pure HTML and CSS** (no JavaScript, no frameworks, no backend). Inspired by mobile telemetry apps like Solarman Smart and adapted into an interactive widescreen desktop website.

## Features
- **Light & Dark Theme Switching:** Built-in theme toggle implemented with pure CSS so users can switch seamlessly between light and dark modes.
- **Multi-Page Dashboard Architecture:** Dedicated pages connected by persistent navigation for a realistic web-app workflow.
- **3D Hover & Pop-Out Stage:** Uses CSS `perspective`, `transform-style: preserve-3d`, and `translateZ` transitions to tilt/zoom the grid on hover while lifting nodes and metric cards.
- **Animated Power-Flow Topology:** Inline SVG energy paths with `stroke-dashoffset` animations representing solar generation, battery storage, grid exchange, and home consumption.
- **CSS-Only Interactive Controls & Reports:** Segmented report ranges (`Day` / `Week` / `Month` / `Year`) and interactive toggles powered entirely by radio/checkbox inputs and CSS selectors.
- **Telemetry & Analytics Cards:** Overview kWh cards, inverter/device specs, and multi-series SVG report visuals with tabular numerals.

## Tech Stack
- **HTML5** (semantic multi-page markup & inline SVG diagrams/charts)
- **CSS3** (`style.css` — custom properties for theming, 3D transforms, keyframe animations, `: checked` state switching)
- **Zero JavaScript**

## Project Structure
- `index.html` — Main overview dashboard and key daily metrics.
- `topology.html` — Live animated power-flow diagram with 3D hover stage.
- `analytics.html` — Power & consumption reports with multi-series SVG graphs.
- `devices.html` — Connected inverter, battery, and hardware status specs.
- `settings.html` — Plant configuration, alerts, and theme preferences.
- `export.html` — Data export and report summary view.
- `style.css` — Shared stylesheet handling layout, light/dark themes, 3D hover effects, and animations.

## Running Locally
You can open `index.html` directly in any modern browser, or serve the folder over HTTP for LAN testing and port forwarding:

```bash
npx --yes serve -l 5500
