# Caption Studio

Browser-based caption tool for Tamil and other Indian languages: auto captions (Whisper), Tanglish,
translation, lyric videos, short-film subtitles, 50+ styles, export with burned-in captions.
Everything runs on the visitor's device — videos are never uploaded.

This is a static site: one `index.html`, no build step, no server.

## Before you publish
1. Open `index.html`, search for `FEEDBACK_URL`, and replace the placeholder email with your own email or Google Form link.
2. Have a lawyer review the *Terms & privacy* text inside `index.html` (it is only a template).
3. Check that the name "Caption Studio" is free to use (domain + trademark).

## Deploy on GitHub Pages

### Option A: GitHub website only (no tools to install)
1. Create a GitHub account, then **New repository** (name e.g. `caption-studio`, set to **Public**).
2. On the empty repo page click **uploading an existing file**, drag in `index.html`, `404.html`, `robots.txt`,
   `.nojekyll`, `.gitignore` and `README.md`, then **Commit changes**.
   (If `.nojekyll` will not upload, skip it — the site works without it.)
3. Go to **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**,
   pick branch **main**, folder **/ (root)**, press **Save**.
4. Wait 1–2 minutes. Your site is live at `https://YOUR-USERNAME.github.io/caption-studio/`.

### Option B: Git on your computer
```bash
cd caption-studio-github          # the unzipped folder
git init
git add .
git commit -m "Caption Studio beta"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/caption-studio.git
git push -u origin main
```
Then do step 3 above (Settings → Pages → Deploy from a branch → main → / (root)).

## Updating the site
Edit `index.html`, commit and push (or upload the new file on GitHub). Pages redeploys automatically in a minute or two.
If you do not see changes, hard-refresh the page (Ctrl + Shift + R).

## Custom domain (optional)
1. Buy a domain. In **Settings → Pages → Custom domain** enter it and save (GitHub creates a `CNAME` file).
2. At your domain registrar add the DNS records GitHub shows you, then tick **Enforce HTTPS**.

## Good to know
- Free GitHub Pages needs a **public** repository, so the code will be visible. Pages from private repos needs a paid plan.
- First use needs internet: fonts and AI libraries load from Google Fonts and jsDelivr, and models download from Hugging Face. They are cached afterwards.
- Works best in Chrome, Edge or Brave on a computer.
- Choose a licence for the repo (Add file → Create new file → `LICENSE`) if you want others to know how they may reuse the code, or leave it unlicensed to keep all rights.
