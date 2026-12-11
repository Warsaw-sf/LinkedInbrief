# LinkedIn Engagement Tracker

This folder replaces the Google Sheets tracker because the Google Drive connection is disabled by the workspace administrator.

## Tracker tabs

Each CSV file represents one tab from the original five-tab tracker. Open the files in Excel, Numbers, or Google Sheets if you later have a way to import them.

- **People.csv** — Salesforce professionals, recruiters, hiring managers, and technical experts. The existing 12 candidate records are preserved. All are still **Pending review**; none are approved watchlist members.
- **Jobs.csv** — Salesforce job opportunities and application progress.
- **Companies.csv** — consulting firms, implementation partners, and end-user companies worth researching.
- **Connections.csv** — relationship history, connection-request status, conversations, and follow-up dates.
- **Weekly_Summary.csv** — weekly activity and priorities. Count only verified activity; drafted comments are not posted comments.

## Operating rules

- GitHub repository `Warsaw-sf/LinkedInbrief`, branch `main`, is the source of truth.
- Before every brief run, retrieve the latest tracker files from `main`. After approved tracker updates, commit directly to `main`.
- Never create branches or pull requests.
- Never mark a person contacted, connected, approved, or followed up unless Joanna confirms or the action is independently verified.
- Never count a drafted comment as a published comment or an application as submitted unless confirmed.
- Do not invent posting dates, activity, job status, contact history, or outcomes.
- Keep personal or sensitive information out of the tracker.
- CSV files are plain-text spreadsheet data; each file is a separate tab-equivalent. If a single multi-tab Excel workbook is needed later, these files can be imported as individual sheets.
