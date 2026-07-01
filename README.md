# Hermes Workspace Site

Simple GitHub Pages site for Google OAuth consent screen verification.

## Deployment Steps

### 1. Create the repository

1. Go to https://github.com/new
2. Repository name: `hermes-workspace`
3. Make it **Public** (required for GitHub Pages free tier)
4. Don't initialize with a README (we have files ready)

### 2. Push the files

```bash
# From your local machine, not the Hermes server
cd /path/to/hermes-workspace-site
git init
git add .
git commit -m "Initial commit: homepage and privacy policy"
git remote add origin https://github.com/erictraaaan/hermes-workspace.git
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to https://github.com/erictraaaan/hermes-workspace/settings/pages
2. Under "Branch", select `main` and `/ (root)` folder
3. Click Save
4. Your site will be live at `https://erictraaaan.github.io/hermes-workspace/`

### 4. Verify domain ownership in Google Search Console

1. Go to https://search.google.com/search-console
2. Add property: URL prefix = `https://erictraaaan.github.io/hermes-workspace`
3. Choose **HTML file** verification method
4. Download the `googleXXXX.html` file they give you
5. Add it to this repo and push
6. Click Verify in Search Console

### 5. Update OAuth consent screen

1. Go to https://console.cloud.google.com/apis/credentials/consent?project=concert-calendar-500222
2. **App name**: Change from "Hermes" to **"Hermes Workspace"**
3. **Home page URL**: `https://erictraaaan.github.io/hermes-workspace/`
4. **Privacy policy URL**: `https://erictraaaan.github.io/hermes-workspace/privacy-policy.html`
5. **Authorized domains**: Add `erictraaaan.github.io`
6. Scroll to **Test users** — make sure your email is listed
7. Save

### 6. Submit for verification

1. On the OAuth consent screen page, click **"Submit for Verification"**
2. Fill in the form noting this is a **personal use only** application
3. Select the `https://www.googleapis.com/auth/calendar` scope that requires verification
4. Submit — Google typically takes a few days for personal-use apps

### 7. Re-authenticate after publishing

Once verified (or while waiting), come back to me and I'll run the OAuth flow again to get a permanent token.
