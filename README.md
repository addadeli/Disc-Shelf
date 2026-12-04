# Brit and Adam’s Movie Shelf (Google Sheets edition)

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

## Main page tips
- **Collapsible sections:** **Add Disc** and **Library** each fold open and closed, and the page remembers how you left them on each device. Fold the library away while scanning a stack of discs.
- **One box for barcode or title:** Type or scan digits and the page treats them as a barcode; type words and it treats them as a title. The barcode is kept and shown under the box.
- **Scan flow:** After a live scan (or a hardware scanner's Enter key), the camera stops, the cursor is dropped so no keyboard pops up, and **Look Up Title** runs automatically. Adding a disc also clears the form without putting the cursor in any box.
- **Library views:** **Cards**, **Compact** (one line per disc) or **Posters** (grid). Group by letter, format, decade or shelf, and tap a jump chip to go straight to that group. Tap a disc in the compact or poster view to edit it. **Delete Disc** is in the edit form.
- **Sorting:** Sort by title, date added or year, and flip the order with the **Ascending / Descending** button (dates and years start newest first). Your choice is remembered.
- **Back Up, Export & Restore** is its own collapsible section, closed by default. The totals bar no longer shows a Spent figure.
- **Updating the page:** If `SCRIPT_URL` is left as the placeholder, the page uses the web app address it saved earlier on that device, so you don't have to re-enter it on devices you've already used.

## Browse page (`browse.html`)
Upload `browse.html` next to `index.html`. It's a read-only page for looking through the library (the tracker has a "Browse the library" link to it, and it links back).
- **Views:** poster grid (with a size slider), detailed list, or sortable table.
- **Filters:** search, format chips, watched/unwatched, condition, shelf and decade.
- **Sorting and grouping:** sort by title, year, date added, price, format, shelf or condition, ascending or descending; group by format, decade, shelf or watched. Clicking a table header also sorts.
- **Extras:** tap any disc for full details (with an **Edit this disc** button that opens it in the tracker's edit form), and "Surprise me" picks a random unwatched disc from whatever is showing. Your view and sort choices are remembered on each device.
- **Setup:** it uses the same library code. The page learns the Apps Script URL from the main page once it has been opened on that device; to skip that step, paste your URL into `SCRIPT_URL_OVERRIDE` near the top of the script in `browse.html`.

## Good to know
- **Access:** The web app is reachable by anyone who has its URL, but the script rejects requests without the right library code. Anyone with the code can add, edit and delete discs. Use a long passphrase and share it only with people you trust. Don't put the code in GitHub.
- **Changing the script:** After editing `Code.gs`, use **Deploy > Manage deployments > Edit > New version** so the live URL picks up the change. Changing the library code works the same way.
- **Editing in Sheets:** You can add or fix rows directly in the Discs tab; rows without an id get one automatically the next time the page loads. Keep the header row as is.
- **Speed and limits:** Each action takes a second or two. The page refreshes every 60 seconds while visible. Free Google accounts have daily script limits that a disc collection won't come near.
- **Scanning:** Camera scanning needs https (GitHub Pages provides it).
- **Look up title:** Runs through your Apps Script, in this order. (1) With a barcode and no title it asks **UPCMDB**, a physical-media database, for the title, year, format, edition and IMDb ID. (2) If UPCMDB has no match, it falls back to a free general barcode database (about 100 lookups a day). (3) With a TMDB key it then matches the film on The Movie Database: exactly, using the IMDb ID, when UPCMDB found one, which also saves the poster; otherwise it shows up to five title matches to pick from. You can also type a rough title and tap Look up to get TMDB matches.
- **Artwork and metadata:** UPCMDB is preferred for both. Its title, year, format, edition, genre, director, cast, runtime, rating, publisher, plot and IMDb ID are saved with each disc (new columns in your sheet), and its artwork is used whenever the API supplies an image. TMDB is only a fallback for posters it can't get from UPCMDB (matched by IMDb ID) and for titles UPCMDB doesn't know.
- **Artwork:** A scan starts with the best automatic image: one from UPCMDB if the API supplies it, else a product photo of that exact barcode from the free UPCitemdb database, else TMDB's default poster for the film. In the disc form, **Browse posters** shows every poster TMDB has for the film (tick "Include other languages" for regional versions, which often match home-video covers more closely), and you tap the one you want. **Use image URL** lets you paste the address of any cover image you find yourself (some sites block their images from being shown on other pages). **Remove** clears it. Artwork is saved when you tap Add disc or Save changes. To see what UPCMDB itself returns for a barcode, run `debugUpcmdb` in the Apps Script editor and read the Execution log.
- **"Rate-limited" messages:** The free backup barcode database limits by IP address, and Apps Script runs on Google servers shared with many other people, so it can refuse requests even if you've barely used it. Results are cached for 6 hours and the script pauses that database for 5 minutes after a refusal. When a barcode isn't found, the message now says which source said what, including a warning if `UPCMDB_KEY` is empty in `Code.gs` (it must be re-entered each time you paste in a new `Code.gs`), since an empty key sends every scan to the rate-limited backup.
- **UPCMDB key:** Get your API key from upcmdb.com/dashboard and paste it into `UPCMDB_KEY` at the top of `Code.gs` (it stays in your script, not on GitHub). A rejected key shows as "UPCMDB rejected the API key"; hitting the quota makes it fall back to the free database.
- **TMDB key (optional, free for non-commercial use):** Create a TMDB account, request an API key under Settings > API, and paste the v3 key into `TMDB_KEY` at the top of `Code.gs` (it stays in your script, not on GitHub). TMDB's terms require attribution: the page includes their notice, and you should also show the TMDB logo in an About/Credits spot (see themoviedb.org/api-terms-of-use for the approved logos).
- **Posters:** When you pick a TMDB match, its poster is saved with the disc (stored as a small path in a new `poster` column) and shown in the library. **Find missing posters** (bottom of the page) fills them in for discs that don't have one, using each disc's title and year. Posters load from TMDB's image servers.
- After editing `Code.gs`, run any function once to approve the "connect to an external service" permission, then redeploy a new version.
- **Backups:** Your Google Sheet is the data. You can also use Back up (JSON) and Export CSV in the page.
- ZXing (`@zxing/library@0.21.3`) is loaded from jsDelivr for barcode decoding.
