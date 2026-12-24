# Household Recipe Planner

A static recipe and meal planning app that can run from GitHub Pages.

## Local use

Run `npm start`, then open `http://127.0.0.1:8000`. Pages have their own addresses (`/recipes`, `/ingredients`, …); the dev server, `404.html` (GitHub Pages) and the `firebase.json` rewrite all serve `index.html` for them. Firebase authentication redirects do not work when `index.html` is opened as a `file://` URL.

## GitHub Pages

1. Create a GitHub repository and push these files.
2. In the repository, go to **Settings > Pages**.
3. Set the source to the `main` branch and root folder.
4. Open the GitHub Pages URL after it finishes deploying.

## Login and sync

The app uses Firebase Authentication and Cloud Firestore as its only data store. Users must sign in with GitHub and create or join a household before recipes, plans, or the ingredient index load.

1. Create a Firebase project.
2. Enable **Authentication > GitHub**.
3. Create a **Cloud Firestore** database.
4. Add your GitHub Pages domain to **Authentication > Settings > Authorized domains**.
5. In `firebase-config.js`, replace `null` with the config from **Project settings > Your apps > Web app**.
6. For GitHub sign-in, paste Firebase's callback URL into GitHub's OAuth app **Redirect URI** field, then paste the GitHub client ID and client secret back into Firebase.
7. Publish the membership rules with `firebase deploy --only firestore:rules`, or paste `firestore.rules` into **Firestore Database > Rules** in the Firebase console and click **Publish**.

Example:

```js
window.firebaseConfig = {
  apiKey: "your-api-key",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "your-app-id"
};
```

The membership rules in `firestore.rules` allow users to access only a household they created or joined with its private invite code. The one exception is `sharedRecipes/{householdId}`: a copy of each household's recipes that every approved user can read, so households can add each other's recipes. A household can turn this off in **Settings > Household**. Publish the rules again after changing them.

## Ingredient index

The Ingredients tab stores each ingredient's serving size, macros, and preferred Walmart product URL. Recipe ingredient rows search this index and calculate recipe and weekly macros automatically. The grocery list uses saved Walmart links and falls back to Walmart search for ingredients from older recipes.

Walmart does not currently provide a simple public consumer API for writing directly to a shopper's native Walmart List from a static GitHub Pages app.

## Walmart receipt import

In **Kitchen stock**, open **Import a Walmart email receipt**. Paste the final
receipt's item list or choose a saved `.eml`, `.html`, or `.txt` file, then choose
**Find items**. Review the detected items, uncheck anything not received, and
choose **Add selected items to stock**. Parsing happens in your browser; the
receipt body and email headers are not saved to Firebase.

Amounts start as purchased packages, not servings or ounces. To link a purchase
to an existing ingredient, choose its name from the suggestions and adjust the
amount and unit. Compatible amounts are added to existing stock. Incompatible
units must be corrected before the import can be saved. Unrecognized receipt
layouts can be pasted as product name, `Qty 2`, and price on separate lines.

Imports are saved atomically and checked against the household's last 200
receipt imports. Receipts with an order number are recognized across formatting
changes; otherwise the normalized receipt text identifies a repeat. Use the final
received-item receipt, since order confirmations may include unavailable items.

Run the receipt parser and stock merge checks with `npm test`.

## Recipe photos

The 11 dinner recipes identified in the catalogue use local fallback photos in
`assets/recipe-photos/` when no uploaded photo is present. Matching ignores case,
extra spaces, and `&` versus `and`. Uploaded photos take priority, and editing a
recipe does not copy its fallback photo into Firebase. Photos illustrate similar
dishes and may differ from the saved recipe's ingredients.

`assets/recipe-photos/sources.json` records the original recipe pages and image
URLs from Spend With Pennies, HelloFresh, Eating on a Dime, and RecipeTin Eats.
