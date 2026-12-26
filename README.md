# Internship application dashboard

A single-page dashboard for an internship search: response, OA, interview and offer rates, a funnel, applications per week, outcomes by month, and a flow chart of where every application went. Plain HTML and JavaScript, no build step.

**The public page shows made-up sample data.** The owner can sign in with Google to load a private sheet. Google only returns it to accounts the sheet is already shared with. No real data, sheet link or password is in this repository.

**Live demo:** https://anikabhutani.github.io/internship-dashboard/

## Run it

Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

## Use your own data

Your sheet needs a tab called `applications` with these columns: Company, Position, Link, Referral, Date Applied, OA, Interview, Offer, and optionally Instinct Applied (Yes if an AI agent sent it).

**Without sign-in:** choose "Open a CSV file". The file is read in your browser and is not uploaded.

**With Google sign-in:**

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project and enable the **Google Sheets API**.
2. Open **Google Auth Platform** and set up the app. Choose **External** and leave it in **Testing**.
3. Under **Audience**, add your own Google account as a test user. Only test users can sign in.
4. Under **Clients**, create a **Web application** client. Add your site as an authorized JavaScript origin, for example `https://YOUR-NAME.github.io` with no path. Add `http://localhost:8000` to test locally.
5. Paste the client ID into `GOOGLE_CLIENT_ID` at the top of `index.html`. It is meant to be public. Never commit the client secret; this page does not use one.

The first time you sign in, the page asks for your sheet link and remembers it in that browser only. Access is read-only and lasts about an hour, then you sign in again.
