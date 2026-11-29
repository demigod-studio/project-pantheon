# Project Pantheon

**Demigod Studio** is building 10 original rival websites in 10 days with AI vibecoding. Each site takes on one of the world's most visited websites (Similarweb, August 2026).

**Live hub:** https://demigodstudio.netlify.app

Follow along: [Instagram](https://www.instagram.com/dem_igod1000/) · [X](https://x.com/dem_igod1000) · [GitHub](https://github.com/demigod-studio)

## The builds

| Day | Site | Category | Takes on | Status |
|---|---|---|---|---|
| 0 | [Demigod Studio](sites/studio) | Studio hub | n/a | [Live](https://demigodstudio.netlify.app) |
| 1 | [Argus](sites/argus) | Search | Google (#1) | Built |
| 2 | Helios | Video | YouTube (#2) | Locked |
| 3 | Iris | Photos | Instagram (#4) | Locked |
| 4 | Metis | AI chat | ChatGPT (#5) | Locked |
| 5 | Pheme | Social posts | X (#6) | Locked |
| 6 | Agora | Communities | Reddit (#7) | Locked |
| 7 | Kairos | Short video | TikTok (#9) | Locked |
| 8 | Talaria | Messaging | WhatsApp (#10) | Locked |
| 9 | Midas | Shopping | Amazon (#13) | Locked |
| 10 | Morpheus | Streaming | Netflix (#19) | Locked |

All sites are original works with original brand names. They are not affiliated with or endorsed by the websites they take on.

## Day 0: the studio site

`sites/studio/index.html` is one self-contained file: no build step, no dependencies. The 3D column in the hero is drawn by hand on a canvas.

**Preview it:** double-click `index.html`, or run `npx serve sites/studio` from this folder.

**Unlock a site on launch day:** open `sites/studio/index.html`, find the "launch controls" comment in the script near the bottom, then raise `LIVE_DAYS` and add the live link:

```js
var LIVE_DAYS = 1;
var LAUNCHED = { 1: 'https://your-argus-link.netlify.app' };
```

The matching card flips from locked to live and links to the site.

## Day 1: Argus

A search prototype: a hundred eyes, split between three sources, open as each one answers.

- **Searches:** Wikipedia, Hacker News and Open Library, straight from the browser with no API keys. It does not search the whole web.
- **Works:** live search, suggestions, source filters, result preview, phone and desktop layouts, keyboard use, reduced motion.
- **Fallback:** if a source doesn't answer, three example searches (Greek mythology, Black holes, The Odyssey) show a saved sample from 29 Nov 2026, labelled on screen.
- **Offline demo:** add `?demo=1` to the address to use only the saved samples.

`sites/argus/index.html` is one self-contained file with no build step or dependencies. The embedded fonts (Cardo and Inter) are under the SIL Open Font License, see `sites/argus/OFL.txt`. Wikipedia text is CC BY-SA 4.0.

## Folder layout

```
project-pantheon/
  sites/
    studio/     Day 0: Demigod Studio
    argus/      Day 1: Argus
    ...
```
