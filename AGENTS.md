# AGENTS.md — Shared Context for AI Agents

This file holds the standing context and rules for any AI agent working in this repo or across the owner's GitHub accounts. Read it all before making changes.

## 1. GitHub Accounts

- **Dhanush21**: primary account, 41 repos.
- **contactsingingbirdapps-del**: 2 repos.
- No organizations.
- The default branch is usually `main`.

### Archive / backup repos (treat as read-only archives)
- Salesforce org dumps: singingbirdapp, deployorg, deployrepo, productionsingingbird-*, PROD-ORG-SBAPROD, DEV-ORG-SFDCSBA, CODE_BACKUP-SBAREPO, MVP-Backup, SFAiUseCases, DGPersonal.
- Old/personal repos: Youtube-*, Dhanushgundawebsitecode, Dhanush123, prx, vision-rest-api-integration-docs, Dha-apex-code-, best-repo-ever, Surveytemp, All-files-related-to-apps.

## 2. CoLivManager Repos and Deployments

### Marketing site
- Built with Vite/React/TS in Lovable.
- Source repo: `Dhanush21/colivmanager-31fc0bd3`.
- Vercel deploy mirror: `Dhanush21/colivmanager-protfolio` (Vercel project `colivmanager-protfolio`). It serves https://www.colivmanager.com. The apex domain returns a 308 redirect to www.
- After any Lovable edit, run the `sync.yml` workflow on the mirror.
- The Cloudflare Pages standby at https://colivmanager.pages.dev is **not** official.

### Owner app
- The live Capacitor app is `Dhanush21/owners-hub-app`, bundle **`com.coliv.manager`**: iOS "Coliv Rent & Tenant Manager" plus Google Play.
- Web build: https://ownerapp.singingbirdapps.com (Vercel project `genesis-transfer`).
- `Dhanush21/owners-hub-app-2026` is the Expo/React Native rebuild. It is **not** the current store binary.

### Helpdesk / resident app
- `Dhanush21/cohub-help-desk` (Vite/React + Capacitor), bundle **`com.coliv.helpdesk`**.
- Vercel project `cohub-help-desk-pz52`. No custom domain is attached.
- **Never put this bundle ID on the owner app.**

### Backend
- `Dhanush21/coliv-Manager-Backend` (Node/Express, package `owners-hub-backend`). Uses Firebase Admin, Postgres/Cloud SQL and Razorpay.
- Runs on the Cloud Run service `manager-api`, region `asia-south2`, GCP project `coliv-backend`.
- Firebase project: `cohub-help-desk-b2a66`.

### Admin UIs (Vite, Vercel)
- `Dhanush21/Admin-Dashboard` (admin-dashboard-nine-black-70.vercel.app).
- `Dhanush21/cohub-admin` (no verified custom domain).

### Older / unused copies
Coliving-Manager, colivmanager, coliv-website, owners-hub, ownershub-dev, control-center, duplicating-repo.

## 3. Other Brands and Repos

### Bhavani Palli
- Site built with Vite/React/TS in Lovable, with Sanity CMS.
- `Dhanush21/bhavanipalli` → Vercel project `bhavanipalli` → https://www.bhavanipalli.in. The apex domain returns a 308 redirect to www.
- The standby at https://bhavanipalli.pages.dev is **not** official.
- `Dhanush21/bhavanipalli-website` is old and not live.

### Singing Bird Apps
- https://singingbirdapps.com: www redirects to the apex. Runs WordPress + Yoast on Hostinger, with DNS at GoDaddy. No GitHub repo.
- The business does Salesforce/Agentforce consulting from India.
- **Keep this Hostinger plan.** Never suggest cancelling it or moving it to save money.

### WorkplaceOS
- https://workplaceos.framer.website (Framer, no GitHub repo).
- Market it only under the WorkplaceOS brand, **never as CoLivManager**.

### Marginalia Bookstore
- `contactsingingbirdapps-del/marginalia-bookstore` (Capacitor; iOS bundle `com.singingbirdapps.marginalia`).
- Keep this business and its bot **fully separate** from the others.

### Other support repos
- `contactsingingbirdapps-del/internal-ops-bots`: Python; Slack/Linear digest of overdue $ amounts.
- `Dhanush21/TestingWorkspace`: Appium/mobile QA.
- `Dhanush21/ai-shared-brain-backup`.
- `Dhanush21/BookstoreBackend` and `Dhanush21/BookstoreApp`: bookstore scaffolds.

## 4. Brand Isolation Rules

- These brands must stay **strictly separate**: CoLivManager, Bhavani Palli, Singing Bird Apps, WorkplaceOS, Marginalia Bookstore.
- Never mix their names, creatives, ads, GA4, Search Console or metrics.
- CoLivManager GA4 property: **"ColiV Manager" (517357516)**.
- Bhavani Palli GA4 property **516873621 must never be used for CoLivManager**.

## 5. Official URLs and Contact

- Use only these official live URLs:
  - https://www.colivmanager.com
  - https://www.bhavanipalli.in
  - https://singingbirdapps.com (apex)
  - https://workplaceos.framer.website
  - https://ownerapp.singingbirdapps.com
- Public contact email: **contact@singingbirdapps.com**. Do not use raj@ on public pages or in schema.

## 6. Git Rules

- Always open a pull request. **Never push directly to main/master.**
- **Do not merge unless Raj has approved.**
- Never commit secrets, tokens or keystores.
- Active repos default to `main`. GitHub branch protection is not enabled, but the PR rule still applies.

## 7. Deploy Rules

- Vercel production and the store "DeployApps" workflows track `main`, so merging to main puts the change live.
- Lovable may commit straight to `main` in its source repo. www.colivmanager.com still needs the manual "Sync from Lovable Repo" workflow run on `colivmanager-protfolio`.
- Make site fixes in the Lovable source repo. Otherwise the next sync will overwrite them.
- **Vercel gotcha:** a production deploy can be BLOCKED when the commit author is not the GitHub account linked to the Vercel team. Merges by contactsingingbirdapps-del have been blocked this way. Prefer PRs merged as Dhanush21, or redeploy manually from the Vercel dashboard.

## 8. SEO Rules

### Canonicals
- Use the official www URLs for colivmanager.com and bhavanipalli.in, and the apex for singingbirdapps.com.
- Never treat `*.vercel.app`, `*.lovable.app` or `*.pages.dev` as official.
- The canonical, og:url, robots Sitemap line and sitemap.xml `<loc>` entries must all use the official domain.
- Redirect preview and Lovable hosts to the official domain. Do not leave a second indexable copy.

### robots.txt (live on the two Vite sites)
- Add an explicit Allow for: OAI-SearchBot, ChatGPT-User, PerplexityBot, Perplexity-User, Claude-SearchBot, Claude-User, Googlebot, Bingbot, Applebot, GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Twitterbot, facebookexternalhit.
- Also include `User-agent: *` with `Allow: /`.
- The Sitemap line must use the www URL.
- **Do not add WordPress Disallow rules to the Vite sites.**
- singingbirdapps.com uses Yoast (Allow all) with `sitemap_index.xml`.

## 9. GEO Rules: llms.txt and JSON-LD

### llms.txt
- Keep https://www.colivmanager.com/llms.txt and https://www.bhavanipalli.in/llms.txt accurate and in sync with what the pages say.

### CoLivManager JSON-LD
- Types: Organization + SoftwareApplication + WebSite + Breadcrumb.
- Price **"119"** INR (₹119/month, 14-day trial).
- Address: T-Hub Phase 2, Hyderabad 500081.
- Legal name: **GRKDESIGNTECH PRIVATE LIMITED**.
- Never ship schema with price "0" or with mismatched emails or names.

### Bhavani Palli JSON-LD
- Types: WholesaleStore/LocalBusiness + Breadcrumb only.
- There is no public price, so **do not add Product JSON-LD**, and do not add price 0 or empty offers. Google flagged Product nodes that had no offers/price, and that markup was removed.

### Keep facts consistent
- NAP and business facts must be identical across the site, JSON-LD, llms.txt and directories.
- CoLivManager pricing stays **₹119/month**.
- Bhavani Palli facts:
  - Public name: "Bhavani Palli Warangal Groundnut Supplier".
  - Location: Warangal.
  - Open 24/7.
  - Serves all cities.
  - Payment: cash, bank transfer, all methods.
  - Telugu name: **భవానిపల్లి** (short i).
- **Never invent** prices, hours, reviews, certifications or partner badges.

## 10. Past Mistakes — Do Not Repeat

- **Wrong canonicals:** sites and agents pointed the canonical, og:url, robots and sitemaps at lovable.app, so Google indexed the preview instead of the real domain. Always point them at www.colivmanager.com / www.bhavanipalli.in.
- **GEO drafts and JS shells:** AI crawlers saw near-blank SPA HTML until prerendering shipped. Keep prerendering working.
- **Rejected GEO drafts:** reject drafts that have ₹0 pricing, raj@ as the public schema email, the wrong Telugu spelling, or WordPress robots paths on the Vite sites.
- **llms.txt:** do not list unpublished test blog posts (test001, test007, etc.).
- **IDs:** never use placeholder Android packages (e.g. `com.abc_12345678910.APP`). Never set the owner app to `com.coliv.helpdesk`; it must be `com.coliv.manager`.
- **Analytics:** do not count careers applications as product leads. Do not fire the Meta pixel on Lovable preview domains, because test traffic polluted the numbers.

## 11. Also Avoid

- Editing the ownerapp/tenantapp subdomains while doing WordPress work on singingbirdapps.com.
- Pasting tokens or secrets into chat.
- Treating the helpdesk app and the owner app as the same product.
- Assuming singingbirdapps.com matches the Vite sites. It currently has no llms.txt or JSON-LD (Yoast only).
