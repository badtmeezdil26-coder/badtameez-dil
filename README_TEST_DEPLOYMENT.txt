BADTAMEEZ DIL — COMPLETE ISOLATED TEST PACKAGE

PACKAGE CONTENTS
- Index.html: original 26 November page; original layout, form fields, group registration, policy modal, admin interface and direct google.script.run integration retained. Only the scanner URL is a TEST placeholder.
- Code.gs: backend from the confirmed Badtameez_Dil_Final_v2.zip source package.
- TicketDownload.html: matching ticket-download page from that source package.
- scanner-test.html: matching scanner source from that source package; only its trusted Apps Script origin is a TEST placeholder.

IMPORTANT ISOLATION RULES
1. Create a NEW Apps Script project for TEST. Do not paste these files into LIVE.
2. Create a NEW, EMPTY TEST Google Sheet. Never use the LIVE registrations spreadsheet ID.
3. In TEST Apps Script > Project Settings > Script Properties, set CHRISTMAS_EVE_SPREADSHEET_ID to the NEW TEST spreadsheet ID. Set RECAPTCHA_SECRET_KEY to the secret paired with the TEST page's reCAPTCHA site key. Keep all secrets out of GitHub and out of chat.
4. Do not copy LIVE admin credentials, tokens, signing secrets, deployment IDs, or trigger state. Create TEST admin users separately using the backend's owner-initialisation flow. A fresh Apps Script project has its own Script Properties.
5. The backend's EVENT_UPI_ID constant is preserved from the source. For safe testing, replace it with a TEST UPI ID before sending any payment QR; do not transfer money to a live UPI ID during tests.
6. The reCAPTCHA site key embedded in Index.html is preserved. It must be a valid v2 checkbox key authorised for the actual TEST page hostname/origin. If it shows an invalid-domain error, configure the matching key/domain; changing scanner URLs will not fix CAPTCHA.

APPS SCRIPT FILES
1. In the NEW TEST Apps Script project, create/replace the script file Code.gs with this Code.gs.
2. Create an HTML file named exactly Index and paste Index.html.
3. Create an HTML file named exactly TicketDownload and paste TicketDownload.html.
4. Save all files. Set the TEST Script Properties described above. Create a NEW TEST deployment. Do not reuse the old invalid deployment URL and do not edit LIVE deployments.
5. Run setupSpreadsheet() only after CHRISTMAS_EVE_SPREADSHEET_ID points to the NEW TEST spreadsheet. It reuses the configured sheet; it does not create a new spreadsheet.

GITHUB SCANNER
1. Upload scanner-test.html to the NEW TEST GitHub Pages repository. Keep it separate from LIVE scanner.html.
2. In Index.html, replace the BD_SCANNER_URL placeholder with the final HTTPS URL of scanner-test.html.
3. In scanner-test.html, replace ALLOWED_DASHBOARD_ORIGIN's placeholder with the exact origin used by the deployed TEST Apps Script page (origin only: scheme + host, no path or trailing slash). The Apps Script-hosted page can use a script.googleusercontent.com origin; use the actual origin observed for the TEST deployment.
4. Update Index.html in the TEST Apps Script project after changing BD_SCANNER_URL. Update scanner-test.html in TEST GitHub Pages after changing ALLOWED_DASHBOARD_ORIGIN.

TESTING CHECKLIST
- Verify the TEST page loads and reCAPTCHA succeeds.
- Submit one clearly labelled TEST registration and confirm it appears only in the NEW TEST sheet.
- Verify admin owner setup/login, registration review and roles.
- Confirm approval does NOT automatically send a payment QR.
- Use a TEST UPI ID and test inboxes/addresses before manually sending payment QR.
- Manually verify payment; confirm ticket generation, individual QR tickets, PDF download and email content.
- Test scanner camera, manual ticket ID, individual member confirmation, group confirmation and duplicate-scan rejection.
- Verify TEST scanner never targets the LIVE dashboard and TEST dashboard never opens scanner.html.

SOURCE/VALIDATION NOTES
- Index.html is taken from the 26 November original page supplied in the project files. Its visual/layout and registration code are not redesigned.
- Code.gs, TicketDownload.html and scanner source are taken from the user-confirmed Badtameez_Dil_Final_v2.zip.
- Only two connection values are deliberately placeholders: BD_SCANNER_URL and ALLOWED_DASHBOARD_ORIGIN.
- This package has not been deployed or end-to-end tested in a newly created Apps Script/GitHub environment. Do not treat it as production-ready until the checklist passes.
