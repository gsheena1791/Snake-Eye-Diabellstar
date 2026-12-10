# Snake-Eye Duel Trainer — Complete Edition

This is one standalone GitHub Pages app combining Duel Trainer v2 with a guided combo and interruption simulator.

## Features
- Dashboard and local progress tracking
- Eight chess-style decision puzzles
- Guided combo & interruption simulator
  - Random 5-card going-first or 6-card going-second hand from the exact Main Deck
  - Select an opponent interaction and timing window
  - Make a tactical decision and receive feedback
  - Session practice log
- Disruption Lab for hand traps, traps, and Quick-Play Spells
- Exact Main Deck, Extra Deck, and Eyes of Sovereign Defiance Skill reference
- Once-per-Duel Skill reminders
- Opening-hand generator

## Important limitation
The new simulator is a guided tactical trainer, not a full Duel Links rules engine. It does not execute every card effect, reproduce the live chain system, or automatically certify every combo as legal. Verify exact card text, current Duel Links legality, and rulings in-game.

## Publish on GitHub Pages
1. Download and unzip this project.
2. Create a new GitHub repository (for example, `snake-eye-duel-trainer`).
3. In the repository, choose **Add file → Upload files**.
4. Open the unzipped `snake-eye-duel-trainer-v2` folder and upload the contents inside it: `index.html`, `README.md`, and the `data` folder. Do not upload only the ZIP.
5. Commit the upload to the `main` branch.
6. Open repository **Settings** → **Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch **main** and folder **/(root)**, then click **Save**.
9. Wait a minute or two and refresh the Pages screen. GitHub will show your published URL, usually `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
10. Open the URL on your phone or tablet. On iPhone/iPad, use Share → **Add to Home Screen**.

## Updating
Upload replacement files to the same repository, commit the changes, and GitHub Pages republishes automatically.
