# WAMP64 Setup Kit

A small download page for classmates: the Visual C++ redistributables that WAMP needs, plus a link to the official WAMP64 installer.

## Put it online (GitHub Pages)

1. Create a new **public** repository on GitHub.
2. Upload everything in this folder (keep the `downloads/` folder). Each file is under GitHub's 100 MB limit.
   With git:
   ```
   git init
   git add .
   git commit -m "WAMP64 setup kit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```
3. In the repository go to **Settings > Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and Save.
4. After about a minute the site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`. Share that link.

## Contents

| File | What |
|---|---|
| `index.html`, `style.css` | the website |
| `downloads/` | Visual C++ 2010, 2012, 2013 and 2015-2022 (x86 and x64) |
| `SHA256SUMS.txt` | checksums to verify the installers |

WAMP64 itself is not hosted here (too large); the page links to the official download.
