# Setup Guide — Publishing the Biz Control Support Page

This guide walks you through publishing the support page on GitHub so you have a valid **Support URL** for the App Store submission.

You will end up with two usable URLs:

- A **GitHub README URL** (works immediately): `https://github.com/<your-username>/biz-control-support`
- A **GitHub Pages URL** (looks cleaner): `https://<your-username>.github.io/biz-control-support/`

Either URL is acceptable as the App Store Support URL. The GitHub Pages URL is recommended because it shows a styled HTML page with a working feedback form.

---

## Step 1 — Create a Public GitHub Repository

1. Open [https://github.com/new](https://github.com/new) in your browser.
2. **Repository name:** `biz-control-support` (or any name you prefer).
3. **Description:** `Support and feedback page for the Biz Control iOS app`.
4. **Visibility:** select **Public** (required so Apple's reviewers can access it).
5. Leave the "Initialize this repository" options unchecked.
6. Click **Create repository**.

---

## Step 2 — Push the Support Files to GitHub

Open Terminal and run:

```bash
cd /Users/sudhir/Desktop/JAY_iOS/crm/support-page

# Initialize the git repo
git init
git branch -M main

# Stage and commit all the files
git add .
git commit -m "Initial support page for Biz Control"

# Connect to your GitHub repo (replace <your-username>)
git remote add origin https://github.com/<your-username>/biz-control-support.git

# Push to GitHub
git push -u origin main
```

After this, refresh the GitHub page — your README will be visible at:

```
https://github.com/<your-username>/biz-control-support
```

You can already use this URL as your App Store Support URL.

---

## Step 3 — (Recommended) Enable GitHub Pages

GitHub Pages turns `index.html` into a real, styled support website.

1. On GitHub, open your new repo.
2. Click **Settings** → **Pages** (in the left sidebar).
3. Under **Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and **Folder** to `/ (root)`.
5. Click **Save**.

After 1–2 minutes, your site will be live at:

```
https://<your-username>.github.io/biz-control-support/
```

Use this URL as your App Store Support URL.

---

## Step 4 — Set Up the Feedback Form (Formspree)

The `index.html` page contains a feedback form, but it needs a free **Formspree** account to actually deliver messages to your email.

1. Go to [https://formspree.io](https://formspree.io) and sign up using `info@arramton.com`.
2. After signing in, click **+ New Form**.
3. **Form name:** `Biz Control Feedback`.
4. **Send emails to:** `info@arramton.com`.
5. Click **Create Form**.
6. Copy the form endpoint that looks like: `https://formspree.io/f/abcd1234`.
7. The part after `/f/` (e.g., `abcd1234`) is your **Form ID**.

Now open `index.html` in this folder and replace `YOUR_FORM_ID` with your actual ID:

```html
<form action="https://formspree.io/f/abcd1234" method="POST">
```

Commit and push the change:

```bash
cd /Users/sudhir/Desktop/JAY_iOS/crm/support-page
git add index.html
git commit -m "Wire up Formspree feedback form"
git push
```

Within a minute, your live page will start delivering messages to your inbox.

> **Free tier limits:** Formspree's free plan allows 50 submissions per month, which is plenty for a support form. You'll receive an email each time someone submits feedback.

---

## Step 5 — Use the URL in App Store Connect

1. Open [App Store Connect](https://appstoreconnect.apple.com/).
2. Go to **My Apps → Biz Control → App Information**.
3. In the **General Information** section, find **Support URL**.
4. Paste your GitHub Pages URL: `https://<your-username>.github.io/biz-control-support/`.
5. (Optional) Use the same URL as your **Marketing URL** for now.
6. Click **Save**.

You can also use the same repo for **Privacy Policy URL**:

```
https://<your-username>.github.io/biz-control-support/privacy-policy
```

---

## Files in This Folder

| File | Purpose |
|------|---------|
| `README.md` | Renders on GitHub repo home page. Lists contact info and FAQ. |
| `index.html` | The styled support website with the working feedback form (GitHub Pages). |
| `feedback.html` | A small redirect page so `/feedback.html` points to the form. |
| `privacy-policy.md` | Privacy Policy required by Apple for app submission. |
| `terms-of-service.md` | Terms of Service for the app. |
| `SETUP_GUIDE.md` | This file (you can keep or delete it after setup). |

---

## Quick Checklist

- [ ] Created a **public** GitHub repository
- [ ] Pushed all files in `support-page/` to the repo
- [ ] Enabled GitHub Pages from the `main` branch root
- [ ] Created a Formspree form and updated `YOUR_FORM_ID` in `index.html`
- [ ] Pasted the GitHub Pages URL into App Store Connect → Support URL
- [ ] Pasted the privacy-policy URL into App Store Connect → Privacy Policy URL

That's it — you're ready to submit your app for review.
