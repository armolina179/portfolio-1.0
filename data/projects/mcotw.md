---
title: Summitfolk
fullTitle: Summitfolk (formerly Mountain Communities of the World)
type: Site
status: complete
date: 2026
dates: 'May - Jul. 2024 (original), Dec. 2026 (redesign)'
role: Designer & Developer
stack: 'HTML, CSS, JavaScript, GSAP (Flip, CustomEase), WebGL, View Transitions, GitHub, Vercel'
tools: 'Figma, Adobe Creative Suite, Visual Studio Code'
video: 'https://res.cloudinary.com/drms0y8jz/video/upload/f_auto,q_auto/v1796622444/summitfolk_by43ly.mp4'
image: '/assets/projects/summitfolk/icon-flat.webp'
link: 'https://summitfolk.vercel.app/'
linkLabel: Visit the website
---

## Overview

Summitfolk is an educational website about mountain communities around the world: who lives there, how they live, and why mountains matter. It began in 2024 as Mountain Communities of the World and was redesigned in 2026 with a warmer, hand-drawn identity, an explorable world map with photo galleries for every continent, and motion that connects each page to the next. The writing was reworked so young students can follow it, while still serving educators and the general public.

Key takeaway: Motion and texture work best when they guide attention. Building a website for a young student audience can be a great challenge in restraint and deliberate design choices.

## The Work

The redesign kept the original content and structure, then rebuilt the look, the motion and the map from the ground up, page by page in Figma first and code second.

### Research →

Revisited the original research on biodiversity, freshwater and cultural heritage across six continents, then expanded it to 16 featured communities, from Inughuit hunters in Greenland to Tigrayan teff farmers in Ethiopia and Ngāi Tahu country in Aotearoa New Zealand. Every continent's notes were rewritten in plain language for students around 10 to 12 years old.

### Planning →

New butter-yellow, amber and cream palette with lime buttons and bark-brown text, set in Mudstone Sans and Etna. Every card shares one visual language: a wobbly hand-drawn border, a hard offset shadow, and a hover that presses the element onto its shadow. Spacing follows a small custom scale so the CSS stays lean.

### Prototyping →

Plain HTML, CSS and JavaScript with no build step. GSAP Flip morphs the hero between the home and About layouts, and the browser's View Transitions API morphs the hero into the world map between pages. The hero video runs through a custom WebGL CMYK-halftone shader, and SVG filters add the wobble and grain. The map opens a continent panel on the side away from the click, with a swipeable gallery built on CSS scroll-snap. Content lives in one data file, so adding a community is a single entry.

### Testing →

Tested in headless Chrome at desktop and phone widths, capturing transitions frame by frame to tune timing. Reduced-motion preferences turn every animation off, the gallery and map work by keyboard, and the mobile layout stacks the map, prompt and continent panel so nothing overlaps.

### Output →

A lighter, faster site (jQuery and Slick removed) that feels hand-made and playful while staying accessible, deployed on Vercel from GitHub.

## Reflection

- Native browser features (scroll-snap, View Transitions, SVG filters) covered most of what used to need libraries
- Designing in Figma first and matching measurements exactly made the motion feel intentional rather than added on
- Next: search and filter by region, more communities per continent, and a seamless looping gallery
