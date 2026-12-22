# Product and workflows
ASSIMÉ is an AI-assisted multi-tenant storefront factory for independent sellers; marketplace discovery is optional later, not the V1 core. Responsive web first. Distinguish operator, merchant, merchant team, shopper, and optional carrier. Merchant team roles limit catalog/order access; avoid unrestricted payout edits. Operator support/impersonation requires explicit scope, audit and authorization.

## Onboarding
1. Select country, language and merchant type; display verified supported currencies/payment choices.
2. Upload 1–2 product photos (optional for digital services), validate/crop/preview, identify likely sector with uncertainty: cosmetics, apparel, electronics, food, books, digital goods, crafts, home, other. Let owner correct.
3. Collect business name, international contact number, optional email/social, product name, price, inventory, description, brand assets. No fabricated price/stock/certifications.
4. Physical/digital/mixed; zones, pickup, currency, seller-configured taxes/terms; collect digital-file rights.
5. Generate draft, promotional art, optional video and creative alternatives. Owner previews/edits; no fake inventory/reviews.
6. Save a durable tenant-scoped draft automatically; enforce one active free draft per verified account. Reserve safe unique slug temporarily; only publish a verified subdomain on activation. Custom domain requires ownership verification, TLS and vetted host mapping. Do not claim brand/domain available.
7. Secure merchant account onboarding/payment and fulfillment configuration. Follow versioned commercial mode in platform-control.md: launch free private preview then optional payment, later prepay-before-generation if owner selects; 5,000 XOF is configurable launch hypothesis. Separate generation, activation entitlement and publication. Persist and resume private preview with no real sales; permit limited revisions or abandonment.
8. Publish only after review and checkout validation (or explicit manual/POD mode), policies/contact. Allow unpublish/rollback.

## Shopper
Hero, categories, search/filter, product detail, gallery, variants, currency and availability, cart, server checkout, confirmation and order history/status. Mobile-first; accessible semantics, contrast, keyboard, reduced motion; use real product photos. Guest/account checkout, receipt, explicit fees and seller contact. No fake estimates; buyer sees shipping fee or quote basis, known zone/pickup and transparent status.
Physical: minimal address/contact; preserve order record, WhatsApp optional coordination after purchase. Share reference and minimal details rather than sensitive data in URL.
Digital: private files, authorized order-scoped time-limited download after confirmed payment; no public paid URLs. Receipt/account access, reasonable resend/re-download policy. Include refund rules, customer contact, abuse reporting and seller moderation. Do not list prohibited or misrepresented goods.

## Merchant admin
Keep merchant UI extremely simple: Overview, My products, My orders, Appearance, Payments, Settings. Progressive disclosure for advanced fields; no code or raw CSS required. Make essential actions prominent, mobile-friendly and accessible; expose role-aware controls only. Validate settings server-side.
Catalog CRUD, categories, SKU/variants, stock, validated batch import/export; media/digital files, edit or replace generated art, unlink referenced assets safely. Orders/status timeline, fulfillment, returns/refunds if supported, download resend, manual payment separately audited. Never let arbitrary toggle mark an integrated payment paid. Revenue derived from verified records, separate currencies, distinguish gross/net/fees and unpaid.
Theme editor: sections/order, palette, fonts, media, content, motion presets, drafts, responsive preview, publish/rollback. Provide simple controls to choose still background, lightly animated photo, AI-generated video, uploaded image/video. Replace backgrounds independently of products; preserve original versions and responsive/poster fallback. AI generation status, retry/regenerate/selective edit, quota and approved asset history. Seller may upload own media or disable video/animation.
Store settings: identity, contact, payment account onboarding, rails, zones, domain, notification/team roles; sensitive changes step-up and audit.
Reports/export scoped to tenant; no cross-store data.

## Operator console
Tenant provisioning and lifecycle controls, activation mode and launch/promo plan, configurable timing and pricing per country, commission/fee version, country/provider capability, AI quotas/costs, directory, moderation, audit, authorized support, incidents, scoped platform analytics. Owner can change future commercial mode from free preview to prepay without deployment; see platform-control.md. Never expose raw secrets or unrestricted access to private merchant/customer data. Distinguish commerce payment, activation, payout and publication entitlement. Preserve paid buyer digital access even if merchant plan later changes. Use low setup price (owner launch hypothesis 5,000 XOF) and configurable versioned commission; not confirmed tariff. Snapshot fee and terms, separate any recurring invoice. Avoid custody by using supported provider-managed direct or split settlement; if unavailable, separate platform fee invoice. Evaluate hosting, image/video, support, refund and chargeback costs before final pricing.

## Delivery
V1: seller-configured local zones/cost/pickup, WhatsApp after purchase for coordination; manual status visibly labeled, in-platform record remains durable.
V1.5: vetted courier/transitaire directory by actual routes and country, verified contacts with consent; selection not booking, no promise of delivery. Cross-border requires actual eligible routes, customs/duties responsibility and cost/timing disclosure.
Later: contracted carrier API, verified quotes, booking, tracking, proof, dispute workflow. Avoid sending packages or committing carriers without authorization.
Optional future custom domain self-service, multi-shop teams, marketplace, translations, marketing, more providers and merchant app once core isolation/purchases pass.

## Merchant return and prototype
Show saved drafts when the merchant returns, including generation status, mobile/desktop previews, chosen background and activation quote. Never silently discard on logout. Use owner's separate scoped merchant account for first pilot, with same journey as future sellers. Test free preview, activation, real store editing and later owner policy change without blocking existing drafts.
