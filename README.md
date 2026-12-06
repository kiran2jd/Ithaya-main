# ITHAYA Global Ecosystem

Official static website for **ITHAYA Global Ecosystem** (`https://ithaya.in`).

## Overview

- **File**: `index.html` (self-contained single-page website)
- **Domain**: `https://ithaya.in`
- **Repository**: `https://github.com/kiran2jd/Ithaya-main.git`
- **Organizations**:
  - **ITHAYA International Private Limited** (India) — `CIN: U46900TS2024PTC188088`
  - **ITHAYA Fintech LLC** (Wyoming, USA)

## Local Preview

Run a local HTTP server from the project folder:

```powershell
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Updating & Pushing Changes

```powershell
git add index.html
git commit -m "Describe your update"
git push origin main
```

## Hosting on GoDaddy (`https://ithaya.in`)

### Option 1: GoDaddy cPanel + Git Version Control
1. Log in to **GoDaddy** → **My Products** → **Web Hosting** → **Manage** → **cPanel Admin**.
2. Open **Git™ Version Control** (under *Files*) → click **Create**.
3. Set **Clone URL** to `https://github.com/kiran2jd/Ithaya-main.git` and **Repository Path** to `/home/<cpanel-user>/public_html`.
4. For future updates, go to **Git™ Version Control** → **Manage** → **Pull or Deploy** → **Update from Remote**.

### Option 2: GitHub Pages + GoDaddy DNS (Auto-deploys on `git push`)
1. In GitHub (`kiran2jd/Ithaya-main`), go to **Settings** → **Pages** → **Source: Deploy from a branch** → `main` / `/ (root)` → **Save**.
2. Set **Custom domain** to `ithaya.in` and enable **Enforce HTTPS**.
3. In **GoDaddy DNS Management** for `ithaya.in`:
   - `A` records (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record (`www`): `kiran2jd.github.io`
