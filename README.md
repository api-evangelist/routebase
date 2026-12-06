# Routebase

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

Routebase is an API lifecycle platform that keeps API documentation, mock servers and contract tests in sync with one living OpenAPI specification, so teams design, mock, test (including OWASP API Top 10 scanning), document and monitor their APIs from a single source. Its public REST API covers specs and push proposals, CI test runs, docs-as-code, SCIM provisioning and security scans, and a remote MCP server gives CI pipelines and AI agents the same access under the same permissions. The provider publishes its own APIs.json index at https://docs.routebase.dev/apis.yml.

**Areas:** API lifecycle management · API Design · OpenAPI · API Documentation · API Testing · API Mocking · API Monitoring · API Security · MCP · AI Agents · Developer Tools · CI/CD

## Routebase on APIs.io

Everything profiled for Routebase is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/routebase/](https://apis.io/providers/routebase/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Routebase API Specs API](https://apis.io/apis/routebase/routebase-api-specs-api/) — Read specifications and their versions, export them as OpenAPI, and record which version a deployment put into an environment.
- [Routebase CI & Test Runs API](https://apis.io/apis/routebase/routebase-ci-test-runs-api/) — Run test suites from a pipeline and collect the result. These endpoints back the `routebase` CLI and the Routebase GitHub Action, and they are the ones a CI…
- [Routebase Docs as Code API](https://apis.io/apis/routebase/routebase-docs-as-code-api/) — Keep documentation pages in your own repository and push them into Routebase from a pipeline. These endpoints back `routebase docs push` and `routebase docs…
- [Routebase SCIM API](https://apis.io/apis/routebase/routebase-scim-api/) — SCIM 2.0 user and group provisioning, as consumed by Okta, Microsoft Entra ID and other identity providers. Available on plans that include SSO.
- [Routebase Security API](https://apis.io/apis/routebase/routebase-security-api/) — Start an OWASP scan, poll it to completion, and read the findings. The SARIF export feeds GitHub code scanning and comparable tools.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Routebase Webhooks](https://apis.io/asyncapis/routebase/routebase-webhooks-asyncapi/)
- [Routebase Webhooks Catalog](https://apis.io/asyncapis/routebase/routebase-webhooks-catalog/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/](https://apis.io/channels/routebase/webhookdeliveries/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [https://mcp.routebase.dev](https://apis.io/servers/routebase/https-mcp-routebase-dev/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Routebase Agentic Access](https://apis.io/agentic-access/routebase/routebase-agentic-access/)

#### JSON Schema (25)

The data models the API reads and writes.

- [BranchPushProposalRequest](https://apis.io/schemas/routebase/routebase-branch-push-proposal-request/)
- [CliRunRequest](https://apis.io/schemas/routebase/routebase-cli-run-request/)
- [CliRunResponse](https://apis.io/schemas/routebase/routebase-cli-run-response/)
- [CliRunStatus](https://apis.io/schemas/routebase/routebase-cli-run-status/)
- [CreateDocFolderRequest](https://apis.io/schemas/routebase/routebase-create-doc-folder-request/)
- [CreateDocFolderResult](https://apis.io/schemas/routebase/routebase-create-doc-folder-result/)
- [CreateDocPageRequest](https://apis.io/schemas/routebase/routebase-create-doc-page-request/)
- [DocPageDetail](https://apis.io/schemas/routebase/routebase-doc-page-detail/)
- [Environment](https://apis.io/schemas/routebase/routebase-environment/)
- [ExecuteTestSuiteRequest](https://apis.io/schemas/routebase/routebase-execute-test-suite-request/)
- [PreviewSpecDraftPushRequest](https://apis.io/schemas/routebase/routebase-preview-spec-draft-push-request/)
- [PromotionResult](https://apis.io/schemas/routebase/routebase-promotion-result/)
- [PushSpecDraftRequest](https://apis.io/schemas/routebase/routebase-push-spec-draft-request/)
- [ReorderTreeItemsRequest](https://apis.io/schemas/routebase/routebase-reorder-tree-items-request/)
- [ScanRun](https://apis.io/schemas/routebase/routebase-scan-run/)
- [ScimGroupListResponse](https://apis.io/schemas/routebase/routebase-scim-group-list-response/)
- [ScimGroupResource](https://apis.io/schemas/routebase/routebase-scim-group-resource/)
- [ScimPatchRequest](https://apis.io/schemas/routebase/routebase-scim-patch-request/)
- [ScimUserListResponse](https://apis.io/schemas/routebase/routebase-scim-user-list-response/)
- [ScimUserResource](https://apis.io/schemas/routebase/routebase-scim-user-resource/)
- [SecurityFindingList](https://apis.io/schemas/routebase/routebase-security-finding-list/)
- [SpecDraftPushProposal](https://apis.io/schemas/routebase/routebase-spec-draft-push-proposal/)
- [SpecDraftPushResult](https://apis.io/schemas/routebase/routebase-spec-draft-push-result/)
- [TestSuiteExecutionResult](https://apis.io/schemas/routebase/routebase-test-suite-execution-result/)
- [UpdateDocPageRequest](https://apis.io/schemas/routebase/routebase-update-doc-page-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Routebase Context](https://apis.io/jsonld/routebase/routebase-context/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [Routebase Api Specs Api Phrasing Overlay](https://apis.io/overlays/routebase/routebase-api-specs-api-phrasing-overlay/)
- [Routebase Ci Test Runs Api Phrasing Overlay](https://apis.io/overlays/routebase/routebase-ci-test-runs-api-phrasing-overlay/)
- [Routebase Docs As Code Api Phrasing Overlay](https://apis.io/overlays/routebase/routebase-docs-as-code-api-phrasing-overlay/)
- [Routebase Public Api Mcp Crosswalk Overlay](https://apis.io/overlays/routebase/routebase-public-api-mcp-crosswalk-overlay/)
- [Routebase Public Api Overlay](https://apis.io/overlays/routebase/routebase-public-api-overlay/)
- [Routebase Scim Api Phrasing Overlay](https://apis.io/overlays/routebase/routebase-scim-api-phrasing-overlay/)
- [Routebase Security Api Phrasing Overlay](https://apis.io/overlays/routebase/routebase-security-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Routebase API Rules](https://apis.io/rules/routebase/routebase-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Routebase Authentication](https://apis.io/security/routebase/routebase-authentication/)
- [Routebase Domain Security](https://apis.io/security/routebase/routebase-domain-security/)
- [Routebase Vulnerability Disclosure](https://apis.io/security/routebase/routebase-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Routebase Scopes](https://apis.io/scopes/routebase/routebase-scopes/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Routebase Plans Pricing](https://apis.io/plans/routebase/routebase-plans-pricing/)
- [Routebase Price Estimates](https://apis.io/plans/routebase/routebase-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Routebase Rate Limits](https://apis.io/rate-limits/routebase/routebase-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Routebase Finops](https://apis.io/finops/routebase/routebase-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://routebase.dev)
- [Documentation](https://docs.routebase.dev/getting-started/)
- [Getting started](https://docs.routebase.dev/getting-started/)
- [API reference](https://docs.routebase.dev/api/routebase-public-api/)
- [Pricing](https://routebase.dev/pricing/)
- [Sign up](https://app.routebase.dev/)
- [Support](https://routebase.dev/support/)
- [Changelog](https://docs.routebase.dev/release-notes/)
- [Blog](https://routebase.dev/blog/)
- [Security](https://routebase.dev/.well-known/security.txt)
- [Terms of service](https://routebase.dev/terms/)
- [Privacy policy](https://routebase.dev/privacy/)
- [GitHub](https://github.com/routebase-dev)

## API Evangelist rating

**Kin Score 78.7** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 91.7 |
| Contract quality | 84.6 |
| Contract governance | 22.0 |
| Operational transparency | 71.4 |
| Developer ergonomics | 85.1 |
| Access clarity | 68.1 |

**Agent readiness 63.8** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 40.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/routebase/](https://apis.io/providers/routebase/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Routebase: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/routebase/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
