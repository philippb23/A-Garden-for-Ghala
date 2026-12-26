# A Little World for Ghala

A personal interactive birthday-gift experience built with HTML, CSS, and JavaScript.

**Birthday: December 28, 2026**

For the live development state and short-term priorities, see [PROGRESS.md](./PROGRESS.md). For the full creative brief and handover, see [PROJECT_CONTEXT.md](./PROJECT_CONTEXT.md).

## Current focus — December 26, 2026 (evening)

The goal is a complete, working experience by the birthday. Prioritize small, testable steps and avoid optional redesigns.

### Current local progress
- **Intro:** Updated locally to “A Little World for Ghala,” with the approved subtitle, supporting copy, invitation, and **Enter the World** button. The Twilight-inspired Pacific Northwest forest background at `assets/backgrounds/intro_page.jpg` now loads in Chrome.
- **Forgotten Forest:** Forest hub and paths are in progress; keep the floating storybook-style destination labels rather than wooden signposts or cards.
- **Beach:** Two shell discoveries/messages, saved state, wave ambience, and randomized seagull calls are implemented locally. Finish and test these; do not alter shell artwork and do not add wind ambience.
- **Lily Clearing:** One test special lily, discovery counter, message reveal, and Discovery Journal are implemented locally. Expand to five unique special lilies and finish journal/persistence behaviour.
- **Forgotten Gateway:** Agreed design is a freestanding circular stone doorway with three independently rotating rings, three recognizable symbols per ring, and a separate centre artefact. It is not implemented yet.
- **Hints:** Environmental clue sentences still need to be written and placed throughout the world.
- **Leo's Hidden Clearing:** Existing autumn scene and Leo interactions should be preserved; test the final gateway connection.

### Immediate work order
1. **December 26:** Finish and test the Beach.
2. **Next:** Finish Lily Clearing and its five special discoveries/journal.
3. **Then:** Implement the Forgotten Gateway, centre artefact, distributed hints, and progression into Leo's Clearing.
4. **Before gifting on December 28:** Run an end-to-end test and fix critical issues.

## Project structure
- `index.html` — page structure
- `css/` — styling
- `js/` — interactions and navigation
- `assets/` — backgrounds, images, and audio

## Development notes
- Open `index.html` directly in Chrome for local testing.
- Keep relative asset paths intact; CSS asset paths are relative to the CSS file.
- The creator maintains code and assets locally and synchronizes them separately. Documentation updates do not mean the repository's code/assets match the latest local copy.
- Keep private photographs and personal message content out of the public repository unless permission to publish them has been given.
- Do not mark a feature complete until it has been implemented and tested.
