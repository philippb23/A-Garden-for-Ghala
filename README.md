# A Garden for Ghala

A personal interactive birthday-gift experience built with HTML, CSS, and JavaScript.

## Overall project completion

`████░░░░░░` **42%**

**42% complete** — approximate milestone-based estimate, updated November 25, 2026.

The percentage represents progress across the whole experience, including scene development, interactions, puzzle logic, and final testing. It is a planning estimate rather than an automated code metric.

## Project progress

### Completed foundations
- Welcome screen and navigation into the Forgotten Forest.
- Forgotten Forest hub with two routes: Path of Light to the Lily Clearing and Path of Whispers to the Beach.
- Basic Lily Clearing scene with one interactive test lily, discovery counter, message panel, and discovery journal.
- Basic Beach scene with return navigation and beach background.
- Two interactive seashell discoveries, each with its own message and saved discovery state.
- Beach ambience with looping ocean waves, a gradual fade-in and fade-out, and randomized seagull calls.
- Beach audio stops when returning to the forest, keeping the ambience limited to the Beach scene.
- Leo's Hidden Clearing woodland background, bench, and Leo cutout.
- Leo's meow and purr interactions, including press-and-hold behavior and breathing ambience.
- Three hanging photo frames positioned along the tree branch.
- Clicking a hanging photograph opens the enlarged-photo viewer; it can be closed using its controls, the backdrop, or Escape.
- The three frame photos currently use `leo-photo-2.png`, `leo-photo-4.png`, and `leo-photo-6.png`.
- Frame sizing and photo fitting corrected: frames 2 and 3 preserve their full photographs with the `.photo-fit` styling.
- Leo's cutout positioned on the bench.
- Leo's cinematic introduction and temporary navigation fade sequence.
- Initial styling pass on Leo's return buttons and cinematic title.

### In progress / next priorities
- Expand the Lily Clearing from one test lily to five special lilies, each with its own discovery and message.
- Design and implement the Forgotten Gateway: a freestanding circular doorway to Leo's Hidden Clearing, secured by three independently rotating concentric rings with three illustrated symbols per ring.
- Add the missing central artefact, discovered elsewhere in the map, and the puzzle-gated opening into Leo's Hidden Clearing.
- Develop the remaining Forgotten Forest environment and path interactions.
- Keep the Beach as a calm exploration area; its existing shell discoveries may carry written clue sentences. Preserve the shell artwork and the tested waves/seagulls ambience.
- Scatter written clue sentences throughout the map to explain the three-ring alignment. The initial idea is three possible positions per ring (27 combinations), but the exact symbol distribution, rotation increments, clues, and solution remain undecided.
- Remove temporary testing shortcuts once the real progression and unlock sequence are ready.

### Final polish and testing
- Preserve discovery and puzzle progress where appropriate.
- Test all scene transitions, interactions, and navigation.
- Refine responsive layout for smaller screens.
- Polish visual consistency, transitions, accessibility, and any remaining bugs.

## Development notes
- Open `index.html` directly in a browser for local testing.
- Keep the folder structure and relative asset paths intact.
- Personal photos and private message content should remain out of the public repository unless permission to publish them has been given.
- Update the completion estimate when meaningful project milestones are finished.


## Current puzzle direction — December 21, 2026

The active puzzle concept is the **Forgotten Gateway**, replacing the earlier four-piece wooden assembly design.

- A freestanding circular stone doorway stands in the Forgotten Forest and leads to another world: Leo's Hidden Clearing.
- Its lock has exactly three independently rotating concentric rings, each containing three recognisable illustrated symbols.
- The centre has an empty socket for a missing circular artefact found elsewhere in the map.
- Written clue sentences scattered across the garden explain the correct ring alignment.
- The current target is a manageable combination space: three positions per ring (27 possible combinations), subject to final design.
- Correctly inserting the centrepiece and aligning the rings opens the gateway.
- The visual concept is not final. Production assets must separate the gateway, rotating rings, and centrepiece into layers.
- This is design only; no new puzzle artwork or code has been implemented or tested.
