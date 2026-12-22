---
name: assime-commerce-factory
description: Build, extend, audit, or generate ASSIMÉ, an Africa-first multi-merchant e-commerce SaaS and AI storefront factory, or reusable independent storefronts from merchant photos. Use for autonomous agentic development, tenant isolation, shop provisioning and custom domains, distinctive AI art direction, product catalogs, merchant dashboards, physical and digital fulfillment, centralized payment adapters and direct merchant settlement, commercial plans, deployment, and gated testing. Also use when creating a portable master prompt for another coding agent.
---
# ASSIMÉ Commerce Factory — V2.1

## Mission

Build a real, maintainable commerce platform that lets an entrepreneur create a distinctive shop from one or two product images and a short brief. Reuse a shared commerce engine, not a shared visual template. Default to the West African launch context (including Togo), with an extensible country, currency and language matrix for wider Africa. Use the exact brand ASSIMÉ (uppercase, accented É) in product-facing UI and documents. Keep the existing ASCII skill identifier and choose a separately verified ASCII domain; trademark and domain availability remain unverified.

- Treat platform operator, independent merchant, shopper, and delivery partner as distinct roles. Isolate tenant data.
- Build actual checkout, durable order records, catalogs, and admin; do not deliver a mockup as a working store.
- Generate original visual identities, no exact copies of proprietary competitor interfaces. Prefer Tailwind CSS + daisyUI, with individualized themes, maximum three brand colors plus neutrals, no decorative gradients, and up to two licensed font families. Use merchant-owned product photographs as source of truth. Distinguish generated promotional art and draft product suggestions from factual product imagery and inventory.
- Choose reasonable reversible defaults, record assumptions, implement coherent phases, test, fix, and proceed without routine confirmations. Never claim completion without evidence. Ask only for irreducible missing authorization, secrets, legal/payment decisions, or material requirements.
- Never collect or store raw card numbers, wallet PINs, seed phrases, OTPs, or private keys. Prefer provider-hosted payment flows. Never put private API keys in source, client bundles, chat, demo data or logs.
- If external service is unavailable or undocumented, provide a real interface plus a labeled local test adapter; never invent endpoints, rates, rails, credentials, production transactions or results.
- Implement least privilege, safe defaults, validation, accessibility and mobile performance. Do not promise continuous off-session work, universal AI compatibility, deployment, or payments beyond actual capabilities.

## Read references according to task
- [Product and workflows](references/product.md): onboarding, editor, tenant domains, catalog, checkout, admin, operator console, monetization, delivery.
- [Architecture and data](references/architecture.md): engineering baseline, tenancy, state transitions, infrastructure, AI jobs, security.
- [Art direction and AI generation](references/design-ai.md): image analysis, original creative brief, video, rendering and review.
- [Payments and settlement](references/payments.md): adapters, eligibility, fees, webhooks, reconciliation, optional crypto.
- [Execution protocol and gates](references/execution.md): agent stages, verification, resume checkpoints, deployment, master prompt portability.
- [Creative prompt templates](references/creative-prompts.md): dynamic director, photography, hero, image-to-video, responsive variants, storefront and sales copy; use before any runtime generation.
- [Plans, activation and platform control](references/platform-control.md): configurable creation/payment timing, persistent one-free-draft policy, quotas, super-admin, owner pilot and monetization.
- [Security and private GitHub workflow](references/security-github.md): isolated preview, credentials, private source, staging, controlled agent access, audit, delivery and release.

## Before implementation
1. Inspect workspace, dependencies, existing code, tests, constraints, tools; extend working code instead of replacing it.
2. Determine scope: whole multi-tenant platform, individual shop, module, audit, or master prompt only. Do not build when user wants discussion.
3. Record brief, assumptions, decisions, dependencies, definition of done. Treat 5,000 XOF as the launch activation-price hypothesis, not a permanent tariff. Default to FREE_PREVIEW_THEN_PAY at launch; let authorized owner configure PREPAY_THEN_GENERATE later, plus controlled waiver/pilot offers. Display price and commission before any commitment. Preserve outstanding quotes and purchases; never apply policy retroactively or silently. Do not assert SASP is supported until authentic docs prove capability.
4. Batch critical questions only; don't reask specified decisions. Keep merchant onboarding separate from developer configuration.
5. For live providers identify official documentation and supported jurisdictions. Distinguish actual integration from sandbox/mock. Use server secret configuration, not prompt secrets.

## Autonomous build order
Follow the gates in execution.md; adapt to existing repo without breaking compatibility.
1. Foundation: repository, env schema, migrations, auth, tenants/roles, domain resolution, CI.
2. Shop engine: catalog, variants, media, inventory, carts, server-priced checkout, orders, tenant-scoped APIs.
3. AI creator: intake, sector inference, creative brief, distinct theme specification, image/video jobs, generated drafts, preview/approval, publication.
4. Admin: simple merchant catalog/order/media/theme editing, settings, domain/account setup; separate super-admin controls for all stores, activation timing/plan, fees, countries, payout, AI quotas/costs, carriers, moderation, audit and support.
5. Payments: provider contract, sandbox, verified adapters, idempotent webhooks, fee ledger, refunds, settlement reconciliation, activation billing.
6. Fulfillment: authorized digital downloads, physical orders, WhatsApp, local/cross-border carrier directory, invited partner portal, shipment case/messaging, depot handoff, verified route milestones, notifications and delivery proof/dispute with transparent manual status.
7. Reliability: security, mobile/accessibility/performance, backups, observability, quotas, tenant isolation and end-to-end tests.
8. Handoff: reproducible environment, migration/seed, verified test evidence, guide, blockers, staging then explicitly authorized live launch.

## Runtime creation contract
- Intake one or two authentic images, merchant name, country, contact and minimal product facts. Collect payment and fulfillment choices separately, never credentials in creative brief.
- Infer sector and brand direction with confidence, give correction mechanism. Generate dynamic creative prompts and schema-validated design specification (theme tokens, component composition, motion, asset briefs, copy draft, commerce settings) that deterministic renderer can consume. Never execute untrusted model-generated code in production.
- Generate high-quality product-faithful hero imagery, then use the approved generated still as image-to-video source when animated background selected. Generate/recompose desktop, tablet and mobile variants; use compressed video, image poster, low-bandwidth/reduced-motion fallback and controls. Support still, image motion, AI video and merchant-uploaded media. Queue, budget, persist and retry safely. Preserve ownership/provenance and use honest fallback when capability unavailable.
- Build a navigable private editable draft; no real orders, payments or indexing. Save one active free draft per verified merchant account; resume same draft across sessions and devices; allow limited revisions and explicit archive/discard with abuse controls. Merchant verifies facts, prices, inventory, contact and shipping. Verify activation and payment setup before live checkout/publication; allow preview even when provider unavailable.
- Reserve unique slug atomically; protect draft preview and use time-limited slug reservation; publish only when authorized and eligible, allow rollback. Version shop design, assets, products and settings independently.
- Reuse real storefront engine, not a manually coded backend per merchant.

## Handoff
Provide actual files/code when implementing, not just ideas. State completed phases, executed commands and observed results; identify gaps, blocked dependencies, last verified checkpoint and exact next action. Never fabricate tests, reviews, inventory, payment/fee results, live deployment, domain availability or provider support. Preserve reproducibility.
