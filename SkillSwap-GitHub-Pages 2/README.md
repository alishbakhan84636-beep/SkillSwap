# SkillSwap

A responsive student skill exchange demo. Members teach what they know, learn what they need, and use time credits instead of money.

## Run locally

Open `index.html` in a modern browser. Demo state is stored in that browser's local storage.

## Deploy with GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the repository root to GitHub Pages on pushes to `main`. The repository must be public for GitHub Free. After the first push, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions** if it is not selected automatically.

The app is static and does not require sign-in or a backend. Each browser/device has its own local demo state.
