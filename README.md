# Balance Sort — Official Website & Google Play Legal Pages

Static companion website for **Balance Sort** (Android puzzle game), ready to upload directly to **GitHub Pages** and link from **Google Play Console** and **Google AdMob**.

## Files Included

- `index.html` — Official game landing page (overview, 5,000+ levels, 5 worlds, 10 skins, links to legal pages)
- `privacy.html` — Google Play Console & Google AdMob compliant Privacy Policy, Data Safety summary, GDPR/CCPA, Children's Privacy, Permissions, and Data Deletion instructions
- `terms.html` — Terms of Service covering offline local saves (`bsort_save_v1`), virtual items (no real-money IAP), and AdMob ads
- `support.html` — Player FAQ and working support contact form (`mailto:` + copy-to-clipboard fallback)
- `style.css` — Shared responsive stylesheet (light & dark mode, zero external font/CDN dependencies)
- `site.json` — Central metadata file (app name, version, developer email, URLs, Play Store link)
- `config.json` — App & AdMob configuration reference (`DEFAULT_AD_CONFIG`, ad units, permissions, `GameBridge` contract, 10 skins)
- `app-ads.txt` — IAB Tech Lab `app-ads.txt` file for Google AdMob seller verification
- `robots.txt` & `sitemap.xml` — Crawler rules allowing Google Play & AdMob bots to verify all pages
- `assets/icon.png` & `assets/logo_title.png` — Official Balance Sort app icon and title logo
- `PLAY_CONSOLE_CHECKLIST.md` — Complete copy-paste answers for Google Play Console Store Listing, Data Safety, Content Rating, and AdMob setup

## Quick Setup for GitHub Pages (3 Steps)

### 1. Edit Your Real IDs
Before publishing, update these 3 placeholder values:
1. **`app-ads.txt`**: Replace `pub-0000000000000000` with your real Google AdMob Publisher ID (found in AdMob > Settings > Account Information).
2. **`site.json`** & **`config.json`**: Confirm your Android `packageName` (e.g., `com.shooaibhaidari.balancesort`), `googlePlay` URL, and AdMob `adUnits`.
3. **In-game Privacy Link**: In the game project's `src/config.ts`, confirm `PRIVACY_URL` matches your live `privacy.html` URL.

### 2. Upload to GitHub Pages
Upload everything inside this folder to your GitHub repository (for example, `shooaibhaidari1406.github.io` or `balance-sort`), then enable **Settings > Pages > Deploy from branch (`main` / root)**.

### 3. Critical Rule for `app-ads.txt`
Google AdMob **only checks `app-ads.txt` at the root of your domain**:
- Put `app-ads.txt` in your root user repo (`https://shooaibhaidari1406.github.io/app-ads.txt`).
- In **Google Play Console > Grow > Store presence > Store settings > Developer website**, enter `https://shooaibhaidari1406.github.io` (or `https://shooaibhaidari1406.github.io/balance-sort/` — AdMob automatically crawls the root domain `shooaibhaidari1406.github.io/app-ads.txt`).
- Never block `app-ads.txt` in `robots.txt`.

## Live URLs to Paste into Google Play Console

Assuming repo `https://shooaibhaidari1406.github.io/balance-sort/`:

| Play Console Field | URL |
| --- | --- |
| Developer Website | `https://shooaibhaidari1406.github.io/balance-sort/` |
| Privacy Policy URL | `https://shooaibhaidari1406.github.io/balance-sort/privacy.html` |
| Terms of Service URL | `https://shooaibhaidari1406.github.io/balance-sort/terms.html` |
| Support / Help URL | `https://shooaibhaidari1406.github.io/balance-sort/support.html` |
| Support Email | `shooaibhaidari1406@gmail.com` |
| AdMob `app-ads.txt` | `https://shooaibhaidari1406.github.io/app-ads.txt` |
