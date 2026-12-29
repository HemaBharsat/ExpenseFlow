# ExpenseFlow • Personal finance dashboard

[Open ExpenseFlow](https://expense-flow-ebon.vercel.app) · [Dashboard](app/page.js) · [Finance state](lib/store/finance-context.js)

Track income and spending in Indian rupees. The dashboard subtracts expense category totals from income and plots the spending breakdown with Chart.js. Google sign-in is required for the live app. Use the screenshots below to explore without signing in.

![mainpage](https://github.com/user-attachments/assets/53ec73bd-8eda-4d07-9025-b56096c3a9e9)

## Follow a transaction

1. Record ₹2,000 of income. The [income form](components/modals/AddIncomeModal.js) associates the entry with the current user.
2. Create a Travel category and add a ₹350 expense. The [expense form](components/modals/AddExpensesModal.js) appends an item and updates the category total.
3. With no other entries, the expected balance is ₹1,650. Refresh and compare the persisted amount with the dashboard.

## Account changes

A slow read for one account can finish after someone else signs in. The [finance provider](lib/store/finance-context.js) keys its state by user ID. Switching accounts mounts a fresh provider, isolating the previous account’s pending updates.

This protects the interface from stale results. Firestore rules must separately enforce ownership for reads and writes. Category totals are calculated on the client, so concurrent edits from multiple devices still need transaction handling.

## Run locally

Use Node.js 24 and your own development Firebase project. Enable Google sign-in and Firestore, configure owner-only rules on the income and expenses collections, and use your own Firebase web configuration in [the Firebase module](lib/firebase/index.js) before testing writes.

```sh
git clone https://github.com/HemaBharsat/ExpenseFlow.git
cd ExpenseFlow
npm ci
npm run dev
```

Visit [localhost:3000](http://localhost:3000). Run `npm run build` to check the production build.

## More screens

### Sign in
![loginpage](https://github.com/user-attachments/assets/6de2ec28-c5f1-4fd5-8fed-4efd6714da72)

### Statistics
![Stats](https://github.com/user-attachments/assets/20b4eed3-086a-4a57-a9c3-025327bba6ae)

### Expenses Page
![Expensespage](https://github.com/user-attachments/assets/77c35b32-d8ff-4cd7-bbb9-2968e4944b60)

### Income Page
![Incomepage](https://github.com/user-attachments/assets/9b1d0d9f-f2e7-472b-9ac0-0d966045fe70)
