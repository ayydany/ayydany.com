---
title: 'Migrating My Olympics Visualization to React & Bun'
date: 2026-03-29 14:00:00
tags:
  - react
  - d3
  - bun
  - typescript
  - projects
  - migration
---

It's been a while since I first built my Olympics Visualization project. Back then it was plain JavaScript with jQuery and D3.js. It did the job, but the more features I added, the harder it got to maintain.

So I decided it was time for a complete overhaul, and moved the whole thing to React, TypeScript and Bun, following the Bulletproof React architecture.

## Why migrate?

The original version was classic spaghetti, jQuery selectors and manual DOM manipulation all over the place. Adding a new chart, or changing something like the selected year or country, meant carefully keeping several parts of the app in sync.

With React the view stays in sync with the state on its own. TypeScript catches errors while I'm writing instead of at runtime, and Zustand replaced the global variables, which made the complex filters a lot easier to handle. Switching from a traditional Node.js setup to Bun and Vite also made developing it much faster.

## Organizing it

I went with the Bulletproof React pattern to keep things organized as the project grows. Instead of one flat `components/` folder, functionality is grouped into "features".

The main one here is the Dashboard, which holds all the visualizations:

- `src/features/dashboard/components/Worldmap.tsx`
- `src/features/dashboard/components/Bubblechart.tsx`
- `src/features/dashboard/components/Linechart.tsx`
- `src/features/dashboard/components/Scatterplot.tsx`

So everything related to one part of the app is easy to find.

## Getting D3 and React to coexist

This was one of the bigger challenges. What I settled on is that React handles the lifecycle and the container, and D3 does the actual rendering inside a `useEffect` hook.

For the Worldmap I used a custom D3 Mercator projection, which gave me:

- pan and zoom, with `d3-zoom`
- a diagonal hatching pattern for countries with no data, using SVG `<defs>`
- updating colors and selections without re-rendering the whole SVG

## State with Zustand

The drill-down (Sport → Discipline → Event) and selecting multiple countries (up to 4) were some of the most complex parts of the original app.

With Zustand there's now a `useYearStore` that handles all of it globally. I even added a Ctrl + Click on the map to quickly focus on a single country, which clears all the other selections.

{% asset_img olympics-state.svg '"From global variables to a Zustand store" "From global variables to a Zustand store"' %}

*The same state, before and after.*

## Tooltips with React portals

The old version used `d3-tip`, which sometimes had buggy positioning. For the new one I built my own tooltip component using React Portals.

It renders at the document body level, so it never gets cut off by a container. I also styled it with Catppuccin colors and added some rich HTML content, including the gold, silver and bronze medals (🥇🥈🥉) to match the original.

{% asset_img olympics-tooltip.svg '"From d3-tip to a React portal" "From d3-tip to a React portal"' %}

*Goodbye d3-tip.*

## Testing with Vitest

For the first time, this project has a proper test suite. I'm using Vitest for unit and integration tests, it's really fast (thanks Bun) and works nicely with React Testing Library.

## Wrapping up

This wasn't only about using newer tools, I wanted a base I can keep building on. It's cleaner, safer and a lot more fun to work with.

You can check out the source code, React version included, over on my GitHub!
