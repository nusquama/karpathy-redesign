# karpathy-redesign

A modern redesign of [karpathy.ai](https://karpathy.ai) with a paper-terminal aesthetic.

**0 frameworks · 2 files · pure HTML + CSS**

## What's in it

- `index.html` — all of Andrej Karpathy's actual content (timeline, talks, projects, publications, writing) sourced from his live site
- `style.css` — single stylesheet, ~400 lines, with auto light/dark mode

## Design choices

- **Light mode** background `#EFEEE8` (warm cream / paper)
- **Dark mode** background `#202020` (classic terminal)
- Auto-switching via `prefers-color-scheme`
- Inter sans-serif (system fallback) for body, monospace for dates and section headers
- Terminal window chrome with macOS-style traffic light dots
- Dashed timeline rules
- Animated SVG loss curve in the header (CSS animation, no JS) — realizing Karpathy's own commented-out idea from line 9 of his real source HTML
- Org logos in the timeline
- 22 featured talks, 14 publications, 30 blog posts (GitHub blog + Medium + Bear Blog), 8 projects

## Why

> 0 frameworks were used to make this simple responsive website because I am becoming seriously allergic to 500-pound websites.
> — Andrej Karpathy

This redesign keeps that philosophy. Two static files, no build step, no JavaScript framework. The only JS is a small inline script that decodes Karpathy's email via ROT13 — preserved exactly from his original source.

## Live

GitHub Pages: https://nusquama.github.io/karpathy-redesign/

## Credit

All content (text, images, links) belongs to Andrej Karpathy and is sourced from his live site at karpathy.ai. This is an unofficial redesign — not affiliated with Karpathy or Eureka Labs.
