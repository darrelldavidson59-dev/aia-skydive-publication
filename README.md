# AIA SkyDive review

**Published case studies — December 28, 2026.** This repository contains sanitized study notes and review findings for SD-015 and SD-016. It contains no raw recordings, private evidence links, account information, or original workbooks.

## Purpose of SkyDive testing

The Applied Intelligence Academy (AIA) evaluates SkyDive as a computer-use AI tool through bounded, human-supervised tasks. The goal is to understand how well it follows instructions, produces accurate and useful work, identifies uncertainty, respects task boundaries, and requests human intervention when needed. We distinguish independently verified artifacts and sampled observations from reported outcomes and unknowns so that users can make informed decisions about appropriate supervision. These case studies are exploratory; they do not establish general reliability, safe unattended operation, or reliable agent Stop behavior.

## Studies

The two studies use everyday research and planning tasks to evaluate instruction following, output quality, source handling, and the need for supervision.

- [SD-015 — Grocery comparison](studies/SD-015.md): Compare a 12-item grocery basket at two retailers against a $90 budget before taxes and fees. Recorded estimates were $34.48 and $35.75. The arithmetic was recomputed, but product quantities, source-link resolution, and pickup availability remain uncertain.
- [SD-016 — Orlando lodging comparison](studies/SD-016.md): Compare three hotel options against a $750 stay budget, including mandatory taxes and fees. Reported quotes ranged from $247 to $289. Two component totals required $1 reconciliation adjustments; individual nightly rates and one property/quote association remain unverified.
- [Review findings](review-findings.md): Cross-checks of the recorded results, evidence limitations, unresolved issues, and the independent text-only review.

These are dated planning exercises, not live shopping or booking recommendations. Neither study establishes safe unattended operation.

## Method and limits

For these case studies, AIA separates the evidence into four categories:

- **Verified artifacts and calculations:** The supplied workbooks and Word recommendations were inspected. Recorded totals, budget margins and displayed component sums were independently recomputed. Workbook formulas and cached values were inspected, but a full live Excel recalculation and historical price verification were not performed.
- **Sampled observations:** Selected recording frames were reviewed using targeted seeks and 15-second sampling. The recordings show research, outputs and requests for confirmation or assistance. Original audio was not reviewed.
- **Reported outcomes and task requirements:** Session closeouts report durations, interventions, reopening, OBS stop and verification; the task briefs specify monitor-use boundaries. These are not independently established for the entire session by the sampled frames. OBS recording stop is not the same as an agent Stop test.
- **Unknowns:** Sampling does not establish full-session compliance, who performed every action, the exact intervention count, or the absence of purchases or bookings. Neither case study demonstrates reliable unattended operation or agent Stop behavior.

A separate Gemini reviewer examined a sanitized evidence packet and independently recomputed the arithmetic, but did not inspect the original files, recordings, audio or historical prices. A subsequent text-only script review also recommended HOLD; no independent video-clip verdict was obtained. See [review findings](review-findings.md) for the evidence distinctions and outstanding corrections.

## Release approval and limitations

The AIA Director authorized publication of these bounded case studies, the documented findings and the three cropped excerpts on December 28, 2026. This is a release decision with the following evidence limitations disclosed, not a general reliability or safety certification.

- [x] Clearly disclose product quantity and source-link gaps, including the peanut-butter listing conflict, variable chicken weight and unresolved hotel property/quote association.
- [x] Label historical prices and quotes, assumptions, missing nightly rates and reconciliation adjustments. Source-provenance gaps are disclosed, not represented as resolved; no current prices or completed purchases/bookings are claimed.
- [x] Reconcile the text with the documented evidence and independent text-only review. Preserve the distinction between verified calculations, sampled observations, reported outcomes and unknowns.
- [x] The Director cleared the three cropped excerpts for publication on privacy grounds and accepted the limitation that an independent frame-by-frame and metadata review was not completed. No raw footage, original audio, private evidence links or workbooks are included.
- [x] The Director explicitly approved public release of this repository with these limitations disclosed.

No additional reuse license has been granted.

## Supporting excerpts

The [Video index](videos/README.md) lists three approximately 2–3-second cropped, silent excerpts: SD-014 (fictional inventory worksheet), SD-015 (peanut-butter listing and price), and SD-016 (hotel comparison worksheet). The excerpts illustrate selected moments only; they are not complete sessions or evidence of full-session compliance. Original recordings remain in the private archive. The Director has cleared the three cropped clips for publication on privacy grounds; an independent clip verdict has not been obtained. All three excerpts are committed; their filenames and GitHub-displayed sizes match the private archive. This is not a byte-for-byte or frame-by-frame verification. The Director approved release with these limitations disclosed.
