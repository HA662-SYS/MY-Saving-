# MyMoney Split — GitHub upload package

Responsive, installable, offline-first PWA for LKR personal budgeting.

## Features
- Dashboard with total income, expenses, available balance and savings.
- Multiple income records (salary, overtime, bonus, other).
- Custom Needs / Wants / Savings ratios; percentages must total 100%.
- Automatic planned allocation based on total recorded income.
- Expense records with categories and dates.
- Separate savings deposits and withdrawals.
- Money Tree grows according to the total current savings balance.
- Monthly and yearly financial reports.
- JSON backup export and restore.
- Browser local storage and service-worker offline caching.

## Publish using GitHub on your phone
1. Download and extract this ZIP on your phone.
2. Open your GitHub repository.
3. Tap **Add file → Upload files**.
4. Upload all files and the `icons` folder from the extracted folder. Do not upload only the ZIP.
5. Tap **Commit changes**.
6. Open **Settings → Pages**.
7. Select **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
8. Wait for the published URL, then open it in Chrome.
9. Use Chrome menu → **Install app** or **Add to Home screen**.

## Data notes
- Data is stored in this browser on this device, not in a cloud account.
- Export a JSON backup regularly. Clearing browser data can erase your records.
- Cloud sync is not included in this version.
- First visit needs internet to load and cache the app. After that the app shell works offline.
- Savings balance = deposits minus withdrawals. Budget's Savings allocation is a suggested target; it does not automatically move money. Record actual savings in the Savings page.
- Available balance = income minus expenses minus savings deposits plus withdrawals.
