# API shape canary report — 2026-11-30T03-00-48-142Z

- Compared at: 2026-11-30T03:00:48.142Z
- Drift: **YES**

Structural only (added / removed / type-changed paths). Bodies are not stored.

## Notes

- Token present (eyJh…NBGw (len=1513)); auth=DPoP
- Preferring LinusTechTips (59f94c0bdd241b70349eb72b) for content samples
- content-post sample is LinusTechTips
- OIDC clientId=fp-tv-app (evidence: frontend TV config)
- artifacts/frontend/4.5.22-316-d74397b/.../js/index-BZVDPgzb.js — o_={baseUrl:"https://auth.floatplane.com",realm:"floatplane",clientId:"fp-tv-app",usesExtendedSecurity:!0,...}

## `content-creator`

- Unchanged paths: 71
- Added (0): (none)
- Removed (2): `$[].metadata.galleryCount`, `$[].metadata.hasGallery`
- Type-changed: (none)

## `content-post`

- Unchanged paths: 127
- Added (0): (none)
- Removed (15): `creator.card`, `creator.category`, `creator.cover`, `creator.defaultChannel`, `creator.discoverable`, `creator.incomeDisplay`, `creator.liveStream`, `creator.owner`, `creator.subscriberCountDisplay`, `creator.subscriptionPlans`, `creator.visibility`, `galleryAttachments` … (+3 more)
- Type-changed: (none)

## `user-self`

- Unchanged paths: 22
- Added (0): (none)
- Removed (0): (none)
- Type-changed: (none)

## `user-subscriptions`

- Unchanged paths: 26
- Added (3): `$[].plan.allowPromotionCodes`, `$[].plan.priceMinor`, `$[].plan.priceYearlyMinor`
- Removed (0): (none)
- Type-changed: (none)

## Labels

- Paths are **observed** live shapes, not OpenAPI authority.
- Do not invent OpenAPI properties from a single sample; treat drift as review evidence.
