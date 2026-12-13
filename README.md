# Vantaca

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Vantaca provides AI‑first HOA management software designed for community association management companies, boards, and homeowners. The platform automates accounting, accounts payable, homeowner ledgers, and workflow processes such as violations, architectural requests, work orders, and collections. It also offers communication tools, vendor and service‑provider management, and detailed reporting to improve financials and operational efficiency. Vantaca exposes a public REST API (Standard APIs v3.8.0) hosted at api.vantaca.net, with OpenAPI specifications available on SwaggerHub. While the API is not self‑serve, customers can grant vendor‑scoped credentials for secure, IP‑restricted access.

**Areas:** HOA · Community Association Management · CAM · Property Management · Real Estate · Accounting · Workflow Automation · Vendor Management

## Vantaca on APIs.io

Everything profiled for Vantaca is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/vantaca/](https://apis.io/providers/vantaca/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [Vantaca /AP/ API](https://apis.io/apis/vantaca/vantaca-ap-api/) — These methods are specific to AP or Invoice related functions and can only be accessed by designated AP credentials. Note: Entering invalid dates may result…
- [Vantaca /read/ API](https://apis.io/apis/vantaca/vantaca-read-api/) — These methods read data and can be called in bulk or for single entities for more efficient processing. </br> All calls will use the same URL path:…
- [Vantaca /write/ API](https://apis.io/apis/vantaca/vantaca-write-api/) — These methods write data. Unless otherwise specified, all object types available are paired with individual /read/ to allow full CRUD (Create, Read, Update,…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Vantaca Agentic Access](https://apis.io/agentic-access/vantaca/vantaca-agentic-access/)

#### JSON Schema (15)

The data models the API reads and writes.

- [actionTypeSteps](https://apis.io/schemas/vantaca/vantaca-action-type-steps/)
- [collectionList](https://apis.io/schemas/vantaca/vantaca-collection-list/)
- [createProvider](https://apis.io/schemas/vantaca/vantaca-create-provider/)
- [createViolation](https://apis.io/schemas/vantaca/vantaca-create-violation/)
- [getAssociationDetails](https://apis.io/schemas/vantaca/vantaca-get-association-details/)
- [getBankAccountList](https://apis.io/schemas/vantaca/vantaca-get-bank-account-list/)
- [getBoardInvoice](https://apis.io/schemas/vantaca/vantaca-get-board-invoice/)
- [getBoardInvoiceList](https://apis.io/schemas/vantaca/vantaca-get-board-invoice-list/)
- [getHomeownerAccountInfo](https://apis.io/schemas/vantaca/vantaca-get-homeowner-account-info/)
- [getProviderList](https://apis.io/schemas/vantaca/vantaca-get-provider-list/)
- [glTransactionHistory](https://apis.io/schemas/vantaca/vantaca-gl-transaction-history/)
- [listInvoices](https://apis.io/schemas/vantaca/vantaca-list-invoices/)
- [responseSuccess](https://apis.io/schemas/vantaca/vantaca-response-success/)
- [TenantData](https://apis.io/schemas/vantaca/vantaca-tenant-data/)
- [violationList](https://apis.io/schemas/vantaca/vantaca-violation-list/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Vantaca Context](https://apis.io/jsonld/vantaca/vantaca-context/)

#### Collections (3)

Postman and Open Collection request collections.

- [Vantaca's Standard APIs /AP/ /AP/ /AP/ API](https://apis.io/collections/vantaca/open-vantaca-ap-api/)
- [Vantaca's Standard APIs /AP/ /AP/ /read/ API](https://apis.io/collections/vantaca/open-vantaca-read-api/)
- [Vantaca's Standard APIs /AP/ /AP/ /write/ API](https://apis.io/collections/vantaca/open-vantaca-write-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Vantaca API Rules](https://apis.io/rules/vantaca/vantaca-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Vantaca Domain Security](https://apis.io/security/vantaca/vantaca-domain-security/)
- [Vantaca Trust Center](https://apis.io/security/vantaca/vantaca-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Vantaca Plans Pricing](https://apis.io/plans/vantaca/vantaca-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Vantaca Rate Limits](https://apis.io/rate-limits/vantaca/vantaca-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Vantaca Finops](https://apis.io/finops/vantaca/vantaca-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.vantaca.com)
- [Sign up](https://community.vantaca.com/entry/register?Target=https%3A%2F%2Fcommunity.vantaca.com%2F)
- [Support](https://support.vantaca.com/hc/en-us/requests/new?__hstc=233546881.273f71d7592768dfad837484cd0c8b17.1687355390577.1688596102941.1688603587250.11&__hssc=233546881.18.1688603587250&__hsfp=771306454)
- [Blog](https://www.vantaca.com/blog)
- [Security](https://www.vantaca.com/security)
- [Compliance](https://www.vantaca.com/security)
- [Terms of service](https://www.vantaca.com/terms-of-service)
- [Privacy policy](https://www.vantaca.com/privacy-policy)

## API Evangelist rating

**Kin Score 24.2** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 45.6 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 10.7 |
| Access clarity | 14.9 |

**Agent readiness 18.2** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 4.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/vantaca/](https://apis.io/providers/vantaca/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Vantaca: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/vantaca/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
