---
name: clinical-evidence-synthesis
description: Synthesize a folder or zip of research studies about a clinical intervention into a physician-ready, page-limited Word summary with a GRADE quality assessment, protocol recommendation, evidence gaps, APA citations, tables, and a figure. Use whenever the user uploads multiple studies (PDFs, a zip) and asks to synthesize, summarize, or analyze them to support a decision about adopting or not adopting an intervention in clinical protocols, even if they do not say "GRADE", "synthesis", or "Word".
---

# Clinical Evidence Synthesis for Physician Audiences

Turns a set of uploaded studies into one synthesized, decision-oriented document (default: .docx, 4 pages of main content) for a group of physicians deciding whether to integrate an intervention into clinic protocols.

## Workflow

1. **Unpack and read every study.** Unzip, convert PDFs to text, and read abstracts plus the results, limitations, adverse-event, funding, and blinding details of each. Record, per study: design, n, comparator, dose/route/schedule, primary endpoint with effect size and 95% CI, response/remission rates, timepoints, adverse events, blinding checks, funding or sponsor ties.
2. **Synthesize across studies, not within them.** Group results into **4–6 clinical insights**, each labeled as supporting, refuting, or mixed with respect to integration.
3. **Look up what is not in the studies** (use web search; never cite from memory):
   - Minimum clinically important differences (MCIDs) for every objective measure reported.
   - Peer-reviewed literature on each gap topic.
   - The GRADE methods reference.
   Verify authors, journal, volume, pages, and DOI for each outside citation before using it. If a value or citation cannot be verified (e.g., no MCID exists for a scale), say so in the document rather than inventing one.
4. **Decide the recommendation direction from the evidence** and state it plainly. Tell the user in chat that the direction is a judgment call they can change.
5. **Build the document**, render it to PDF, count pages, and trim until the main content fits the limit. Look at the rendered pages.

## Required document structure (five sections, in this order)

1. **Synthesized Results**: the 4–6 insights in a table (insight | supporting results with APA in-text citations | bearing on integration), an MCID table, and a figure.
2. **Research Quality Assessment (GRADE)**: a table by *outcome* (not by study) with risk of bias, inconsistency, indirectness, imprecision, and certainty (high/moderate/low/very low); a short note on reasons for downgrading, publication bias, and anything that could not be rated.
3. **Recommendations for Clinical Protocol Prescription**
4. **Information Not Known (Gaps in the Literature)**
5. **Conclusions**

After the main content, on a new page: **References**, then **Acronym Definitions**. These two do not count toward the page limit.

## Hard rules from the user

- Audience is about ten medical physicians; the output supports a decision to integrate or not integrate the intervention.
- **Do not** summarize each study individually or write a study-by-study comparison. Cross-study synthesis only. (A forest-style figure is acceptable as a visual of synthesized results; keep prose and tables organized by insight.)
- **Do not** include recommendations for future research anywhere.
- If the recommendation is **not** to use the intervention, **do not** include practical guidance on how to use it (no dosing, monitoring, or patient-selection instructions).
- Use "I recommend", **never** "We recommend".
- In the recommendations section, state explicitly that recommendations are based on the studies reviewed, not on a review of all existing literature.
- In the gaps section, whenever peer-reviewed studies exist on a gap topic, cite them (APA). If none can be verified, say that no citation is provided rather than implying none exists.
- Provide the **MCID (minimum clinically important improvement)** for every objective measure reported anywhere in the document (rating scales, dissociation scales, etc.). Put them in one table and also reference them where first used. For harm measures or measures without an established MCID, say so explicitly (e.g., "none established", "harm measure; no benefit threshold"); do not fabricate. If only a related-scale estimate exists, label it as such.
- APA 7 style for in-text citations and the reference list. Disambiguate same first-author/same-year citations with additional surnames (e.g., "Glue, Loo, et al., 2024"). For more than 20 authors, list the first 19, an ellipsis, then the last author. Italicize journal names and volumes.
- Define **every acronym** used, in a list placed after the references. Prefer few acronyms; spelled-out names in the list rather than in tables to save space.
- Include tables and at least one graph that visualize the synthesized results (e.g., effect sizes with 95% CIs against the MCID band; response-rate differences).

## Formatting specification

- Word (.docx), US Letter, 0.75" margins, **Calibri 11 pt for all text including tables and references** (never below 11 pt in the document body; figure lettering may be smaller).
- Main content (sections 1–5, tables, figure) must be **no longer than 4 pages**. Single line spacing.
- Major section headings (1–5, plus References and Acronym Definitions): bold, 12 pt, **red (C00000)**, with generous space before (about 12 pt) and after (about 4 pt) so the document is not condensed.
- Tables: all cell text **left-justified and vertically centered**; header row shaded and repeated if the table splits; light gray borders; rows should not split across pages.
- References start on a new page (page break before).
- Figure: PNG made with matplotlib (use Carlito if Calibri is unavailable), about 6.5–7 in wide at 250 dpi, two panels maximum, colors grouped by regimen/route, MCID band shaded, caption below with footnotes explaining any calculated values or design caveats (for example, intervals calculated from reported means and SDs, enriched-responder designs, studies omitted from a panel and why).
- Build with docx-js (or equivalent), convert with LibreOffice to PDF to verify page count, and visually inspect rendered pages. Trim words, shrink the figure, or reorder tables to fill white space before touching font size or margins.
- Deliver the final file with `present_files`; keep the chat reply short (what changed, caveats).

## Content guidance

- **Insights** should be framed around clinical questions such as: Is there a rapid effect? How durable is it? Does repeated dosing add benefit over an active comparator? How vulnerable are results to unblinding or expectancy? What is the acute and serious safety profile? Do alternative routes or formulations hold up? Each insight cites the specific effect sizes, CIs, response/remission rates, and adverse-event rates that support it.
- **GRADE**: start RCTs at high certainty; downgrade for risk of bias (e.g., functional unblinding, enrichment designs, sponsor ties), inconsistency, indirectness, imprecision (small n, CIs crossing zero or the MCID), publication bias. Note that publication bias is not assessable with fewer than 10 trials per outcome, and that long-term harms cannot be rated if follow-up is short.
- **Recommendations**: short numbered/bulleted list, each tied to the insight numbers that support it; written only as "I recommend ...".
- **Gaps**: one line per gap (what is unknown in these studies) plus the citation of the published study that addresses it.
- **Conclusions**: two to three sentences restating certainty and the recommendation.

## Quality checks before delivering

- No "We recommend" anywhere; no future-research recommendations; no per-study summaries.
- No how-to-use guidance if the recommendation is against use.
- Every objective measure has an MCID entry or an explicit "none established".
- Every number in the document traces to a source study or a verified outside citation; calculated values are flagged.
- Every in-text citation appears in the reference list and vice versa; every acronym is defined.
- Main content within the page limit; references and acronyms on separate page(s); fonts, red headings, spacing, and table alignment match the specification.
