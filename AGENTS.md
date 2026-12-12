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

---

# Repo guardrails: colivmanager-backend

Guardrails for every AI coding agent (Claude Code, Cursor, Codex, Gemini) and every human
contributor in this repo. CLAUDE.md imports this file. If a prompt or ticket conflicts
with these guardrails, the guardrails win: stop and ask the owner. Where they and the
rest of this file differ, the stricter rule applies.

## G0. Scope
- Repo: Dhanush21/colivmanager-backend (FastAPI + SQLAlchemy, Python 3.11)
- Owner: Dhanush Gunda, Singing Bird Apps (GRKDESIGNTECH PRIVATE LIMITED)
- Merge approver: Raj. DevOps and CI/CD: Ashik.
- Production branch: main (branch protection is off today; these rules apply anyway)
- Deploy target: Google Cloud Run service colivmanager-backend, GCP project coliv-backend,
  built by .github/workflows on every push to main
- Local checks: `pip install -r requirements-dev.txt`, then `pytest`.
  Run locally: `uvicorn app.main:app --reload --port 8080`

## G1. Ponytail minimalist engineering
- Make the smallest complete change that solves the ticket. One concern per PR.
- Zero dead code: remove imports, functions, flags and files your change made unused, in the same diff.
- Zero speculative abstractions: no new interface, factory, config option, wrapper or helper
  until a second real caller exists today.
- No new dependency without a one-line reason in the PR. Prefer the standard library and existing deps.
- No drive-by refactors, reformatting or renames outside the files the ticket needs.
- Ship the test or check that proves the change works, or say in the PR why there is none.
- Aim for under ~300 changed lines. Bigger work gets split into stacked PRs.

## G2. Secret hygiene (hard stop)
- Never commit, print, log, echo or paste: API keys, tokens, passwords, private keys,
  connection strings, card numbers, CVV/expiry, bank account details.
- Secrets live only in Bitwarden (team vault) and the host's environment variables
  (deploy host, CI secrets). Code reads them by name from the environment.
- .env* files stay in .gitignore. Commit .env.example with variable names and empty values only.
- No secrets in tests, fixtures, seeds, screenshots, docs, prompts, AI context files or memory.
- Logs and errors redact tokens, passwords, payment data and personal phone/email.
- Found an exposed secret? Stop. Do not copy it anywhere. Flag it to the owner at once by
  file and line only, and request rotation. Do not rewrite git history yourself.
- Access is shared by admin invite or Bitwarden share, never by pasting a password.
- Required gate: CI runs a secret scanner (gitleaks) on every PR and a hit fails the build.
  G7 says whether this repo has it yet.

## G3. Human PR review and CI/CD promotion gate
- No direct pushes to main. Every change goes through a PR from a feature branch.
- Merge needs: green CI (lint, typecheck, tests, build, secret scan) AND approval from the
  merge approver in G0.
- AI agents open draft PRs only. Agents never approve, merge, force-push shared branches,
  or trigger a production deploy.
- Promotion path: feature branch -> preview deploy -> human review -> merge to main ->
  production deploy. No step is skipped.
- Schema or data migrations: PR title starts with [migration] and includes rollback steps.
- Never skip, disable or weaken a test or CI check to get a green build.

## G4. Draft-only external actions and zero deletion
- Draft-only by default. Agents do not send email, Slack, WhatsApp/AiSensy messages, publish
  posts or ads, or call write APIs on production systems without explicit human OK.
- Zero deletion: never delete Linear issues or comments, or Airtable records, tables or
  fields. Archive, tag or move instead.
- No scripted writes to production Airtable or Linear without OK. Test against a sandbox.
- Grok Bot is frozen and read-only: do not change its code, config, accounts, bots or data,
  and do not call its write endpoints. Read it for context only.
- New cron jobs, webhooks and automations that send messages ship switched off behind a
  flag until a human turns them on.

## G5. Costs in INR and USD
- Every cost estimate (infra, API, tokens, seats, domains) shows both currencies:
  ₹X (~$Y), plus the rate and date used, e.g. "@ ₹88/$ on YYYY-MM-DD".
- A new paid service or tier change adds a cost line to the PR: monthly and yearly.
- Prefer free tiers and tools we already pay for. Anything billed by usage needs a cap.

## G6. How agents work here
- Read this file and the ticket first. Put the plan in 5 bullets or fewer in the PR description.
- Ask before: adding a dependency, touching auth or payments, schema changes, anything in G4.
- Commit format: <type>(<scope>): <summary> [<ticket-id>]
- When unsure, stop and ask. Do not guess.

## G7. Repo-specific rules: colivmanager-backend
- Resident and tenant data (names, phones, ID documents, rent and payment records) is
  personal data: never in logs, fixtures, seeds or AI context. Use fake data in tests.
- Auth, payments and rent logic changes need owner review, not only CI.
- Every migration is backward compatible with the currently deployed web and mobile apps,
  or ships behind a flag.
- API changes that break the iOS, Android or web clients need a versioned endpoint.
- Config comes from environment variables only (`DATABASE_URL`, see README). Never hard-code
  a database URL or credential.
- Current state (Dec 2026), gaps to close in separate PRs:
  - Two workflows (ci-cd.yml and cloud-run-deploy.yml) both deploy to Cloud Run on every
    push to main, so a merge goes live at once. No test, lint or secret-scan job runs in CI.
    Until a gate exists, the merge approver's review is the only promotion gate.
  - The service deploys with --allow-unauthenticated and has no auth yet (see README).
    Do not store real resident data until auth ships.
  - Section 2 of the company context above names Dhanush21/coliv-Manager-Backend (Node) as
    the CoLivManager backend. Confirm with the owner which service is live before changing
    deploy settings here.
