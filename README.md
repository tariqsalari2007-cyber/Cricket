# Cricket Live Score Pro

A beginner-friendly, single-file cricket scoring prototype.

## Run it
1. Download or clone this repository.
2. Open `index.html` in Chrome, Edge, Firefox, or another modern browser.
3. Enter two team names, player names (comma-separated), and the overs limit.
4. Start scoring.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md`.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.

## Important limitations
- Scores are saved in the current browser using local storage.
- This prototype does not provide multi-device live syncing, user accounts, cloud database, official cricket rules validation, detailed batting/bowling scorecards, or public spectator links.
- Extras are simplified: wides and no-balls add one run and do not count as legal balls; byes and leg-byes add one run and count as legal balls. A full scoring system should let the scorer enter the number of extra runs and distinguish dismissal types.
- Test and validate thoroughly before using it for an official match.
