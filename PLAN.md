# MLI Digital: Plan

Website facelift, MLI Connect app, and Customer Portal (eLink) uplift for Misr Life Insurance. Prepared by Lynkrs, 3 Dec 2026.

## 1. What Changed

| | Before (Oct to Nov 2026) | Now |
|---|---|---|
| Website | Informative, intent capture, no buying | Informative, CMS-run: content, news, updates, Investor Relations. A client servicing channel |
| App | The only digital sales channel | Informative but client-targeted. A client servicing channel |
| Products | App sold five products | All products viewable on both channels. Only a few purchasable |
| Customer Portal (eLink) | Embedded for a few services | The core of all policy requests, for current policyholders only. Uplift only, no change to its logic |

How the three connect:

- Website "Customer Login" takes the customer to the Customer Portal.
- App services open the Customer Portal inside the app, in an iframe, on the exact service.
- One product catalogue and one design system feed both channels, so the same product reads the same everywhere.

## 2. Repo Structure

Repo `Bob-Elhasan/mli-digital`, four branches:

| Branch | Holds |
|---|---|
| `main` | This plan, the shared design tokens, the product and channel matrix, the compliance matrix |
| `website` | Website facelift: sitemap, templates, CMS content model, IR templates |
| `app` | MLI Connect app: journeys, screens, the iframe shell for the portal |
| `customer-portal` | eLink uplift: skin stylesheet, embed spec, DXC and MLI Tech asks |

Shared things live on `main` and are merged into each branch, so the three never drift apart.

## 3. Phases

| Phase | What happens | Deliverables |
|---|---|---|
| 0. Align | Lock the new scope with MLI before redesigning | Signed scope one-pager. Product and channel matrix (viewable, buyable, where). Named compliance owner |
| 1. Foundation | Shared ground for all three | Design tokens and components. One product catalogue with three tiers (buy digitally, advisor or branch only, closed to new business). Content model. Compliance matrix |
| 2. Website facelift | Re-skin and restructure on the approved sitemap | Templates, CMS model, News, IR templates, legal pages, login hand-off to the portal |
| 3. App | Shift from sales-first to servicing-first | Home summary, My Policies (details, instalments, pay, history, pension simulator), Manage opens eLink, Products (all viewable, few buyable), quotes |
| 4. Portal uplift | Make eLink look and feel like MLI without changing its logic | Skin, embedded mode, handshake, DXC asks D1 to D15, MLI Tech asks M1 to M5 |
| 5. QA and release | Design QA on MLI's builds, release approval, post-launch test | QA reports, release checklist, release approval |

Phases 2, 3 and 4 run in parallel once Phase 1 is approved. Target go-live in the proposals is 1 Jan 2027. The change of direction puts that date at risk; confirm it in Phase 0.

## 4. Compliance Workstream (FRA, CBE, EGX)

One matrix: requirement, source, channel, owner, status. MLI compliance signs it. Every item below is unverified until they do.

**FRA (insurance regulator)**
- Website licensing, FRA Board Decision 62 of 2025 (responsive, Arabic first, accessibility, support channels, current content).
- Information security, Decision 139 of 2023. Log retention and breach reporting.
- Promotional rules: no return, rate or profit claims, no fake urgency, no competitor comparisons. FRA licence line on every page.
- Digital policy rules (FRA, Oct 2025) for any online purchase: FRA-approved eKYC (ID match and liveness), e-signature, and the signed "not a deposit or banking product" acknowledgement.
- Complaints route open to everyone, including non-policyholders.

**CBE (payments)**
- Payments only through a CBE-licensed provider, with 3-D Secure. MLI stores no card data. No USD collection.

**EGX and Capital Market Law 95 of 1992 (listing)**
- Investor Relations on the website only: financial statements, FRA and EGX disclosures, governance, board, share information, IR officer contact.
- Disclosures published on time and in both languages. IPO quiet period rules apply to all copy on both channels.

**Also in scope**
- Personal Data Protection Law 151 of 2020: separate unticked consents, cookie consent, DPO named, hosting in Egypt preferred.
- E-signature Law 15 of 2004 (ITIDA-licensed provider). AML (EMLCU).

## 5. CMS Choice

Recommendation: a self-hosted headless CMS, **Strapi**, on MLI's own servers or an Egypt-region cloud.

- Arabic and English with RTL, roles and approvals (editor, publisher), version history.
- Self-hosted keeps data in Egypt (PDPL) and under MLI's security controls (FRA 139/2023).
- One CMS feeds both the website and the app (products, news, About), which is the consistency MLI asked for.
- The website prototype already defines the CMS contract (`/cms/content`, draft, publish, versions, media), so any headless CMS can serve it.
- Alternatives: Directus (also self-hosted), Sanity or Contentful (hosted abroad, weaker on data residency).

Final call sits with MLI Tech. Ask first whether MLI already licenses a CMS.

## 6. Customer Portal: Iframe And Login

**Website:** "Customer Login" opens the portal as a full page, not an iframe. Simplest and safest.

**App:** each service opens eLink inside the app on that service.

- eLink must allow framing by the app only (`frame-ancestors`). Production sends none today, so any site can frame it.
- Sign-in passes through a short-lived, per-customer token in the existing handshake (`OMNI_READY`, `OMNI_INIT_DATA`), not cookies. Mobile browsers block third-party cookies inside iframes, and the national ID must not travel in a URL.
- Messages checked by origin both ways. eLink reports height, success with a reference, failure and close.
- Embedded mode loads the MLI skin and hides eLink's own header, menu and footer.
- Language follows the app, including switches after the hand-over.

**One login across channels:** MLI asked for mobile, username or email plus password. The app, the website and eLink should share one account. Who issues it is open (question 5).

**Uplift, not change:** we deliver the skin, copy and layout guidance. DXC makes the code changes. Four eLink screens are still "under construction"; the app covers two with its own forms until DXC builds them.

## 7. Reuse From Earlier Work

| Repo | Reuse |
|---|---|
| `project-bulbasur` | Website source: sitemap, 173 branches, CMS contract and Content Studio, `/api/v1` contract, security headers |
| `MLI-Demo` | Live website demo |
| `mli-connect` | App: design system, i18n, adapters, policy servicing, eLink iframe and handshake, skin, eLink field map, embed spec |
| `mli-connect-demo` | Live app demo |
| `MisrLife` | Empty |

## 8. Open Questions

1. Which products are buyable, and on which channel? MLI's 1 Dec review asked for buying on both.
2. If the website sells, does the FRA's face-match rule apply there too? That adds a full eKYC flow to the website.
3. Who at MLI signs off compliance?
4. Does MLI already have a CMS or hosting constraints?
5. One account across app, website and eLink: who is the identity provider?
6. Will DXC take the skin and embed asks, and on what timeline and cost?
7. Does the rename to شركة التأمين الأهلية apply at launch?
8. Who owns IR content, and is the IPO quiet period active?
9. Does 1 Jan 2027 still hold?
10. Does the new app replace the current store listing (about 2.6 stars) or ship as a new one?
