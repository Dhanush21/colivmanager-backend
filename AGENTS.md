# AGENTS.md — Company Context (read first, every session)

Owner: Dhanush Gunda. Merge approver: Raj.

## 1. GitHub accounts

- Dhanush21 (primary, 41 repos) + contactsingingbirdapps-del (2 repos). No orgs. Active repos default to main.
- IGNORE (archives/backups, never edit): singingbirdapp, deployorg, deployrepo, productionsingingbird-*, PROD-ORG-SBAPROD, DEV-ORG-SFDCSBA, CODE_BACKUP-SBAREPO, MVP-Backup, SFAiUseCases, DGPersonal, Youtube-*, Dhanushgundawebsitecode, Dhanush123, prx, vision-rest-api-integration-docs, Dha-apex-code-, best-repo-ever, Surveytemp, All-files-related-to-apps.
- Old/unused CoLivManager copies (don't edit): Coliving-Manager, colivmanager, coliv-website, owners-hub, ownershub-dev, control-center, duplicating-repo. Old Bhavani Palli: bhavanipalli-website (not live).

## 2. Repo map

### CoLivManager

- Dhanush21/colivmanager-31fc0bd3 — marketing site SOURCE (Lovable, Vite/React/TS).
- Dhanush21/colivmanager-protfolio — deploy MIRROR, Vercel project colivmanager-protfolio → https://www.colivmanager.com (apex 308→www). After Lovable edits run workflow sync.yml ("Sync from Lovable Repo") on the mirror.
- Dhanush21/owners-hub-app — owner app, LIVE store binary (Capacitor), bundle com.coliv.manager (iOS "Coliv Rent & Tenant Manager" + Google Play). Web: https://ownerapp.singingbirdapps.com (Vercel project genesis-transfer).
- Dhanush21/owners-hub-app-2026 — Expo/React Native rebuild, NOT the store binary.
- Dhanush21/cohub-help-desk — helpdesk/resident app (Vite/React + Capacitor), bundle com.coliv.helpdesk, Vercel project cohub-help-desk-pz52, no custom domain.
- Dhanush21/coliv-Manager-Backend — Node/Express (package owners-hub-backend), Firebase Admin + Postgres/Cloud SQL + Razorpay; Cloud Run service manager-api, region asia-south2, GCP project coliv-backend; Firebase project cohub-help-desk-b2a66.
- Admin UIs (Vite, Vercel): Dhanush21/Admin-Dashboard (admin-dashboard-nine-black-70.vercel.app); Dhanush21/cohub-admin (no verified custom domain).
- Standby (NOT official): https://colivmanager.pages.dev

### Bhavani Palli

- Dhanush21/bhavanipalli (Vite/React/TS, Lovable, Sanity CMS) → Vercel project bhavanipalli → https://www.bhavanipalli.in (apex 308→www). Standby (NOT official): https://bhavanipalli.pages.dev

### Singing Bird Apps

- https://singingbirdapps.com (www→apex), WordPress + Yoast on Hostinger, DNS at GoDaddy, no repo. Salesforce/Agentforce consulting from India. Keep the Hostinger plan; never suggest cancelling or moving it to save money.

### WorkplaceOS

- https://workplaceos.framer.website (Framer, no repo). Market only as WorkplaceOS, never as CoLivManager.

### Marginalia Bookstore

- contactsingingbirdapps-del/marginalia-bookstore (Capacitor, iOS bundle com.singingbirdapps.marginalia). Scaffolds: Dhanush21/BookstoreBackend, Dhanush21/BookstoreApp. Keep this business and its bot fully separate.

### Support repos

- contactsingingbirdapps-del/internal-ops-bots (Python; Slack/Linear overdue-$ digest); Dhanush21/TestingWorkspace (Appium/mobile QA); Dhanush21/ai-shared-brain-backup (notes).

## 3. Brand isolation

- Five separate brands: CoLivManager, Bhavani Palli, Singing Bird Apps, WorkplaceOS, Marginalia Bookstore. Never mix names, creatives, ads, GA4, Search Console or metrics.
- GA4: CoLivManager = "ColiV Manager" (517357516). Bhavani Palli = 516873621, never use it for CoLivManager.
- Helpdesk app and owner app are different products.

## 4. Official URLs & contact

- Official only: https://www.colivmanager.com, https://www.bhavanipalli.in, https://singingbirdapps.com (apex), https://workplaceos.framer.website, https://ownerapp.singingbirdapps.com.
- Public email: contact@singingbirdapps.com. Never use raj@ on public pages or schema.

## 5. Git rules

- Always open a PR; never push directly to main/master (branch protection is off, the rule still applies).
- Do not merge unless Raj approved.
- Never commit secrets, tokens or keystores; never paste them into chat.
- Never delete files/content; move or archive instead.

## 6. Deploy rules

- Vercel production and store "DeployApps" workflows track main, so a merge to main goes LIVE.
- Lovable may commit straight to its source repo main; www.colivmanager.com only updates after the sync.yml workflow runs on colivmanager-protfolio. Land site fixes in the Lovable source (colivmanager-31fc0bd3) or the next sync overwrites them.
- Vercel can BLOCK production deploys if the commit author is not the GitHub account linked to the Vercel team (contactsingingbirdapps-del merges were blocked). Prefer PRs merged as Dhanush21, or a manual Vercel redeploy.

## 7. SEO canonicals

- Official: www.colivmanager.com, www.bhavanipalli.in, singingbirdapps.com (apex). \*.vercel.app, \*.lovable.app, \*.pages.dev are NEVER official.
- canonical, og:url, robots Sitemap line and sitemap.xml loc must use the official domain. Redirect preview/Lovable hosts; never leave a second indexable copy.
- Sitemaps: https://www.colivmanager.com/sitemap.xml, https://www.bhavanipalli.in/sitemap.xml, https://singingbirdapps.com/sitemap_index.xml

## 8. robots.txt (two Vite sites)

- Explicitly Allow: OAI-SearchBot, ChatGPT-User, PerplexityBot, Perplexity-User, Claude-SearchBot, Claude-User, Googlebot, Bingbot, Applebot, GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Twitterbot, facebookexternalhit, plus "User-agent: \*" "Allow: /". Sitemap line = www URL.
- No WordPress Disallow rules on the Vite sites. singingbirdapps.com uses Yoast (allow all) + sitemap_index.xml.

## 9. llms.txt + JSON-LD

- Keep www.colivmanager.com/llms.txt and www.bhavanipalli.in/llms.txt accurate and in sync with on-page facts.
- CoLivManager: Organization + SoftwareApplication + WebSite + BreadcrumbList; price "119" INR (₹119/month, 14-day trial); address T-Hub Phase 2, Hyderabad 500081; legal name GRKDESIGNTECH PRIVATE LIMITED. Never price "0" or mismatched emails/names.
- Bhavani Palli: WholesaleStore/LocalBusiness + BreadcrumbList ONLY. No public price, so NO Product JSON-LD (no price 0, no empty offers); Google flagged it before and it was removed.
- singingbirdapps.com has no llms.txt or JSON-LD (Yoast only); don't assume it matches the Vite sites.

## 10. GEO consistency

- Identical NAP/business facts across site, JSON-LD, llms.txt and directories. CoLivManager stays ₹119/month.
- Bhavani Palli: "Bhavani Palli Warangal Groundnut Supplier", Warangal, open 24/7, all cities, cash/bank transfer/all payment methods, Telugu భవానిపల్లి (short i).
- Never invent prices, hours, reviews, certifications or partner badges.

## 11. Past mistakes — never repeat

- Canonical/og:url/robots/sitemaps pointed at lovable.app, so Google indexed the preview. Always use the official www domains.
- AI crawlers saw near-blank SPA HTML until prerender shipped. Keep prerender working.
- Reject drafts with ₹0 pricing, raj@ as public schema email, wrong Telugu spelling, or WordPress robots paths on Vite sites.
- Don't list unpublished test blog posts (test001, test007 etc.) in llms.txt.
- Never use placeholder Android packages (e.g. com.abc_12345678910.APP). Owner app bundle is com.coliv.manager, never com.coliv.helpdesk.
- Don't count careers applications as product leads. Don't fire the Meta pixel on Lovable preview domains.
- Don't edit ownerapp/tenantapp subdomains during WordPress work on singingbirdapps.com.

## 12. Definition of done

Never just say "done". Always give:

1. PR link and whether merged/deployed,
2. what changed in plain English,
3. exact live URLs to check after merge (and whether sync.yml must run),
4. schema validation result with 0 errors.
