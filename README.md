## What this is
A single-file, client-side Pharmacy inventory + billing demo (teaching / mini project) that implements inventory as arrays, billing as a stack, and FEFO queue logic for batch consumption; it can run purely in-memory for testing or connect to Firebase Firestore for persistent inventory and transactions.

### Stack
- **Language(s):** HTML (single-file) with embedded vanilla JavaScript — UI + app logic live in pro.html  
- **Framework / runtime:** Static ES module page (native browser ES modules) + Tailwind CSS (CDN) for styling  
- **Notable libraries:** Firebase (firebase-app, firebase-auth, firebase-firestore v11 — realtime listeners & commits), Tailwind CSS CDN, browser crypto API (crypto.randomUUID)

## How it's organized
```
README.md           short project description; notes this is a DSA mini project
pro.html            single-file SPA: markup, styles, and all JavaScript logic (UI, Firebase init, inventory/billing logic)
```

How it fits together:
- pro.html is the whole application: UI (left: inventory/batches; right: billing cart), styles (Tailwind + inline CSS), and the app logic (ES module script). The script maintains in-memory structures inventoryList (array), billingStack (stack), and transactionHistory (array) and implements:
  - Add batch (array push / update)
  - Inventory rendering and FEFO batch ordering (queue-like consumption)
  - Billing (stack push / pop + edit/remove)
  - Checkout: deducts stock from earliest-expiring batches and records transactions
  - Two modes: LOCAL MODE (no Firebase config — uses sample data in memory) and DATABASE MODE (uses Firestore collections at artifacts/${appId}/public/data/inventory and .../transactions). Authentication is anonymous or via a provided custom token.
- I inspected README.md and read the full pro.html file to extract the above behavior and the exact Firestore collection structure the app uses.

## How to run it
Quick local test (no Firebase, runs in-memory):
1. Clone the repo.
2. Serve the files and open pro.html in a browser:
   - python: 
     python3 -m http.server 8000
     open http://localhost:8000/pro.html
   - or:
     npx serve . 
     open http://localhost:5000/pro.html

To enable persistent database mode (Firestore):
1. Create a Firebase project and enable Firestore and Authentication (enable anonymous sign-in or prepare a server-side custom token).
2. Copy your Firebase config (apiKey, authDomain, projectId, etc.) and provide it to the page BEFORE the module script runs. pro.html expects global variables named __firebase_config (a JSON string), __app_id, and optional __initial_auth_token. Example (insert this before the <script type="module"> in pro.html or in a small wrapper HTML):
   <script>
     __firebase_config = '{"apiKey":"YOUR_API_KEY","authDomain":"...","projectId":"...","storageBucket":"...","messagingSenderId":"...","appId":"..."}';
     __app_id = 'your-app-id';
     // Optionally: __initial_auth_token = 'CUSTOM_TOKEN';
   </script>
3. Ensure Firestore security rules allow the intended access pattern (the code listens and updates documents under artifacts/${appId}/public/data/*). If using anonymous sign-in, enable it in Firebase console.
4. Serve and open pro.html as above; when configured, the app will set up Firestore listeners and persist inventory and transactions.

Notes / gotchas:
- The repo is a single HTML file — there is no build step, package.json, or server code. pro.html loads Firebase and Tailwind from CDNs.
- If __firebase_config is missing or malformed, the app falls back to LOCAL MODE and uses sample in-memory data (non-persistent).
- The Firestore path used is artifacts/${appId}/public/data/inventory and /transactions — set __app_id to control where documents are read/written.
- For production use, move JavaScript out of the HTML, add CSP/CORS considerations, and secure Firestore rules.
