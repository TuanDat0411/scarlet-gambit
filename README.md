# Scarlet Gambit — GitHub Pages package

This app scans the eight-card Scarlet Gambit row from a camera frame or screenshot, reads rank text with in-browser OCR, and classifies suit colors/shapes. It also recommends the best five cards to Play and simulates Discard choices.

1. Extract this ZIP into your existing local repo folder, replacing files when asked. Keep the `.git` folder.
2. In PowerShell in the repo folder, run `git add .`, `git commit -m "Add direct eight-card scanner"`, then `git push`.
3. In GitHub, make sure Settings → Pages → Source is set to GitHub Actions. Wait for the Pages workflow to succeed.
4. Reload the app on Android. For a game on the same phone, use a screenshot with Quét ảnh; camera scanning is for another display.

Tesseract.js downloads its OCR engine/language data on first use and runs OCR in the browser. Check the automatically read cards before relying on the recommendation. The probability model does not include Informants, seals, card history or upgraded score values.
