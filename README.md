# hamlet — an integrated property workspace (IWMS)

**hamlet** is an integrated commercial and residential property workspace (IWMS), developed by Impact in Business Recruitment Group Limited (IBR). It connects property information, portfolios, listings, deal progression, organisation and team workflows, broker profiles, communications and shared resources in one environment. CRM and community features support this wider workspace; they are not the product's defining category.

- **Website:** https://www.hamlet-ai.co.uk
- **Repository:** https://github.com/hamletofficial/oss
- **Product direction:** Integrated workspace for commercial and residential property markets.
- **Core principle:** *Less fragmentation, more connected deals.*

## Repository overview

This repository contains the public website and much of the client-side Hamlet application, alongside Firebase configuration, security rules, backend functions, worker code, supporting documentation and desktop-app resources.

| Area | Main paths | Purpose |
|---|---|---|
| Public website | Root-level `*.html`, `index.css`, `index.js` | Homepage, company information, contact and public entry points |
| Legal and policy pages | `legals/` | Terms, privacy, cookies and IBR fee information |
| Member community | `members.html`, `directory.html`, `profile.html`, `editprofile.html`, `posts.html`, `messages.html`, `settings.html` | Profiles, directory, social updates, messaging and account settings |
| Property and portfolios | `app/public/`, `portfolio.html` | Property listings and portfolio experiences |
| Deal workspace | `app/hamlet/`, `hamlet-workspace.css`, `hamlet-workspace.js` | Deal pipeline and workspace interface |
| Broker intelligence | `rankings.html`, `insights.html`, `hamlet-ai-assistants.js` | Rankings, insights and AI-assistant integration |
| Shared visual system | `theme.css`, `theme.js`, `mobile-compat.css`, `mobile-compat.js` | Shared theme and responsive compatibility |
| Firebase | `firebase-config.js`, `firebase.json`, `firestore.rules`, `firestore.indexes.json`, `storage.rules`, `database.rules.json` | Client configuration and backend service/rule definitions |
| Backend functions | `functions/`, `sagat/`, `ryu/`, `ken/` | Firebase Functions codebases and supporting files |
| AI gateway and workers | `hamlet-ai-gateway/`, `worker/` | Worker-side integrations |
| Desktop and supporting code | `desktop/`, `scripts/`, `src/`, `dataconnect/` | Desktop-related code, scripts and data tooling |
| Administration | `superuser/` | Super-user administration pages |
| Documentation and tests | `docs/`, `tests/`, `SECURITY.md`, `PAGE-STANDARDS.md`, `PROFILE-SERVICE.md`, `UX-UI-ROADMAP.md` | Guidance, standards, service documentation and tests |

This is a navigational overview, not a complete specification. Verify current files, imports and deployment configuration before making changes.

## Product capabilities

Hamlet's IWMS direction is to connect the information and workflows involved in commercial and residential property activity, rather than operate as a standalone CMS or pure CRM.

- **Commercial and residential property:** property records, listings, portfolio views and building information.
- **Portfolio workflows:** connected property records and portfolio-related activity.
- **Deal progression:** pipeline stages, associated records, critical dates and transaction workflows.
- **Organisations and teams:** organisation-scoped records, membership, roles, assignments, files and governance.
- **Professional network:** member profiles, directory, rankings, posts and communications.
- **Shared resources:** access-controlled resources and files associated with supported workspace records.
- **AI assistance and insights:** AI-related interfaces, gateway integrations and analytical views, subject to service configuration.
- **Identity and administration:** authentication, account settings, verification and restricted administrative controls.

Availability may depend on authentication, verification state, Firebase configuration, deployed functions and external service credentials.

### Sustainability and property data

Hamlet supports sustainability-oriented property content and workflows, including Passivhaus and EnerPHit resources (see `/resources/passivhaus.html` and `/resources/enerphit.html`) and energy-related property fields.

The intended enrichment journey links address discovery, energy-performance evidence and assisted workflows:

1. **Address discovery:** Google Places integration supports structured address selection in the property-entry workflow.
2. **EPC lookup:** UK EPC register data can be matched against normalized address/postcode information and reviewed for use in property fields, where the relevant integration is configured.
3. **AI assistance:** structured property and energy inputs can inform the Deal Copilot and Listings Assistant. Generated guidance remains subject to user review and source validation.

Sustainability claims must be evidence-backed. A user-entered claim is not independent certification by Hamlet, and the interface must not imply certification without supporting evidence.

## Hamlet Organisations

Hamlet Organisations extends individual broker functionality with **organisation-scoped workspaces** for property firms and professional teams. A user retains an independently usable personal account and may belong to multiple organisations. Membership does not silently transfer personal deals, properties or files into an organisation.

### Main routes

| Route | Purpose |
|---|---|
| `/organisation.html` | Members Area: memberships, organisation creation following subscription entitlement, invitations and member-role management |
| `/invoice.html?organisation=1` | Organisation subscription checkout entry point |
| `/app/hamlet/organisation.html` | Authenticated organisation workspace overview and module navigation |
| `/app/hamlet/organisation-deals.html` | Organisation-owned deals and shared pipeline |
| `/app/hamlet/organisation-properties.html` | Organisation-owned commercial and residential property portfolio |
| `/app/hamlet/organisation-files.html` | Organisation-scoped files and assets |
| `/app/hamlet/organisation-teams.html` | Team administration and supported assignments |
| `/app/hamlet/organisation-activity.html` | Read-only audit history for authorised managers |
| `/app/hamlet/organisation-analytics.html` | Aggregate organisation, team, deal and property metrics |
| `/app/hamlet/organisation-association.html` | Explicit copy of an eligible personal resource into an organisation |
| `/app/hamlet/tenant.html` | Tenant-side authentication handoff |

Routes describe source pages. Hosting rewrites, worker routing and production configuration determine which hostname serves each route.

### Subscription and lifecycle

Organisation creation is subscription-gated. The checkout integration is implemented in `functions/hamlet-organisation-billing.js` and uses Stripe-hosted subscription checkout. Stripe credentials, webhook verification and price identifiers belong in Firebase secrets, not source control.

A successful browser redirect is not proof of payment. The application checks trusted backend checkout state before enabling organisation creation. Registration reserves a unique slug and establishes the creator as initial owner. Organisations have lifecycle states; billing and governance operations may affect access and directory visibility.

### Tenant hostname and sign-in handoff

The intended tenant hostname pattern is:

```text
{slug}.orgs.hamlet-ai.co.uk
```

Firebase authentication is origin-scoped. The main-origin session is not assumed to carry over to a tenant hostname. The source implementation uses a short-lived, single-use handoff:

1. The tenant page announces readiness to the main Hamlet origin.
2. The main page validates the tenant message origin and window source.
3. The trusted `createOrganisationHandoffCode` callable checks email verification, organisation lifecycle, slug and active membership.
4. A cryptographically random code is issued. Only its SHA-256 hash is stored in `organisationHandoffCodes`; the raw code is sent to the exact tenant origin using origin-restricted `postMessage`, not a URL or browser storage.
5. The tenant exchanges the code through `exchangeOrganisationHandoffCode`. The backend validates and consumes it transactionally, rechecks organisation and membership state, and returns a Firebase custom token.
6. The tenant signs in with that token and checks its authenticated organisation context before rendering tenant data.

Handoff codes are short-lived and single-use. A slug is a routing identifier, not an access credential. Every protected operation must independently enforce active membership, role and resource permissions. DNS and TLS configuration alone do not establish that tenant routing, authorised domains, handoff or production access controls are correctly deployed.

### Backend operations

The organisation backend is exported through the default Firebase Functions codebase. Source-level callable operations include:

| Callable | Responsibility |
|---|---|
| `createOrganisation` | Create an organisation, reserve its slug and establish its initial owner |
| `requestOrganisationMembership` | Submit a membership request |
| `reviewOrganisationMembershipRequest` | Approve or decline a membership request |
| `createOrganisationInvitation` | Issue a role-based invitation |
| `acceptOrganisationInvitation` | Accept a valid invitation for the invited, verified account |
| `revokeOrganisationInvitation` | Revoke a pending invitation |
| `changeOrganisationMemberRole` | Change a member role subject to governance safeguards |
| `removeOrganisationMember` | Remove a member and deactivate related assignments |
| `leaveOrganisation` | Leave an organisation, subject to ownership safeguards |
| `updateOrganisationProfile` | Update organisation details and approved public profile projection |
| `submitOrganisationVerification` | Submit company registration details for review |
| `getOrganisationVerificationStatus` | Retrieve authorised verification status |
| `listOrganisationVerificationRequests` | Retrieve the authorised review queue |
| `reviewOrganisationVerification` | Approve or reject a verification submission |
| `copyPersonalResourceToOrganisation` | Create a restricted organisation snapshot of an eligible personal resource |
| `deleteOrganisationDocument` | Delete an organisation document subject to access checks |
| `getOrganisationAnalytics` | Return aggregate metrics to authorised managers |
| `createOrganisationHandoffCode` | Issue a short-lived tenant sign-in handoff code |
| `exchangeOrganisationHandoffCode` | Consume a handoff code and return a tenant-scoped custom token |
| `createOrganisationCheckoutSession` | Create Stripe-hosted organisation checkout |
| `getOrganisationCheckoutStatus` | Confirm checkout entitlement from trusted backend records |
| `transferOrganisationOwnership` | Transfer ownership to another active member |
| `setOrganisationLifecycleStatus` | Apply an authorised lifecycle transition |
| `createOrganisationTeam` | Create a team and configure supported permissions |
| `updateOrganisationTeam` | Update a team and its supported permissions |
| `setOrganisationTeamMember` | Assign or remove an active member from a team |
| `archiveOrganisationTeam` | Archive a team |

Event-triggered audit exports include `recordOrganisationDealActivity`, `recordOrganisationPropertyActivity`, `recordOrganisationDocumentActivity` and `recordOrganisationResourceShareActivity`. These are backend triggers, not client-callable HTTPS endpoints.

Names above describe source exports. Verify the deployed inventory and region in the target Firebase project before relying on a function in production. Organisation and tenant handoff/billing modules declare `europe-west2` in source; confirm deployed configuration independently.

### Data model and access boundaries

Organisation data and governance use dedicated collections, including:

- `organisations`: private organisation records and lifecycle state.
- `organisationSlugs`: unique slug reservations and routing status.
- `organisationDirectory`: whitelisted public profile projection.
- `organisationMembers`: membership, role and active status.
- `organisationInvitations` and `organisationMembershipRequests`: invitation and join-request workflows.
- `organisationVerificationRequests`: private evidence and review records.
- `organisationBilling`, `organisationStripeSubscriptions` and `organisationCheckoutSessions`: trusted billing, entitlement and checkout state.
- `organisationHandoffCodes`: hashed, expiring tenant handoff codes.
- `organisationDeals` and `organisationProperties`: organisation-owned transactions and property records.
- `organisationDocuments`: metadata for organisation files.
- `organisationTeams`, `organisationTeamMembers` and `organisationResourceShares`: team assignments and explicit resource grants.
- `organisationDealEvents` and `organisationActivity`: organisation events and audit history.

Resources may be organisation-wide or restricted to specifically authorised members and teams. The supported team permission model covers assigned deal/property read and write access; it does not imply universal access to every organisation record. Audit history is read-only to clients and limited to authorised owners and administrators.

Tenant documents use the organisation-scoped Storage path:

```text
organisationDocuments/{organisationId}/{resourceType}/{resourceId}/{documentId}/{fileName}
```

### Personal data remains separate

- Personal deals and properties remain in personal collections unless a user explicitly chooses to copy an eligible record into an organisation.
- Copying creates a separate organisation snapshot; it does not move, delete, mutate or automatically synchronize the personal source.
- The copy workflow warns that images, documents and personal record links are not copied. The snapshot begins with restricted access and is governed by tenant permissions.
- Organisation-owned records remain separate from personal collections and public listing projections.
- Organisation files and images do not become public listing media merely because they are uploaded.

### Organisation verification

Verification uses company registration details and a Companies House lookup as evidence for review. A registry match is not automatic verification. Supporting evidence and internal review details are private and must not be exposed through the public directory projection.

## Hamlet Support Centre

Hamlet's public help and product-documentation service is maintained separately from the main application repository. It provides a user-facing reference for navigating the IWMS, understanding supported workflows and resolving common account or workspace issues.

- **Live Support Centre:** https://support.hamlet-ai.co.uk/
- **Source repository:** https://github.com/hamletofficial/stack
- **Product tour:** https://support.hamlet-ai.co.uk/docs/product-tour.html
- **Help guides:** https://support.hamlet-ai.co.uk/support/
- **Bookings:** https://reserve.timify.com/60996e0106234611834f3f23
- **Downloads and installation:** https://www.hamlet-ai.co.uk/download.html

### Support Centre content

The Support Centre includes searchable help topics, FAQs, troubleshooting guidance and dated product updates. Its documentation covers commercial and residential property workflows, portfolios, the deal pipeline, organisation workspaces, member profiles and community tools, Broker Rankings, AI-assisted features and account support. The product tour gives users a guided overview of the connected property and transaction journey.

The Support Centre source repository is organised around these principal files and paths:

| Path | Purpose |
|---|---|
| `index.html` | Primary Support Centre homepage, searchable help topics, FAQs and product updates |
| `support/index.html` | Alternate support landing page and help-guide navigation |
| `docs/product-tour.html` | Guided product tour covering the main workspace areas and workflows |
| `package.json` | Support-site package metadata and local start script |
| `CNAME` | Custom-domain configuration for `support.hamlet-ai.co.uk` |

### Documentation and release discipline

The Support Centre is a separate documentation and publishing surface: changes to the main `oss` repository do not, by themselves, update the Support Centre, and changes to the Support Centre do not deploy the main application. When a product feature or workflow changes, review the relevant help guides, FAQs, troubleshooting content, product tour, navigation links and dated **What's new** entries in the Support Centre repository. Clearly distinguish generally available features from account-dependent functionality, staged rollouts and planned work.

Keep web-app information separate from Windows desktop release information. The desktop installer version must be taken from the official downloads page, not inferred from a web-app update or the Support Centre package version. After publishing documentation changes, check the relevant hosting or GitHub Actions status and test the live Support Centre and product-tour URLs. Avoid including private member information, credentials, verification codes, payment details or other secrets in public examples or support requests.

## Technology and services

The repository includes a primarily static HTML/CSS/JavaScript web application and configuration/code for:

- Firebase Authentication, Firestore, Storage, Hosting and related Firebase services.
- Firebase Cloud Functions and multiple codebases.
- Cloudflare Workers and AI gateway integrations.
- Stripe-hosted subscription checkout and backend billing workflows.
- Desktop application resources and release tooling.

The presence of source or configuration files does not prove that a service is deployed or enabled. Inspect the relevant component configuration and target environment before changing or deploying it.

## Local preview

For a quick preview of static website pages:

```bash
git clone https://github.com/hamletofficial/oss.git
cd oss
python -m http.server 8080
```

Open http://localhost:8080/ in a browser.

A static preview does not deploy backend services. Authenticated and data-driven workflows may require the correct Firebase project configuration, authorised domains, credentials and deployed backend services. Follow component-specific instructions for Functions, Workers and desktop tooling.

## Deployment boundaries

Do not assume one Git push deploys every part of Hamlet.

- **GitHub Pages:** publishes website content according to the repository's Pages settings and publishing source.
- **Firebase:** the repository includes configuration for Hosting, Firestore, Storage, Realtime Database, Remote Config, Data Connect and multiple Functions codebases. Deploy only the intended service using the verified project and CLI configuration.
- **Workers and AI gateway:** inspect the relevant worker directory and deployment configuration. Keep API keys and other secrets in provider secret stores, never in client-side files or committed source.
- **Desktop application:** inspect `desktop/` and its release/build configuration before packaging or publishing a release.

Before deployment, confirm the target environment, inspect the diff and run relevant checks. After deployment, test the affected user journey and review dependent service logs or status.

## Stylesheets, CSS architecture and page conventions

Hamlet uses a layered CSS architecture. Shared stylesheets provide consistent branding, appearance, navigation and responsive behaviour, while page-level stylesheets remain responsible for specialised layouts and page-specific presentation. Not every page imports every stylesheet; inspect the HTML page's `<head>` before assuming a stylesheet is active.

### Shared appearance and brand layer

| File | Responsibility |
|---|---|
| `theme.css` | Shared Hamlet presentation layer. Defines the canonical shared header and navigation treatment, global dark-appearance colour tokens, common surface and text treatments, links and other cross-site presentation rules. |
| `theme.js` | Applies and maintains the `data-appearance="dark"` document attribute, exposes the backwards-compatible `IBRAppearance` API, and applies shared wordmark routing and brand-dot consistency. |
| `hamlet-workspace.css` | Shared workspace components, including primary workspace navigation, universal search and its overlay, related links, authentication and signed-out cards, and supporting interface elements. |
| `hamlet-erp-pages.css` | Additive ergonomic refinements for selected ERP-style pages. Harmonises typography and control sizing without imposing a new page palette, card system, table treatment or navigation design. |

The shared dark palette in `theme.css` uses CSS custom properties on `html[data-appearance="dark"]`, including:

- `--ibr-bg`: `#0b1120` — page background.
- `--ibr-surface`: `#111827` — standard surface and card background.
- `--ibr-surface-raised`: `#1f2937` — raised surface.
- `--ibr-text`: `#f3f4f6` — primary text.
- `--ibr-muted`: `#cbd5e1` — secondary text.
- `--ibr-border`: `#475569` — borders.
- `--ibr-link`: `#93c5fd` — link colour.
- `--ibr-header`: `#071d4a` — brand header colour token.

These are shared design tokens, not a guarantee that every page or component uses every token. Some specialised pages retain their own CSS variables, component rules or local overrides.

### Responsive and page-specific stylesheets

| File | Responsibility |
|---|---|
| `mobile-compat.css` | Shared mobile and tablet compatibility: safe-area insets, viewport sizing, fluid containers, media scaling, form-control inheritance, touch-target sizing and breakpoint-specific layout adjustments. |
| `mobile-compat.js` | Calculates the application viewport-height custom property and refreshes it on resize, orientation changes and page restoration. |
| `index.css` | Styling for pages that use the original site/resource-page design system, including its light surfaces, navigation, buttons and layout helpers. |
| `homepage.css` | Homepage-specific dark presentation, background, header, hero, cards, navigation and responsive layouts. |
| `legal-pages.css` | Isolated legal-document presentation, including the light document canvas, typography, content width and legal-page components. |
| `page-transition.css` | Authentication/page-transition overlay, transition card and spinner presentation. |

Other pages may have dedicated stylesheets or substantial inline `<style>` blocks. Examples include specialised workspace, campaign, support, property and account interfaces. The HTML import order matters: later stylesheets and inline rules can override earlier declarations. Query-string version suffixes on stylesheet links are used for cache-busting and should be preserved or deliberately updated when changing assets.

### Appearance conventions

Hamlet's main application currently uses a dark-only appearance enforced by `theme.js`. The script sets `data-appearance="dark"` on the root HTML element before the page is displayed and observes changes to keep that appearance in place. Its `IBRAppearance` compatibility API reports `dark`; it does not currently implement a user-selectable light/dark preference.

The principal dark surfaces are `#0b1120` for the page background and `#111827` for cards and dark surfaces. The brand header token is `#071d4a`, with light text and blue accents. Maintain adequate contrast for text, controls, links, borders, focus indicators and interactive states.

Legal and policy pages are an intentional presentation exception: `legal-pages.css` provides a light document canvas and dark document text. Do not apply the global dark-surface treatment indiscriminately to these pages. Likewise, retain the existing page-specific appearance where a page has an explicitly separate design system.

### CSS implementation and maintenance

When creating or updating a page:

1. Inspect its existing stylesheet imports and inline styles before adding rules. Reuse the shared theme and workspace components where appropriate rather than duplicating global definitions.
2. Keep page-specific layout, component behaviour and intentional colour schemes in the relevant page stylesheet. Avoid broad selectors or global overrides that unintentionally alter unrelated pages.
3. Preserve stylesheet import order and existing cache-busting query strings unless the asset version is being deliberately changed.
4. Use responsive breakpoints, fluid sizing and safe-area support where appropriate. Check narrow mobile widths as well as desktop layouts.
5. Provide visible `:focus-visible` states, readable colour contrast, usable form controls and touch-friendly interactive targets. Respect `prefers-reduced-motion` for non-essential animation.
6. Keep CSS changes separate from functional JavaScript changes unless the task requires both. `theme.js` and `mobile-compat.js` provide behaviour as well as presentation support.
7. Test the affected page in its actual route and appearance context. A stylesheet being present in the repository does not mean that every HTML page imports it.

The shared stylesheet architecture is intended to improve consistency without forcing every page into an identical layout or colour scheme. Preserve deliberate page-level differences, particularly between the main dark application and light legal documents.

## Security and maintenance

- **Client-side checks are not authorization.** Enforce access through Firebase Security Rules and trusted server-side code.
- **Keep records owner- and tenant-scoped.** Review the data model and Firestore/Storage rules when changing property, profile, deal, document or messaging features.
- **Never commit secrets.** Keep API keys, service-account credentials, private tokens and deployment secrets out of source control.
- **Protect privileged operations.** Verify administrator identity and permissions in trusted rules or server-side code, not solely by hiding pages or buttons.
- **Control public projections.** Publish only fields intended to be public; never copy private account metadata into public records.
- **Review dependencies together.** A feature may span HTML, JavaScript/CSS, Firestore rules, Storage paths, Cloud Functions and worker configuration.

Read [SECURITY.md](SECURITY.md), [PAGE-STANDARDS.md](PAGE-STANDARDS.md) and [PROFILE-SERVICE.md](PROFILE-SERVICE.md) before changing their respective areas.

## Contribution workflow

1. Identify the page or service involved and trace its scripts, styles and data dependencies.
2. Make the smallest coherent change; avoid unrelated formatting or broad replacements.
3. Review the diff for broken paths, duplicated event handlers, exposed secrets and inconsistent access rules.
4. Run the relevant available tests and validation commands.
5. Test the affected flow on desktop and mobile, including signed-out and signed-in states where applicable.
6. Deploy only the relevant component and verify it in the target environment.

Use concise commit messages describing the user-visible change or technical fix. The homepage's GitHub update announcement, where enabled, is driven by the latest commit message on `main`; its subject may therefore be visible to site visitors.

### Organisation tests

The Functions package defines the organisation-focused test command:

```bash
cd functions
npm run test:organisations
```

Review package scripts and Firebase Emulator requirements before running broader backend suites. For tenant-access changes, test Firestore and Storage rules, callable authorization, handoff replay and expiry, role revocation, cross-tenant access and signed-out/verified/unverified states.

## Useful links

- [Live website](https://www.hamlet-ai.co.uk)
- [Source repository](https://github.com/hamletofficial/oss)
- [Security guidance](SECURITY.md)
- [Page standards](PAGE-STANDARDS.md)
- [Profile service documentation](PROFILE-SERVICE.md)
- [UX/UI roadmap](UX-UI-ROADMAP.md)
