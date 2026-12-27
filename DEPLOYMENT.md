# Deploying HAMZA’S COLLECTION

This is a static React + Vite storefront. It needs no environment variables to build. Product, cart, wishlist, and recent-view data are currently local/sample data; the site does not take payments or submit orders.

## 1. Check the production build

From the project folder:

```powershell
npm.cmd ci
npm.cmd run build
```

The built site is written to `dist/`.

## 2. Put the project on GitHub

Create an empty GitHub repository, then run these commands in the project folder. Replace the remote URL with your repository URL:

```powershell
git init
git add .
git commit -m "Build HAMZA'S COLLECTION storefront"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hamzas-collection.git
git push -u origin main
```

Do not commit `node_modules/`, `dist/`, or private credentials. They are excluded in `.gitignore`.

## 3. Deploy with Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import the GitHub repository you just created.
3. Keep the project root at the repository root. Vercel should detect Vite automatically.
4. Confirm **Build Command** is `npm run build` and **Output Directory** is `dist`.
5. Choose **Deploy**. Open the generated preview URL and check desktop/mobile, filters, details, cart, and comparison before sharing it.
6. Add a custom domain from the Vercel project’s **Settings → Domains** when ready.

## Netlify alternative

Import the same Git repository in Netlify and use build command `npm run build` with publish directory `dist`. Product-detail links use URL hashes, so they do not need a server-side history rewrite.

## Before using it as a live shop

- Replace illustrative prices and sample configurations with verified seller/SKU data and availability.
- Add the real support email, social profile URLs, and final shipping, warranty, return, privacy, and terms information.
- Replace clearly marked sample reviews with verified customer feedback.
- If you later want online orders, connect a real inventory/order service and a payment provider; this site intentionally has no checkout or payment confirmation.
