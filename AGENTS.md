# solar-lunar-times

Static site showing upcoming sunrise/sunset/twilight, moon phase/rise/set, live sun/moon position, and golden/blue hour for the user's location, deployed to GitHub Pages at https://evgeniyarbatov.github.io/solar-lunar-times/.

## Structure

- `site/` — React + Vite app. `src/astro.js` computes upcoming solar/lunar events with `suncalc`; `src/dataUtils.js` has formatting helpers; `src/App.jsx` handles geolocation + render.
- `.github/workflows/deploy.yml` — unit tests, build, publish `site/dist` to GitHub Pages on push to `main`.

## Commands

- `make site` — site dev server
- `make test` — site unit tests + Playwright screenshot test (installs npm deps, Chromium and its system libraries)

## Design principles

- **Answer in seconds, outdoors, on a phone:** is it light enough, where is the moon, when does that change?
- **Calculate in the browser.** Times are never generated on a server.
- **About a minute of accuracy** at mid-latitudes near sea level. Terrain is not modelled.
- **Out of scope:** weather, training plans, accounts and sync.

## Before you finish a change

- Search for functions, files, settings and dependencies the change left unused, and delete them. Don't comment code out.
- In the same commit, correct whatever the change made wrong in `README.md`, `docs/` and this file. Fix stale lines you come across.
- If the project's purpose or audience changed, rewrite the opening of `README.md` and this file, and propose a new GitHub description.
- Run the tests. The `upkeep` workflow also fails on broken doc links, documented `make` targets that don't exist, and unused Python code.
