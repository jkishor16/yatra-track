# YatraTrack Google Sheets backend setup

The Google Sheet and receipt folder are created in the Google account that runs setupYatraTrack(). This means Kishor can open the master Sheet directly in Google Sheets.

## One-time setup

1. Sign in to the Google account that should own the trip records.
2. Open https://script.google.com/ and create a project named YatraTrack Backend.
3. Paste the contents of Code.gs from this folder into the Apps Script editor and save.
4. Run setupYatraTrack() once and approve Google Sheets and Drive permissions.
5. Open the execution log and copy the SHEET_URL. This is your master expense Sheet.
6. Deploy > New deployment > Web app. Choose Execute as: Me. Choose Who has access: Anyone. Deploy and copy the URL ending in /exec.
7. Keep the Sheet and Apps Script project private. The Web App URL is an endpoint, not the Sheet itself.

## Profiles and permissions

- Kishor: administrator.
- Varun, Pooja and Pallavi: contributors.
- Starter PIN: 1234 for all four, as requested.
- Contributors can add shared and personal expenses and edit only their own records.
- Contributors can see shared expenses and their own personal expenses.
- Kishor can see all expenses and the full activity history.
- Only Kishor can delete; deletion is soft-delete and the row remains in the Sheet for audit.
- Activity records login, add, edit and delete events.

## Data

- Expenses tab: contributor, type, category, amount, date, note, transaction ID, receipt URL and status.
- Activity tab: timestamp, actor, action, record ID and details.
- Receipt files upload to a Drive folder owned by the Google account that deployed the script. Maximum image size is 5 MB.

## Important limitations

- This backend file is the first setup step. The current GitHub Pages frontend is still local-only until the Apps Script /exec URL is configured and the login/expense UI is integrated.
- The common PIN is for family convenience, not secure identity verification. Anyone who knows it can choose any profile.
- Keep Apps Script source private. Do not publish the Sheet or receipt folder publicly.
- Existing expenses in each phone's local browser are not automatically copied into the shared Sheet. Export a local backup before switching.
