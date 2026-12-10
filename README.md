# Snake-Eye Duel Trainer — New Build

This is a fresh, standalone static web app. It does not modify or depend on the previous repository.

## Files
- `index.html` — complete app; works on GitHub Pages without a build step.
- `data/deck-template.json` — placeholder structure for the verified deck list.
- `data/disruption-library.json` — starter interruption reference library.

## Run locally
Open `index.html` in a modern browser.

## Publish as a brand-new GitHub Pages site
1. Create a new GitHub repository, for example `snake-eye-duel-trainer`.
2. Choose **Public** (or use a plan that supports Pages for private repositories).
3. Upload `index.html`, `README.md`, and the `data` folder to the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub to publish the site. The URL will appear in the Pages section.
8. Open that URL on your phone and use **Share → Add to Home Screen** on iOS.

## Current scope
This first standalone build includes:
- Dashboard and browser-local progress tracking.
- Three interactive decision puzzles.
- A disruption reference lab covering hand traps, traps, and Quick-Play Spells.
- Editable local deck-list fields and opponent-card selection.

## Important next build step
The current uploaded deck screenshot is not reliably readable enough to transcribe every card and count. Replace the deck template with the exact 30-card Main Deck and 9-card Extra Deck before enabling deck-specific combo validation. The app intentionally does not claim that all listed disruption cards are currently legal or equally common in Duel Links. Validate card legality against the current Duel Links Forbidden/Limited List and the in-game card text.

## Training-source note
The earlier duel-move log supplied for this project describes a first-turn line involving Divine Temple of the Snake-Eye, Oak, Poplar, Diabellstar, and Flamberge, followed by opponent-turn interaction and a Turn 3 Flamberge/Amblowhale line. It also notes that the replay author inferred some details where the replay text was unreadable. Treat those inferred details as provisional until checked against the replay/card text.
