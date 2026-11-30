# PNW Garden & Orchard Checklist (GitHub Pages Ready)

Static single-file web app built for GitHub Pages with browser `localStorage` persistence, manual JSON export/import, and optional automatic cross-device sync via a secret GitHub Gist.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `garden-checklist`).
2. Push `index.html` and `README.md` to the `main` branch.
3. In your repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
5. Open your published URL (`https://<your-username>.github.io/garden-checklist/`) on your laptop and Galaxy S23.

## Optional: Auto-Sync Checkmarks Across Phone & Laptop

Because GitHub Pages is static hosting, checkmarks normally save per device in `localStorage`. To sync automatically across devices without running a backend server:

1. Create a GitHub Personal Access Token (classic) with only the **`gist`** scope (or a fine-grained token with **Gists: Read and write**).
2. Open your hosted checklist, click **Sync / Backup**, paste your token, and click **Save & Sync Now** (leave Gist ID blank on the first device—it creates a secret Gist automatically and fills in the Gist ID).
3. On your second device, open **Sync / Backup**, paste the same token and Gist ID, and click **Save & Sync Now**.
