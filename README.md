# Disc Shelf (Google Sheets edition)

A shared Blu-ray / DVD / 4K UHD library hosted on GitHub Pages. The data lives in a Google Sheet in **your** Google Drive, so anyone with the page link and the library code sees the same discs on any device, and you can open the sheet any time to view or edit it.

## Setup (about 10 minutes)

### 1. Create the sheet and backend
1. Create a new Google Sheet (name it anything, e.g. "Disc Shelf").
2. **Extensions > Apps Script**. Delete the starter code and paste in `Code.gs`.
3. Change `CHANGE-ME-TO-A-LONG-PASSPHRASE` to your own **library code**, then save.
4. **Deploy > New deployment > Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Authorize when asked (Google shows an "unverified app" warning for your own script; choose Advanced > Go to project).
6. Copy the **Web app URL** (ends in `/exec`).

The script creates a **Discs** tab on first use.

### 2. Configure the page
Open `index.html` and set this line near the top of the script:

```js
const SCRIPT_URL="https://script.google.com/macros/s/YOUR-DEPLOYMENT-ID/exec";
```

### 3. Publish with GitHub Pages
1. Create a repository and upload `index.html` and this README (do **not** upload `Code.gs`; it contains your library code).
2. **Settings > Pages**, deploy from branch `main`, folder `/ (root)`.
3. Open `https://<your-username>.github.io/<repo-name>/`.

### 4. Share
Give the other person the page link and the library code. They enter the code once per device.

## Good to know
- **Access:** The web app is reachable by anyone who has its URL, but the script rejects requests without the right library code. Anyone with the code can add, edit and delete discs. Use a long passphrase and share it only with people you trust. Don't put the code in GitHub.
- **Changing the script:** After editing `Code.gs`, use **Deploy > Manage deployments > Edit > New version** so the live URL picks up the change. Changing the library code works the same way.
- **Editing in Sheets:** You can add or fix rows directly in the Discs tab; rows without an id get one automatically the next time the page loads. Keep the header row as is.
- **Speed and limits:** Each action takes a second or two. The page refreshes every 60 seconds while visible. Free Google accounts have daily script limits that a disc collection won't come near.
- **Scanning:** Camera scanning needs https (GitHub Pages provides it). "Look up title" uses a free third-party API with a small daily limit and may be blocked by the browser.
- **Backups:** Your Google Sheet is the data. You can also use Back up (JSON) and Export CSV in the page.
- ZXing (`@zxing/library@0.21.3`) is loaded from jsDelivr for barcode decoding.
