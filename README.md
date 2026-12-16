# Workout Tracker

Push/Pull/Legs workout log. Runs in the browser, installable on a phone, works offline.

## Publish on GitHub Pages
git init
git add .
git commit -m "First version of workout tracker"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/workout-tracker.git
git push -u origin main

Then: repo Settings > Pages > Deploy from a branch > main / (root).
Live at https://YOUR-USERNAME.github.io/workout-tracker/

## Updating
Edit index.html, change CACHE in sw.js (gym-v1 -> gym-v2), then:
git add . && git commit -m "Update" && git push
