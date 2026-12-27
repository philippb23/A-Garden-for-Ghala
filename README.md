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

## Latest local checkpoint — December 27, 2026

- **Intro:** Approved “A Little World for Ghala” welcome screen and forest background are implemented locally.
- **Forgotten Gateway scene:** Four manually separated gateway PNG layers are saved locally in assets/gateway/ at 1296 × 1213 px: stationary frame, outer ring, middle ring, and inner ring.
- **Gateway background:** assets/gateway/background.jpg (3848 × 2165 px) has been added locally and confirmed to display on the Puzzle screen using a temporary absolute local file URL in CSS. The portable relative path still needs to be corrected.
- **Gateway layout:** Gateway enlarged; existing Puzzle controls moved to a side menu to avoid scrolling below the artwork. Local browser verification at different screen sizes remains.
- **Next visual task:** Remove the original forest pixels from the gateway layers, leaving transparent backgrounds. Preserve the exact 1296 × 1213 px canvas and original alignment for every layer so the rings stack correctly over the new background.
- **Puzzle logic:** The final three-ring symbols, compass alignments, three clues, and Beach-hidden medallion are specified in PROGRESS.md and PROJECT_CONTEXT.md. Rotation, artefact gating, and opening the passage to Leo still need implementation and testing.
- Code and image assets are being edited locally by the creator; this documentation update does not synchronize website code or assets to GitHub.


## Latest local checkpoint — December 27, 2026 (Beach and Gateway)

- **Gateway HTML:** The stationary frame and all three ring image layers are now present in the Puzzle screen. Six controls rotate the rings independently in 90-degree increments.
- **Gateway issue:** Rotation works, but the pivot is not at the circular socket centre. The attempted 55% horizontal transform-origin adjustment was unsuccessful. A correct shared pivot still needs to be calculated from the source artwork. Keep the aligned 1296 × 1213 px canvases unchanged.
- **Beach:** Existing two shell discoveries/messages, saved state, ocean-wave fade, and randomized seagull calls remain the foundation. Preserve the shell artwork and do not add wind ambience.
- **Next:** Finish/test the Beach, then add a separate hidden medallion beneath the Beach tree trunk. Collecting it should persist and later allow insertion into the Gateway's centre socket.
- **Afterward:** Fix the shared ring pivot, implement medallion insertion and the Sun/North, Wind/West, Stars/East checks, then connect the Gateway to Leo.
- All changes described here are local status/plans. This GitHub update changes documentation only, not website code or assets.


## Latest local checkpoint — December 27, 2026 (Gateway and medallion)

- **Gateway pivot:** Fixed locally. The creator confirmed the centred ring images now rotate around the correct shared pivot (`50.116% 44.229%`). Do not revisit it without a new issue.
- **Ring controls:** All three rings rotate independently in 90-degree increments. The creator rejected 45-degree rotation for visual reasons.
- **Puzzle solution:** Sun → NE, Wind → SW, Stars → SE. At zero degrees, those symbols start at NW, SE, and SE respectively. Validation must depend on current symbol locations, not click counts or click sequence.
- **Medallion artwork:** Created externally and added locally as `assets/gateway/ghala-medallion-layer.png`. Its socket markup/CSS is in the gateway and the overall layout has been restored. Collection, insertion, persistence, and requirement checks are not implemented yet.
- **Next:** Inspect the existing Beach tree/discovery JavaScript, then implement persistent medallion collection, socket insertion, location-based ring checks, and gateway activation into Leo's Hidden Clearing.
- The creator maintains code and assets locally. This update changes documentation only.
