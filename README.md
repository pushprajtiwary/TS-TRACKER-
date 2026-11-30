# 1-5K — TS Tracker

A single-page site (`index.html`). No build step is needed.

## 1. Put it on GitHub
1. Sign in at github.com and click **+** (top right), then **New repository**.
2. Name it `1-5k-tracker` and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` (and this README), then click **Commit changes**.

## 2. Host it on Vercel
1. Go to vercel.com and choose **Sign up / Log in → Continue with GitHub**.
2. Click **Add New… → Project**, find `1-5k-tracker` and click **Import**.
3. Leave every setting as it is (Framework Preset: **Other**) and click **Deploy**.
4. In about 30 seconds you'll get a link like `https://1-5k-tracker.vercel.app`.

Every time you change `index.html` on GitHub, Vercel updates the site by itself.

## Live data
The tracker reads the TS TRACKER Google Sheet live when the page opens.
That needs the sheet shared as **Anyone with the link → Viewer**.
If it can't read the sheet, it shows the built-in 30 Nov 2026 snapshot.
