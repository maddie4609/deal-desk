DEAL DESK — IPHONE INSTALLABLE WEB APP

WHAT'S INCLUDED
- Profit, Rental, Rehab, and Wholetail calculators
- Formula logic recreated from Wholetail Calculator.xlsx
- Local saved deals (stored in the browser on the device)
- JSON backup export/import
- Offline cache after the first successful visit
- iPhone Home Screen app manifest and icons

IMPORTANT FORMULA NOTES
- Profit: closing costs and holding costs are percentages of ARV/CMV. Potential profit = ARV - closing - repairs - holding - (seller contract + wholesale fee).
- Rental: equity = ARV - closing - repairs - holding - (seller contract + wholesale fee). Workbook rent percentage = monthly rent / all-in number. Annual gross rent percentage is additionally displayed.
- Rehab: original per-square-foot assumptions are retained: Mid-range 17, 28, 39, 45, 50, 68; Higher-end 30, 40, 50, 55, 60, 73.
- Wholetail: MAO = CMV - closing costs - repairs - buyer profit - wholesale fee. Closing cost defaults to 10%, matching workbook.
- Workbook's “all-in” calculation is retained as buyer contract price + closing costs + repairs + holding costs.
- Reference cost ranges are copied as reference notes, not represented as current quotes.

DEPLOYMENT
This is a static PWA. It needs to be hosted at an HTTPS URL for iPhone Home Screen installation and service-worker offline caching.
Recommended simple route: GitHub Pages.
1. On a computer, sign in to GitHub and create a new public repository named deal-desk.
2. Upload ALL files from this folder (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, README.txt) to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch; select main and /(root), then Save.
4. Wait for GitHub Pages to publish. The URL will look like https://YOUR-GITHUB-USERNAME.github.io/deal-desk/
5. On the iPhone, open that URL in Safari (not an in-app browser), tap Share, scroll and choose Add to Home Screen, ensure Open as Web App is enabled if shown, then tap Add.
6. Launch Deal Desk from the new Home Screen icon. Open it once while online; after the first load it should cache for offline use.

DATA
Saved deals live only in that Safari/PWA installation's local browser storage. Export a JSON backup regularly. Import the backup on a replacement phone/browser if needed. No cloud sync is included in this first version.
