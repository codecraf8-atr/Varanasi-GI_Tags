# The Living Legacy of Banaras

A projector-first exhibition experience about the Geographical Indication heritage of Varanasi.

## Launch

- Production site: https://varanasi-gi-tags.vercel.app/
- Direct presentation: https://varanasi-gi-tags.vercel.app/presentation.html
- Original long-form reference site: https://varanasi-gi-tags.vercel.app/index.html

The root URL opens the presentation deck. Vercel deploys updates automatically from the `main` branch.

## Projector setup

1. Connect the laptop to the projector.
2. Set the display to **1920 × 1080 (16:9)** where supported.
3. Use a current version of Chrome, Edge or Firefox.
4. Open the production URL and press **F** or use the fullscreen control.
5. Use an extended desktop (not mirrored display) if presenter notes should remain private.
6. Press **N** to open the separate presenter-notes window. Keep that window on the laptop display and the slide deck on the projector.
7. Load the presentation once while online. The service worker caches the presentation and the embedded-image source page for subsequent offline use.

> If the laptop display is mirrored to the projector, the notes window will also be visible to the audience. Use extended display mode for private notes.

## Keyboard controls

| Key | Action |
| --- | --- |
| `→`, `Space`, `Page Down` | Next slide |
| `←`, `Page Up` | Previous slide |
| `Home` | First slide |
| `End` | Closing slide |
| `F` | Toggle fullscreen |
| `N` | Open presenter notes in a separate window |
| `Esc` | Close an open craft detail panel / exit browser fullscreen |

## Included

- 10-screen, 16:9 presentation deck
- Large projector-friendly type and high-contrast dark palette
- Keyboard navigation, slide counter and progress bar
- Separate presenter-notes window synchronised with the current slide
- Clickable GI craft explorer with official registry application links
- Six-step Gulabi Meenakari process explorer
- Three-question visitor knowledge challenge
- Schematic India → Uttar Pradesh → Varanasi locator (not a legal-boundary or artisan-cluster map)
- Offline shell cache via `sw.js`
- Reduced-motion support and responsive layout

## GI references

The presentation lists eight registered craft entries associated with Varanasi and links each card to its IP India application record:

- Banaras Brocades and Sarees — application 99
- Varanasi Glass Beads — application 177
- Banaras Gulabi Meenakari Craft — application 397
- Banaras Metal Repoussé Craft — application 398
- Varanasi Wooden Lacquerware and Toys — application 457
- Varanasi Soft Stone Jali Work — application 556
- Banaras Zardozi — application 620
- Banaras Wood Carving — application 623

Banaras Metal Casting is described as a craft tradition, not as a separately verified registered GI in this presentation.

Primary sources:
- [IP India: Registered GI list](https://ipindia.gov.in/pages/gi/track/registered-gi-list)
- [IP India: Banaras Brocades and Sarees, application 99](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/99)
- [IP India: Varanasi Glass Beads, application 177](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/177)
- [IP India: Banaras Gulabi Meenakari Craft, application 397](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/397)
- [IP India: Banaras Metal Repoussé Craft, application 398](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/398)
- [IP India: Varanasi Wooden Lacquerware and Toys, application 457](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/457)
- [IP India: Varanasi Soft Stone Jali Work, application 556](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/556)
- [IP India: Banaras Zardozi, application 620](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/620)
- [IP India: Banaras Wood Carving, application 623](https://search.ipindia.gov.in/GIRPublicSearch/Application/Details/623)
- [District Varanasi: Produce](https://varanasi.nic.in/produce/)

## Image handling

The presentation reuses the embedded exhibition images from `index.html` through a same-origin hidden frame. This avoids duplicating the large image payload in the presentation file. Keep `index.html` in the project when updating the deck.
