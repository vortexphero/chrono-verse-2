Uploading the `website/` folder to GitHub

Option A — make `website/` its own repo (recommended):

1. Change into the folder:

   cd website

2. Initialize and push:

   git init
   git add .
   git commit -m "Initial website commit"
   git branch -M main
   git remote add origin https://github.com/vortexphero/chrono-verse-2.git
   git push -u origin main

Option B — push `website/` as a subtree from the monorepo:

1. Ensure remote exists (replace `origin` and `website-repo` as needed):

   git remote add website-remote https://github.com/vortexphero/chrono-verse-2.git
   git add .
   git commit -m "Prepare website subtree"
   git subtree push --prefix website website-remote main

Quick checklist before pushing:

- Ensure `website/ChronoVerse.apk` has been moved to `../apk/` (see `../apk/README.md`).
- If the APK was previously committed to any branch, remove it from the index before pushing:

  git rm --cached website/ChronoVerse.apk || true
  git commit -m "Remove APK from website repo" || true

If you prefer, run the commands below in PowerShell from the project root to perform the move and push (do this after installing Git):

```powershell
# move APK out of website
New-Item -ItemType Directory -Path ".\apk" -Force
Move-Item -Path ".\website\ChronoVerse.apk" -Destination ".\apk\" -Force

# Option A: make website a standalone repo and push
cd website
git init
git add .
git commit -m "Initial website commit"
git branch -M main
git remote add origin https://github.com/vortexphero/chrono-verse-2.git
git push -u origin main
```

Notes:
- Ensure binary APKs are moved out (see `../apk/README.md`) before committing the website.
- Replace `<YOUR_GIT_URL>` with the repository URL you create on GitHub.
