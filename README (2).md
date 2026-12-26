# MK Pdf

PDF tools that run in the browser. Files are processed on the user's device.

## Files

| File | Purpose |
|---|---|
| `index.html` | The website |
| `admin.html` | Page for managing ads |
| `ads.json` | Ad list, downloaded from `admin.html` (not included until you create it) |

## Put it online

1. Upload `index.html` and `admin.html` to the same folder on an HTTPS host.
2. Open your site and test the tools, login and Assistant.

An internet connection is needed because the PDF libraries load from public CDNs.

## Features

- **PDF tools:** merge, split, compress, convert, rotate, watermark and more.
- **Login:** the **Log in** button, with sign up and log out.
- **Premium:** the **★ Premium** button. It is a demo switch and takes no payment. ₹99 a month and ₹799 a year are sample prices.
- **Assistant:** the **✦ Assistant** button suggests tools. With Premium, it also summarizes and searches PDF text.

## Ads

1. Open `admin.html`.
2. Enter the ad text, an `https://` link and an optional image link, then click **Add ad**.
3. Click **Download ads.json**.
4. Upload `ads.json` next to `index.html`.

To pause or delete an ad, change it in `admin.html`, then download and upload `ads.json` again. One active ad is picked at random on each visit.

## Limitations

- Accounts are stored in each visitor's browser. They do not sync between devices, and there is no password reset.
- Premium can be unlocked by anyone with technical knowledge.
- The Assistant matches words. It is not an AI model, and it cannot read scanned pages.
- Ads have no view or click counting.

## Before charging money

Add server-based login (for example Firebase or Supabase), a payment gateway (for example Razorpay), and a privacy policy and terms page.
