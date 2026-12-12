# Jadhav Merchant Billing – setup

This is a mobile-friendly PWA starter. It uses Firebase Authentication + Cloud Firestore, with Firestore's IndexedDB offline persistence. All three phones must sign in with the same shop account to see the same shop data.

## 1) Create Firebase project (free tier)
1. Open https://console.firebase.google.com/ and create a project named `jadhav-merchant`.
2. In Project settings > General > Your apps, add a Web app and copy its Firebase config.
3. Authentication > Sign-in method > enable **Email/Password**.
4. Authentication > Users > Add user. Create one shop email/password and use it on all 3 phones.
5. Firestore Database > Create database. Start in production mode.

## 2) Add Firebase config
Open `index.html`. Find `const firebaseConfig = { ... }` and replace each `PASTE_...` value with the values from your Firebase Web App config. Do not share your config screenshot or shop password publicly.

## 3) Firestore rules
In Firestore > Rules, publish the contents of `firestore.rules`.
These rules allow only signed-in users to read/write this shop's items and bills. For a private shop app, do not publish these rules with public read/write access.

## 4) Publish free
Use Firebase Hosting (Spark/free plan):
- Install Firebase CLI on a computer, run `firebase login`
- In this folder run `firebase init hosting` (public directory `.`; configure as single-page app: No)
- `firebase deploy`
You can also use another static HTTPS host. PWA install and service worker require HTTPS (localhost is the exception).

## 5) Install on Android
Open the published HTTPS address in Chrome on each phone > menu ⋮ > Add to Home screen / Install app. Sign in with the same shop account.

## Offline and sync notes
- Firestore caches data locally and queues supported writes while offline; changes sync when connection returns.
- First sign-in and first load need internet. Open the app online once on each phone.
- A bill created offline is queued for sync if Firestore has initialized and the user has signed in before. Avoid editing the same item simultaneously on multiple phones.
- This starter keeps all three users under one shared shop login. It does not yet record which staff member created a bill.
- Keep your Firebase project credentials and login password private. Add budget alerts in Google Cloud/Firebase billing settings; this app is designed for Spark/free usage, but quotas and provider policies can change.

## Current starter features
- Add/edit/delete items and rates
- Create bill with multiple lines, quantity × rate auto calculation
- Override rate for an individual bill line
- Save bills to shared Firestore history
- Export invoice preview to PNG and PDF
- Navy/white recreated invoice layout with Jadhav Merchant details

## Next improvements
Staff-wise names, customer ledger, payment status, search/filter history, backup/export, and optional owner-only rate editing can be added after the first version is tested.


## Added modules
- Separate Dashboard, Login, Items, Create Bill, Invoice Preview, Bills, Customers, Udhar Khata, Payments, Reminders, About Us and Settings tabs.
- Customer phone book and customer-wise outstanding balances.
- Unpaid invoices create Udhar Khata entries; manual udhar can be added without a bill.
- Payments are allocated against oldest outstanding ledger entries first, including partial payments.
- Call, SMS and WhatsApp reminder links open the device's calling/messaging apps; the user confirms/sends the message.
- Original Jadhav Merchant logo and supplied invoice template reference are included in the project.

## Important deployment note
The new collections (`customers`, `ledger`, `payments`) live under `shops/jadhav-merchant`, which is already covered by the supplied authenticated Firestore rules. Deploy the updated folder to your hosting provider. Test with a small sample bill before using for actual accounts.
