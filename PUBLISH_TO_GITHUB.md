# Publish this as a NEW GitHub repository

**Repository to create:** `sandbox-to-syllabus`  
**Owner:** `kristinechristensen`  
**Expected GitHub Pages URL:** `https://kristinechristensen.github.io/sandbox-to-syllabus/`

1. Go to https://github.com/new, select your account, and enter **sandbox-to-syllabus**.
2. Choose **Public** for a public workshop site and click **Create repository**. Do not initialize it with a README if you plan to upload by Git from this folder.
3. Unzip this package and open a terminal in its root (alongside `index.html`).
4. Run:

```bash
git init
git branch -M main
git add .
git commit -m "Publish NCyTE Sandbox to Syllabus Flags to Futures workshop"
git remote add origin https://github.com/kristinechristensen/sandbox-to-syllabus.git
git push -u origin main
```

5. GitHub → **Settings** → **Pages** → **Deploy from a branch** → `main` and `/(root)` → Save.
6. Verify the site at https://kristinechristensen.github.io/sandbox-to-syllabus/. Confirm the new logos, the 25 challenge cards, `deployment-options.html`, the download of the 25-challenge ZIP..

**Alternative without Git commands:** Use GitHub's **Add file → Upload files** in the new repository. Upload extracted files and directories, preserving paths. GitHub Desktop is preferable if the browser uploader loses folder organization.

**Avoid publishing secrets:** The `.ctf/` configuration, API keys, passwords, and live instance exports must never be committed. This training kit includes instructor answers and flags, so do not use it as a private graded-question bank without replacing those items.
