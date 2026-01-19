# GitHub Pages Setup Instructions

## Files Included
- `index.html` - Landing page for You Know Ball
- `privacy.html` - Privacy Policy
- `terms.html` - Terms of Service

## Step-by-Step Setup

### 1. Create Repository
1. Go to github.com and sign in
2. Click the **+** icon (top right) → **New repository**
3. Name it exactly: `youknowball` (or whatever you want the URL to be)
4. Make sure **Public** is selected
5. Click **Create repository**

### 2. Upload Files
1. On your new repository page, click **uploading an existing file**
2. Drag and drop all 3 HTML files (index.html, privacy.html, terms.html)
3. Click **Commit changes**

### 3. Enable GitHub Pages
1. Go to **Settings** tab (in your repository)
2. Scroll down to **Pages** (left sidebar)
3. Under "Source", select **Deploy from a branch**
4. Select **main** branch and **/ (root)** folder
5. Click **Save**

### 4. Wait 2-3 Minutes
GitHub will build your site. When ready, you'll see:
"Your site is live at https://YOURUSERNAME.github.io/youknowball/"

## Your URLs Will Be
- Landing page: `https://YOURUSERNAME.github.io/youknowball/`
- Privacy Policy: `https://YOURUSERNAME.github.io/youknowball/privacy.html`
- Terms of Service: `https://YOURUSERNAME.github.io/youknowball/terms.html`

## For App Store
Use these URLs in App Store Connect:
- **Support URL:** `https://YOURUSERNAME.github.io/youknowball/`
- **Privacy Policy URL:** `https://YOURUSERNAME.github.io/youknowball/privacy.html`

## Update the App
Update Settings screen links to point to these URLs:
- Privacy Policy link → your privacy.html URL
- Terms of Service link → your terms.html URL
