# Kitchen Helper

Mobile-friendly menu and ingredient guide for Everyman Spielburger.
Search by ingredient or dish (typo tolerant), see a photo of each ingredient.

Single static file: `index.html`. No build step.

Deploy: Vercel or Netlify, framework "Other", build command empty, output directory `.` (root).

Photos load live from Wikipedia, so the page needs internet.

## Practice tab and game

- **Practice** tab: 10-question ingredient drill (photo to name, name to photo) weighted to your weak spots. Saves what you mix up on the phone only (`kth-practice` in localStorage) and shows tips from the ingredient notes.
- `game.html`: Kitchen Rush, a self-contained practice game (loads Three.js from cdnjs).
