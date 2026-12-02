# For the agent publishing this

Goal: put this prototype live on GitHub so the founder can open it on a phone.

1. Create a new GitHub repository (suggested name: `markoni-v7`). Leave it empty: no README, licence or .gitignore.
2. Push this folder. It is already a git repo with one commit on `main`:
   ```
   git remote add origin https://github.com/<owner>/markoni-v7.git
   git push -u origin main
   ```
   (If the zip lost the `.git` folder, run `git init -b main && git add -A && git commit -m "Markoni V7 prototype"` first.)
3. Turn on GitHub Pages: repo Settings → Pages → Source "Deploy from a branch" → Branch `main`, folder `/ (root)` → Save.
   Pages on a private repository needs a paid GitHub plan; on a free plan the repo must be public for Pages to work.
4. After a minute the site is at `https://<owner>.github.io/markoni-v7/`. Open it on a phone and check: the reel loads on Project Moon at night, dragging looks around in 3D, and "More stays" at the bottom changes stay.

Notes
- No build step. `index.html` is self-contained (~9.6 MB, images embedded); three.js r128 loads from cdnjs.cloudflare.com.
- Do not commit any `.env` or key files; `.gitignore` already excludes them.
- Voice input and read-aloud use the hosting app's APIs in the claude.ai version; on GitHub Pages the prototype still works, but the mic/voice features may be unavailable depending on the browser.
