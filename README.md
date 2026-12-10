# Snake-Eye Duel Trainer — Fresh Build v2

Standalone GitHub Pages app configured with the exact deck list and Skill text supplied by the user.

## Files
- `index.html`: responsive app; no build step required.
- `data/deck.json`: exact 30-card Main Deck, 9-card Extra Deck, and Skill description.
- `data/scenarios.json`: eight interactive decision puzzles.
- `data/disruptions.json`: hand traps, traps, and Quick-Play Spell study library.
- `data/duel-log-notes.json`: notes from the supplied four-page Snake-Eye duel move log.

## Publish as a new GitHub Pages site
1. Unzip this project.
2. Create a new repository, e.g. `snake-eye-duel-trainer`.
3. Upload `index.html`, `README.md`, and the entire `data` folder to the repository root.
4. Open Settings → Pages.
5. Choose Deploy from a branch, branch `main`, folder `/(root)`, then Save.
6. Wait for the published URL in Settings → Pages.
7. Open the URL on iPhone/iPad and choose Share → Add to Home Screen.

## Included
Exact deck display; Skill text and once-per-Duel usage toggles; eight puzzles with explanations; disruption library with category filters; randomized five-card opening hands; browser-local accuracy tracking; mobile-friendly layout.

## Limits
This is a decision-training foundation, not a full Duel Links simulator. It does not execute every card effect, validate every chain, or automatically derive all legal combo lines. Verify card text, rulings, and the current Duel Links list in-game before treating a scenario as a guaranteed line. The replay notes preserve the source document's caveat that some details were inferred where text was unreadable.
