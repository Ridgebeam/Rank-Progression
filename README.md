# Tulsa Kung Fu — Student Rank & Testing Readiness

A private tracker for the Sifu: who is ready to test, who started when, attendance, days at level, and programs.
It runs entirely in the browser and can be installed on a phone like an app.

## Your roster stays on your device
- **No student data is stored in this repository or on GitHub.** Never add a CSV, names, or birthdates to the repo.
- Upload your monthly CSV in the app. It is read in the browser and saved **only on that device**, in that browser.
- Open the app later and your roster is already there. Use **Clear saved data** to remove it.
- If you clear the browser's data or switch phones, just upload the CSV again. Keep the CSV file itself somewhere private (not GitHub).

## Install on Android
1. Open the site in **Chrome** and wait a few seconds.
2. Tap the **Install app** button (or Chrome menu ⋮ → **Install app**).
3. Open it from the home screen. After the first load it also works offline.

On iPhone: Share → **Add to Home Screen**.

## See who started when
- Sort menu → **Newest Students (Started Most Recently)** or **Training Tenure (Longest First)**.
- Tap the **Training Tenure** column header in the table to flip between the two.
- Each student shows their start date ("since …").

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | Install settings (name, colors, icons) |
| `sw.js` | Makes the app installable and available offline |
| `icon-*.png`, `apple-touch-icon.png` | App icons |

## Updating the app
Replace the files in the repo (GitHub → Add file → Upload files → Commit). If you change `sw.js`, also bump `VERSION` inside it so phones pick up the new copy. If you change the icons, bump the `?v=` number in `manifest.json` and `index.html`, then remove and reinstall the app on the phone.
