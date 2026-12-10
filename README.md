# Enrollment Records — installable app

The app that staff open at **https://enroll.marksph.art**. It saves to a Google Sheet through Apps Script,
and keeps working when the internet goes down: changes wait on the device and upload when it's back.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `config.js` | Holds the link to your Apps Script server — the only file you edit |
| `sw.js` | Lets the app open without internet |
| `manifest.webmanifest`, `icon-*.png` | Lets phones and computers install it like an app |
| `lib/` | PDF and Excel tools, kept here so they work offline |
| `CNAME` | Tells GitHub Pages to use enroll.marksph.art |
| `apps-script/Code.gs` | The server. Goes in Apps Script, **not** on GitHub Pages |

## Setup (once)

### 1. The Google Sheet and server
1. Create a new Google Sheet (e.g. "Enrollment Records").
2. **Extensions > Apps Script**. Delete what's in `Code.gs`, paste in `apps-script/Code.gs`, and save.
3. In the function menu choose **setup**, click **Run**, and approve the permissions.
4. Go back to the Sheet and reload it. Use **Enrollment > Set login codes** to set the 6-digit admin and staff codes.
5. In Apps Script: **Deploy > New deployment > Web app**. Execute as: **Me**. Who has access: **Anyone**. Click Deploy.
6. Copy the **Web app URL** (it ends in `/exec`).

### 2. The app on GitHub Pages
1. Open `config.js` on GitHub, click the pencil, and paste the URL between the quotes:
   `window.ENROLL_API = 'https://script.google.com/macros/s/…/exec';` then commit.
2. Repo **Settings > Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
3. Under **Custom domain** it should show `enroll.marksph.art`. Tick **Enforce HTTPS** once it's available.

### 3. The web address
At the company that manages marksph.art's DNS (the same place you set up tlc.marksph.art), add:

| Type | Name | Value |
|---|---|---|
| CNAME | `enroll` | `msaligumba-hub.github.io` |

It can take a few minutes to an hour to start working.

### 4. Your Google Form (optional, but no more CSV files)
In the Google Form: **Responses > Link to Sheets > Select existing spreadsheet** and pick the Enrollment Records sheet.
New answers then appear in the app under **Applications** by themselves.

## On each phone or computer
1. Open **https://enroll.marksph.art** and log in with the code **while online** (once per person per device).
2. Install it: on iPhone, Share > **Add to Home Screen**. On Android/Chrome, menu > **Install app**.
3. From then on it opens even without internet.

## Updating later
- **App changes:** replace the files on GitHub, and change `VERSION` in `sw.js` (e.g. `enroll-v2`) so devices pick them up.
- **Server changes:** paste the new `Code.gs`, then **Deploy > Manage deployments > Edit > Version: New version > Deploy**. The URL stays the same.
- **Changing login codes** (Enrollment > Set login codes) signs everyone out; each person logs in again once while online. Changes still waiting on a device are kept and upload after that login.
