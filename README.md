# SpideXPlayZ website

Files:
- index.html  the whole site (one file, no build step)
- _headers    security headers (Netlify and Cloudflare Pages read this file automatically)
- robots.txt

## Run it on your computer
1. Open a terminal in this folder.
2. Run:  python3 -m http.server 8000
3. Open http://localhost:8000
(You can also just double-click index.html.)

## Put it online (free, easiest first)
Netlify Drop
1. Go to app.netlify.com/drop and sign in.
2. Drag this whole folder onto the page. You get a live https link in under a minute.
3. Site settings > Domain management to add your own domain.

Cloudflare Pages
1. Cloudflare dashboard > Workers & Pages > Create > Pages > Upload assets.
2. Upload this folder. Add your domain under Custom domains.

GitHub Pages (does NOT read _headers)
1. Create a repo, upload index.html, then Settings > Pages > deploy from the main branch.

## Fill in before you share it
Open index.html in any text editor and search for these:
- DISCORD_CLIENT_ID   paste your Discord application Client ID to turn on Discord sign-up. In the Discord Developer Portal, add your live site address as a Redirect URL.
- The support links, schedule, giveaway and downloads forms are saved in each visitor's own browser. Ask Claude to write your real PayPal, Cash App, Binance, schedule and files into index.html so every visitor sees them, and to hide the owner forms.

## Before you turn on ads or downloads
- Add real Privacy Policy, Terms and DMCA pages (the footer has placeholders). Ad networks require them.
- Ads: when you get an ad account (for example Google AdSense), the _headers Content-Security-Policy must be widened to allow its scripts, or the ads will be blocked.
- Only offer files you made or have the right to share.
