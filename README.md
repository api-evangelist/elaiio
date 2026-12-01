# Elai.io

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

Elai.io is an AI video generation platform founded in 2021 with Ukrainian roots. It offers a suite of tools including custom avatars, voice cloning, and automated translations, enabling users to create personalized videos at scale for learning, sales, and corporate communications. Trusted by over 2000 companies worldwide, Elai.io focuses on integrity, diversity, and customer success.

**Areas:** AI · VideoGeneration · Automation · Education · Sales

## Elai.io on APIs.io

Everything profiled for Elai.io is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/elaiio/](https://apis.io/providers/elaiio/)** — or go straight to one of the APIs or properties below.

### APIs (16)

- [Elai.io Account & API tokens API](https://apis.io/apis/elaiio/elaiio-account-api-tokens-api/) — Read the workspace API configuration and rotate or revoke the token. Both write operations affect the credential you are calling with.
- [Elai.io Avatars API](https://apis.io/apis/elaiio/elaiio-avatars-api/) — The avatar catalog, and submitting footage for a custom avatar.
- [Elai.io Fonts API](https://apis.io/apis/elaiio/elaiio-fonts-api/) — List the fonts uploaded to the workspace. Fonts are added in the web app's brand kit.
- [Elai.io LLM API](https://apis.io/apis/elaiio/elaiio-llm-api/) — Generate and rewrite slide speech with an LLM.
- [Elai.io Outline API](https://apis.io/apis/elaiio/elaiio-outline-api/) — The prompt-to-video flow: create an outline, generate chapters, script and quizzes, then build a video from it.
- [Elai.io Quiz API](https://apis.io/apis/elaiio/elaiio-quiz-api/) — Generate and rewrite quiz questions with an LLM. Nothing is persisted — save the result onto a slide yourself.
- [Elai.io Rendering API](https://apis.io/apis/elaiio/elaiio-rendering-api/) — Turn a video into an MP4. Both render endpoints are fire-and-forget: a `200` means the job was queued, and failures arrive through the `video_error` webhook.
- [Elai.io Story API](https://apis.io/apis/elaiio/elaiio-story-api/) — Build slides from text, HTML, a URL or a presentation.
- [Elai.io Templates API](https://apis.io/apis/elaiio/elaiio-templates-api/) — Read the private and public slide-template catalog.
- [Elai.io Upload folders API](https://apis.io/apis/elaiio/elaiio-upload-folders-api/) — Organise the media library into folders. Distinct from the folders that organise videos.
- [Elai.io Uploads API](https://apis.io/apis/elaiio/elaiio-uploads-api/) — The media library: images, video, audio and logos.
- [Elai.io Users API](https://apis.io/apis/elaiio/elaiio-users-api/) — Workspace membership, and the identity your token resolves to.
- [Elai.io Videos API](https://apis.io/apis/elaiio/elaiio-videos-api/) — Create, read, update and delete videos, and read their exports, history and player payload.
- [Elai.io Voice customizations API](https://apis.io/apis/elaiio/elaiio-voice-customizations-api/) — Named bundles of TTS settings bound to a voice, referenced from slides.
- [Elai.io Voices API](https://apis.io/apis/elaiio/elaiio-voices-api/) — The voice catalog, custom voices, and speech synthesis for previewing.
- [Elai.io Webhooks API](https://apis.io/apis/elaiio/elaiio-webhooks-api/) — Subscribe to `video_ready` and `video_error` callbacks, and set the HMAC signing secret.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Elai.io Agentic Access](https://apis.io/agentic-access/elaiio/elaiio-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Avatar](https://apis.io/schemas/elaiio/elaiio-avatar/)
- [CurrentUser](https://apis.io/schemas/elaiio/elaiio-current-user/)
- [LessonTemplateDetail](https://apis.io/schemas/elaiio/elaiio-lesson-template-detail/)
- [LessonTemplateSummary](https://apis.io/schemas/elaiio/elaiio-lesson-template-summary/)
- [Video](https://apis.io/schemas/elaiio/elaiio-video/)
- [VoiceCustomization](https://apis.io/schemas/elaiio/elaiio-voice-customization/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Elaiio Context](https://apis.io/jsonld/elaiio/elaiio-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Elai.io API Rules](https://apis.io/rules/elaiio/elaiio-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Elai.io Authentication](https://apis.io/security/elaiio/elaiio-authentication/)
- [Elai.io Domain Security](https://apis.io/security/elaiio/elaiio-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Elai.io Plans Pricing](https://apis.io/plans/elaiio/elaiio-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://elai.io)
- [Documentation](https://elai.readme.io/reference/getting-started-with-your-api)
- [Pricing](https://elai.io/pricing/)
- [Blog](https://elai.io/blog/)
- [Terms of service](https://elai.io/terms-of-service/)

## API Evangelist rating

**Kin Score 47.5** — developing · rubric 0.30.0 · scored 2026-12-01

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 69.3 |
| Contract governance | 79.1 |
| Operational transparency | 0.0 |
| Developer ergonomics | 30.2 |
| Access clarity | 40.0 |

**Agent readiness 43.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 13.6** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/elaiio/](https://apis.io/providers/elaiio/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Elai.io: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/elaiio/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
