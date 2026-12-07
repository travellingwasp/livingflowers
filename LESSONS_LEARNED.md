# Lessons Learned

Reusable operational lessons only. Do not record mere task completion as a lesson.

## Audience lessons

- None yet.

## Search lessons

- First observed date: 2026-07-09
  - Evidence: Search Console was verified and sitemap submission was completed manually, but repository state still marked Search Console as unconfigured.
  - Confidence: high
  - Operational rule: After any owner-completed external setup, immediately update `data/experiment-state.json` so the daily agent does not optimize against stale blockers.
  - Status: active

- 2026-08-06 | Evidence: data/metrics-snapshot.json.generatedAt 2026-08-06T07:56:40.558Z shows GSC actualDataEndDate 2026-08-03 with impressions = 85 and clicks = 0 after snippet/meta edits and on-page improvement | Confidence: high | Rule: When a small site is indexed and emits impressions but records zero clicks within a short window, prioritize respectful, owner-led distribution to relevant communities (and/or uploading a manual metrics snapshot tied to the post) before repeating further site edits; this avoids confounding experimental signals. | Status: recommended

- 2026-08-11 | Evidence: data/metrics-snapshot.json.generatedAt 2026-08-11T11:26:08.847Z shows Google Search Console authoritative actualDataEndDate 2026-08-08 with impressions = 99 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For short, focused traffic experiments where a small site already emits impressions, the highest-leverage action to obtain independently verifiable human visits is respectful, owner-executed distribution to relevant communities (and/or uploading a manual metrics snapshot tied to the post). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

- 2026-10-07 | Evidence: data/metrics-snapshot.json.generatedAt 2026-10-07T11:49:23.631Z shows GSC actualDataEndDate 2026-10-04 with impressions = 93 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 (snapshot range end ≈ 2026-10-07) | Confidence: high | Rule: For small sites that already emit measurable Search impressions, the single highest-leverage action to obtain independently verifiable human visits is respectful, owner-executed, community-first distribution linking to clear utilities (and/or uploading a manual metrics snapshot tied to the post). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

- 2026-10-08 | Evidence: data/metrics-snapshot.json.generatedAt 2026-10-08T12:04:25.839Z shows GSC actualDataEndDate 2026-10-05 with impressions = 93 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 (snapshot range end ≈ 2026-10-08) | Confidence: high | Rule: For small sites that already emit measurable Search impressions, the single highest-leverage action to obtain independently verifiable human visits is respectful, owner-executed, community-first distribution linking to clear utilities (and/or uploading a manual metrics snapshot tied to the post). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

## Content lessons

- None yet.

## Tool/product lessons

- None yet.

## Technical SEO lessons

- First observed date: 2026-07-08
  - Evidence: The experiment began without a confirmed production domain or analytics credentials.
  - Confidence: high
  - Operational rule: Keep domain, Cloudflare, and Search Console setup as explicit owner-gated tasks until they are completed; once completed, update experiment state the same day.
  - Status: active

- First observed date: 2026-07-21
  - Evidence: While metrics remain unavailable, adding explicit meta titles and descriptions for each published page is a low-effort change that increases the chance of attractive search snippets and higher CTR once impressions arrive.
  - Confidence: medium
  - Operational rule: When external metric visibility is delayed, prioritize snippet readiness (meta title/description) and minimal structured data to improve the site's appearance in search results as soon as indexing information appears.
  - Status: active

- First observed date: 2026-07-23
  - Evidence: Pages on the site already show impressions in Search Console but zero clicks; improving meta title and description (snippet content) is a low-effort, high-leverage action that can raise CTR quickly once Google re-crawls and refreshes the snippet.
  - Confidence: medium
  - Operational rule: When pages have impressions but no clicks, prioritize tightening the meta title and description to: 1) match the likely query intent, 2) state clear user benefit, and 3) include a concise call to action or unique utility (e.g., "estimator", "checklist", "calculator"). Track CTR in Search Console for two weekly refresh cycles to validate impact.
  - Status: active

- First observed date: 2026-07-23
  - Evidence: Pages on the site already show impressions in Search Console but zero clicks; improving meta title and description (snippet content) is a low-effort, high-leverage action that can raise CTR quickly once Google re-crawls and refreshes the snippet.
  - Confidence: medium
  - Operational rule: When pages have impressions but no clicks, prioritize tightening the meta title and description to: 1) match the likely query intent, 2) state clear user benefit, and 3) include a concise call to action or unique utility (e.g., "estimator", "checklist", "calculator"). Track CTR in Search Console for two weekly refresh cycles to validate impact.
  - Status: active

## Distribution lessons

- None yet.

## Analytics lessons

- First observed date: 2026-07-09
  - Evidence: Cloudflare Web Analytics snippet was configured and an owner test visit appeared, but automatic metric ingestion is not yet available.
  - Confidence: high
  - Operational rule: Treat owner test visits as analytics validation only, not traffic success; real traffic metrics require Cloudflare API access or manual imports.
  - Status: active

- First observed date: 2026-07-21
  - Evidence: The lack of API ingestion has repeatedly prevented the daily agent from making decisions based on real metrics.
  - Confidence: high
  - Operational rule: Provide a documented manual import format (CSV/JSON) for Cloudflare and Search Console exports so owners can add metric snapshots to the repository when API access is not possible.
  - Status: recommended

- First observed date: 2026-07-21
  - Evidence: A sample file (data/manual-metrics-import.json) is now present in the repository. This allows the owner to drop real exports into the repository so the daily agent can read metrics while API credentials remain unavailable.
  - Confidence: high
  - Operational rule: When API access is infeasible, upload a vetted manual metrics snapshot weekly (or daily if available) using the sample schema. The daily agent will treat uploaded snapshots as authoritative for the run day.
  - Status: active

- First observed date: 2026-10-06
  - Evidence: data/metrics-snapshot.json.generatedAt 2026-10-06T12:03:45.753Z shows GSC actualDataEndDate 2026-10-03 with impressions = 98 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For small sites that already emit measurable search impressions, the single highest-leverage missing action to obtain independently verifiable human visits is respectful, owner-executed, community-first distribution linking to clear utilities (and/or uploading a manual metrics snapshot tied to the public post/referrer). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

- First observed date: 2026-10-07
  - Evidence: data/metrics-snapshot.json.generatedAt 2026-10-07T11:49:23.631Z shows GSC actualDataEndDate 2026-10-04 with impressions = 93 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 (snapshot range end ≈ 2026-10-07) | Confidence: high | Rule: For short, focused traffic experiments where a small site already emits impressions, the highest-leverage action to obtain independently verifiable human visits is respectful, owner-executed distribution to relevant communities (and/or uploading a manual metrics snapshot tied to the post). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

- First observed date: 2026-10-26
  - Evidence: data/metrics-snapshot.json.generatedAt 2026-10-26T11:10:34.667Z (GSC actualDataEndDate 2026-10-23) shows impressions = 87 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small site that already emits measurable Search impressions, the single highest-leverage missing action to obtain independently verifiable human visits is owner-executed, community-first distribution linking to clear utilities (and/or uploading a manual metrics snapshot tied to the public post/referrer). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: final

- First observed date: 2026-11-01
  - Evidence: data/metrics-snapshot.json.generatedAt 2026-11-01T11:52:26.843Z (GSC actualDataEndDate 2026-10-29) shows impressions = 78 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: final

## Content lessons

- None yet.

## Tool/product lessons

- None yet.

## New reusable lesson (appended 2026-10-11)

- 2026-10-11 | Evidence: data/metrics-snapshot.json.generatedAt 2026-10-11T11:26:08.847Z (GSC actualDataEndDate 2026-10-08) shows impressions = 93 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 (snapshot range end ≈ 2026-10-11) | Confidence: high | Rule: For small sites that already emit measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the highest-leverage missing action to obtain independently verifiable human visits. Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

## New reusable lesson (appended 2026-10-13)

- 2026-10-13 | Evidence: data/metrics-snapshot.json.generatedAt 2026-10-13T12:44:52.617Z (GSC actualDataEndDate 2026-10-10) shows impressions = 83 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 (snapshot range end ≈ 2026-10-13) | Confidence: high | Rule: For small sites that already emit measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the highest-leverage missing action to obtain independently verifiable human visits. Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended

## New reusable lesson (appended 2026-10-26)

- 2026-10-26 | Evidence: data/metrics-snapshot.json.generatedAt 2026-10-26T11:10:34.667Z (GSC actualDataEndDate 2026-10-23) shows impressions = 87 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: final

## New reusable lesson (appended 2026-11-01)

- 2026-11-01 | Evidence: data/metrics-snapshot.json.generatedAt 2026-11-01T11:52:26.843Z (GSC actualDataEndDate 2026-10-29) shows impressions = 78 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: final

## New reusable lesson (appended 2026-11-27)

- 2026-11-27 | Evidence: data/metrics-snapshot.json.generatedAt 2026-11-27T15:09:59.562Z (GSC actualDataEndDate 2026-11-24) shows impressions = 52 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: active

## New reusable lesson (appended 2026-11-28)

- 2026-11-28 | Evidence: data/metrics-snapshot.json.generatedAt 2026-11-28T14:15:57.582Z (GSC actualDataEndDate 2026-11-25) shows impressions = 51 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: active

## New reusable lesson (appended 2026-11-29)

- 2026-11-29 | Evidence: data/metrics-snapshot.json.generatedAt 2026-11-29T14:18:40.294Z (GSC actualDataEndDate 2026-11-26) shows impressions = 49 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: medium | Rule: When owner-executed distribution does not occur within a week and pages show recurring impressions but zero clicks, prioritize targeted meta title/description edits on the pages with impressions to improve CTR before publishing new pages. | Status: recommended

## New reusable lesson (appended 2026-11-30)

- 2026-11-30 | Evidence: data/metrics-snapshot.json.generatedAt 2026-11-30T16:59:37.871Z (GSC actualDataEndDate 2026-11-27) shows impressions = 50 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: active

## New reusable lesson (appended 2026-12-02)

- 2026-12-02 | Evidence: data/metrics-snapshot.json.generatedAt 2026-12-01T23:56:15.489Z (GSC actualDataEndDate 2026-11-28) shows impressions = 61 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: active

## New reusable lesson (appended 2026-12-03)

- 2026-12-03 | Evidence: data/metrics-snapshot.json.generatedAt 2026-12-03T05:07:02.707Z (GSC actualDataEndDate 2026-11-30) shows impressions = 67 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: active

## New reusable lesson (appended 2026-12-04)

- 2026-12-04 | Evidence: data/metrics-snapshot.json.generatedAt 2026-12-04T05:59:45.072Z (GSC actualDataEndDate 2026-12-01) shows impressions = 71 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: active

## New reusable lesson (appended 2026-12-07)

- 2026-12-07 | Evidence: data/metrics-snapshot.json.generatedAt 2026-12-07T17:06:38.694Z (GSC actualDataEndDate 2026-12-04) shows impressions = 78 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 | Confidence: high | Rule: For a small indexed site emitting measurable Search impressions, owner-executed, community-first distribution (and/or uploading a manual metrics snapshot tied to the public post/referrer) is the single highest-leverage missing action to obtain independently verifiable human visits. | Status: final

## Failed approaches not to repeat

- None yet.

## Validated strategies worth repeating

- Produce crawl artifacts and canonical mappings immediately when indexing is the primary bottleneck; do not wait for owner deployment to create these repository-level files.
- When metric ingestion is delayed, prepare snippet-ready metadata (meta title/description) and document a manual import path for metrics to enable data-driven daily decisions.
- When pages show impressions but zero clicks, updating and clarifying meta title and description to match query intent and state concrete utility is a low-effort action that should be tried before producing new pages.

## Final operational note

- 2026-10-06 | Evidence: data/metrics-snapshot.json.generatedAt 2026-10-06T12:03:45.753Z shows GSC actualDataEndDate 2026-10-03 with impressions = 98 and clicks = 0; Cloudflare Web Analytics verifiedHumanVisits = 0 (snapshot range end ≈ 2026-10-06) | Confidence: high | Rule: For small sites that already emit measurable search impressions, the single highest-leverage action to obtain independently verifiable human visits is respectful, owner-executed, community-first distribution linking to clear utilities (and/or uploading a manual metrics snapshot tied to the public post/referrer). Agent-only repository edits without owner distribution are unlikely to produce independently verifiable human visits quickly. | Status: recommended
