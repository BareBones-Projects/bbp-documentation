**BAREBONES PROJECTS®**  
`CULTURE BY CONCEPT`

# BareBones Media API v1.4.0

For API reference to BareMark virifaction system. 

## Components

- GitHub central repository for brand tokens, design templates, social links, versioned renderer, tests and assets.
- BareMark optional integration: public proof records and hashes, isolated from private vault originals and secrets. Do not claim download or screenshot prevention.

## Endpoints

| Method | Path | Access / Purpose |
|---|---|---|
| GET | `/v1/brand` | Public tokens and approved identity |
| GET | `/v1/socials` | Public approved social link manifest |
| GET | `/v1/assets/{id}/{version}/{filename}` | Public approved immutable assets |
| GET | `/v1/projects/{slug}/manifest` | Public published assets and SHA-256 |
| POST | `/v1/render-jobs` | Authenticated, validated preset-based request; returns 202 and job ID |
| GET | `/v1/render-jobs/{id}` | Authenticated, owner-scoped status |
| POST | `/v1/assets/{id}/publish` | Authorized reviewer approves and publishes exact version |

Render request fields: project slug, template ID, preset, source asset ID (not arbitrary external URLs), brand revision. Outputs: immutable asset ID, version, MIME type, dimensions, digest, provenance, approval state and publication status. Enforce size and job limits, role-based access, no secrets in public manifests, no private data in public image URLs, input validation, rate limiting, idempotency and explicit approval. Keep originals, drafts and public assets separate. No remote deployment or account changes in this release.

## Delivery phases

1. Centralize the existing brand generator and templates. Keep repo-local assets, test all exports and publish a manifest.
2. Deploy read-only gateway and R2 publishing with versioned URLs, cache policy, and rollback to a prior asset version.
3. Add authenticated rendering requests, CI integration, social preview cards, web variants, and optional BareMark proof integration.
4. Add controlled AI enhancement jobs only where meaningful. Check identity, composition, dimensions, artifacting and provenance before publishing.

## Official references

Please review [BareMark API](https://www.changethis.com)
or the [BareMark APP](https://www.changethis.com)

---

**BAREBONES PROJECTS®**  
`CULTURE BY CONCEPT`

2005-2027 © [BAREBONES PROJECTS®](https://barebones-projects.netlify.app/), AND CREATOR/OWNERS. ALL RIGHTS RESERVED. CLIENT/PARTNERS/COLLABORATORS AND THEIR LOGO/BRAND MARKS AND FETURED PROJECTS REMAIN THE PROPERTY OF THEIR RESPECTIVE OWNERS. SEE [CREATOR RIGHTS](docs/policy/OWNERS.md) FOR LIST OF CREATORS ON THIS PROJECT.
