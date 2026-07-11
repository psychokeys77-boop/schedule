# Build the APK automatically with GitHub Actions

This project now includes two workflows in `.github/workflows/`:

## 1. `build-apk.yml` — builds on every push
- Runs automatically every time you push to `main` (or `master`)
- Builds a debug APK
- You download it from the **Actions** tab of your repo, under the run's "Artifacts" section
- Good for quick testing after every change

## 2. `release-apk.yml` — creates a downloadable release link
- Runs when you push a version tag like `v1.0`
- Builds the APK and attaches it to a GitHub **Release**
- This gives you a permanent, clean download link you can send to anyone —
  no GitHub login needed to download it

## Setup steps

1. Create a new repository on GitHub (public or private, either works).
2. Push this whole `ClassFlowApp` folder to it:
   ```
   cd ClassFlowApp
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
3. Go to your repo on GitHub → **Actions** tab. You'll see "Build APK" running automatically.
4. When it finishes (a few minutes), click on the run → scroll down to **Artifacts** →
   download `ClassFlow-debug-apk` (a zip containing the `.apk`).

## To get a public download link instead (recommended for sharing)

1. Tag a version and push it:
   ```
   git tag v1.0
   git push origin v1.0
   ```
2. This triggers `release-apk.yml`, which builds the APK and creates a Release.
3. Go to your repo → **Releases** (right sidebar) → you'll see `v1.0` with `app-debug.apk`
   attached. That link works for anyone, even without a GitHub account.
4. Share that release link with everyone who needs the app.

## Notes
- This is a **debug** build (unsigned), which is fine for sharing directly and installing
  via "unknown sources." If you ever want to publish to the Play Store, that needs a signed
  release build — happy to set that up when you're ready.
- Every time you tag a new version (`v1.1`, `v1.2`, ...), a fresh Release + APK is created
  automatically — no manual building needed.
