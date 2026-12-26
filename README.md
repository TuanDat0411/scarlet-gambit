# Scarlet Gambit — GitHub Pages package

Includes the direct scanner version. It reads the eight-card row from a camera view of another screen or a screenshot, then estimates the best five cards to Play or cards to Discard.

1. Extract this ZIP into your existing local repo folder, replacing files when asked. Keep the `.git` folder.
2. In PowerShell in that repo folder, run:
   - `git add .`
   - `git commit -m "Add direct eight-card scanner"`
   - `git push`
3. In GitHub, confirm Settings → Pages → Source is GitHub Actions. Wait for the latest run in Actions to succeed.
4. Reload the app. If Silver Palace is on the same phone, use Quét ảnh with a game screenshot; the camera can scan a different screen.

OCR uses Tesseract.js in the browser and downloads its engine on first use. Inspect the cards it reads before using the recommendation. Scanner crops the eight-card row at the bottom of the game screen; framing and glare may require manual correction.
