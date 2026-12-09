
**Name**: clinical-evidence-synthesis-skill

**Description**: Turns a set of uploaded research studies into one synthesized result that is recorded on a decision oriented document (with defaults: .docx, 4 pages of main content) for a group of physicians deciding whether to integrate an intervention into their set of clinic protocols.

# Synthesis of Clinical Evidence into Protocol Recommendations

## Workflow

1. **Unpack and read every study.** Unzip, convert PDFs to text, and read abstracts plus the results, limitations, adverse-event, funding, and blinding details of each. 
2. **Synthesize results across studies, not within them.** Group results into 4–6 clinical insights 3. **Look up what is not in the studies**:
   - Minimum clinically important differences (MCIDs) for every objective measure reported.
   - Peer-reviewed literature on each gap topic.
   - The GRADE methods reference.
4. **Decide the recommendation direction from the evidence** and state it plainly.
5. **Build the document**, render it to PDF, limit to 4 pages of content

## Required document structure (five sections, in this order)

1. **Synthesized Results**: the 4–6 insights in a table
2. **Research Quality Assessment (GRADE)**: a table by *outcome* (not by study) 
3. **Recommendations for Clinical Protocol Prescription**
4. **Information Not Known (Gaps in the Literature)**
5. **Conclusions**

After the main content, on a new page: **References**, then **Acronym Definitions**. These two do not count toward the page limit.

## Hard rules

- Audience is medical physicians; the output supports a decision to integrate or not integrate the intervention.
- **Do not** summarize each study individually or write a study-by-study comparison. Cross-study synthesis only. 
- **Do not** include recommendations for future research anywhere.
- If the recommendation is **not** to use the intervention, **do not** include practical guidance on how to use it (no dosing, monitoring, or patient-selection instructions).
- Use "I recommend", **never** "We recommend".
- In the recommendations section, state explicitly that recommendations are based on the studies reviewed, not on a review of all existing literature.
- In the gaps section, whenever peer-reviewed studies exist on a gap topic, cite them (APA). If none can be verified, say that no citation is provided rather than implying none exists.
- Provide the **MCID (minimum clinically important improvement)** for every objective measure reported anywhere in the document (rating scales, dissociation scales, etc.). 
- APA 7 style for in-text citations and the reference list. 
- Define **every acronym** used, in a list placed after the references. 
- Include tables and graphs that visualize the synthesized results

## Formatting specification

- Word (.docx), US Letter, 0.75" margins, **Calibri 11 pt for all text 
- Main content must be **no longer than 4 pages**
- Major section headings: bold, 12 pt, **red (C00000)**, with generous space before and after so the document is not condensed.
- Tables: all cell text **left-justified and vertically centered**; header row shaded and repeated if the table splits; light gray borders; rows should not split across pages.
- References start on a new page (page break before).
- Figure: PNG made with matplotlib, about 6.5–7 in wide at 250 dpi, two panels maximum, colors grouped by regimen/route, MCID band shaded, caption below with footnotes explaining any calculated values or design caveats 

## Content guidance

- **Insights** should be framed around clinical questions. Each insight cites the specific effect sizes, CIs, response/remission rates, and adverse-event rates that support it.
- **GRADE**: start RCTs at high certainty; downgrade for risk of bias, inconsistency, indirectness, imprecision, publication bias. 
- **Recommendations**: short numbered/bulleted list, each tied to the insight numbers that support it.
- **Gaps**: one line per gap plus the citation of the published study that addresses it.
- **Conclusions**: two to three sentences restating certainty and the recommendation.

## Quality checks before delivering

- No "We recommend" anywhere; no future-research recommendations; no per-study summaries.
- No how-to-use guidance if the recommendation is against use.
- Every objective measure has an MCID entry or an explicit "none established".
- Every number in the document traces to a source study or a verified outside citation; calculated values are flagged.
- Every in-text citation appears in the reference list and vice versa; every acronym is defined.
- Main content within the page limit; references and acronyms on separate page(s); fonts, red headings, spacing, and table alignment match the specification.
