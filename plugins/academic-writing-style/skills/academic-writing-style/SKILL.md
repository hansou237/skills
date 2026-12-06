---
name: academic-writing-style
description: Structure and style conventions for any long-form written deliverable meant to be read, graded or handed over - academic and technical reports (internship or mission report, thesis, lab report/TP rendu) as well as studies and analyses (market study, feasibility study, audit, white paper, business report), in any language (rapport, étude de marché, mémoire, compte rendu, dossier). Covers title page, front matter, section structure, figure/table/equation conventions, bibliography, appendices, register and sentence-level style. Use whenever the user asks to write, restructure or format such a document (PDF, Word, LaTeX, Markdown), even if they never mention style. Not for short answers or casual writing.
---

# Academic / technical report style

Reference conventions extracted from a well-executed French engineering-school internship
report (mission technique). These are **structural and typographic conventions**, not
content: apply them to whatever subject the user is writing about. Nothing here is
specific to any one project, company, or person; treat every example below as a
placeholder to replace with the user's real material.

This applies when the deliverable is a **document with an audience** (a report to be
graded, reviewed, or handed to a client/supervisor), not a quick chat answer or a
one-off script. If the user only wants a short write-up, don't reach for this.

**Never use an em dash (—) or en dash (–) anywhere in the produced document, in any
language.** Use a comma, colon, semicolon, or parentheses instead, whichever the
sentence actually calls for. This applies to every convention below, including the
bibliography format and the figure/version-timeline examples.

## Scale the conventions to the deliverable

The full skeleton below (title page, résumé, abstract, acknowledgements, table of
contents, list of figures, bibliography, appendices) belongs to a long document. Applied
to a two-page graded report it is wrong and reads as padding. For a short constrained
deliverable keep only a minimal header (context line, title, authors), numbered sections
with descriptive titles, figures and tables captioned below, and a conclusion that states
limits. Drop the rest.

When a page limit is given it is the hardest constraint in the brief. Meet it before
polishing anything else.

## Recorded user corrections take precedence

If the user has already recorded corrections on their own reports (a memory file, a style
note, an earlier revision they rejected), those override anything in this skill: they are
specific to the actual reader being written for. Check in particular whether they have
already rejected bold lead-in paragraphs, source lines under figures, or explanations of
notions their reader already knows.

## Overall document skeleton

In this order:

1. **Title page**: see below.
2. *(Optional)* **Confidentiality notice**, its own page, if the content is sensitive.
3. **Résumé / Summary** (in the report's main language), its own page.
4. **Abstract** (English), its own page, mirroring the résumé paragraph-for-paragraph.
5. **Acknowledgements**, its own page, short (one paragraph).
6. **Table of contents** (auto-generated from headings).
7. **List of figures** (auto-generated), and a **list of tables** too if there are more
   than 2-3 tables.
8. **Body**, numbered sections (see "Section structure" below).
9. **Bibliography / References**.
10. **Appendices**, lettered (A, B, C...), for material that supports the report but
    would clutter the narrative if left inline (detailed rule tables, full schemas,
    certificates, raw data dumps, extended derivations).

Every section from the résumé onward starts on its own page. Don't run the résumé
straight into the abstract or the TOC into the intro.

## Title page

Top to bottom, centered:

- Institution logo (top-left) and, if applicable, partner/client/company logo (top-right),
  same visual weight.
- One line of program/context metadata in small caps or italics (e.g. "4th year,
  engineering program, work-study track").
- Horizontal rule.
- **Title**, 2-3 lines max, bold, larger serif type. Should name the concrete deliverable
  ("Implementation of an ingestion pipeline for X"), not a vague theme.
- Horizontal rule.
- Author name, bold, surname in small caps or caps.
- A labeled metadata block, two columns (bold label left, value right), e.g.:
  - Host organization:
  - Period:
  - Academic supervisor:
  - Field supervisor:
- Document type and date at the very bottom ("Mission report, Month Year").

## Running headers, footers, page identity

- Header: author and short report title on one side, current section name on the other,
  under a thin rule. Changes automatically per section (a real "fancy header" set-up if
  producing LaTeX, or manually kept in sync otherwise).
- Footer: page number, plus a confidentiality/ownership tag if applicable
  ("Confidential · [Org]").
- Keep this consistent from the first body page to the last appendix page.

## Section structure and numbering

- Up to **three levels** of numbering: `1`, `1.1`, `1.1.1`. A fourth level is a sign the
  section should be split or demoted to a bold lead-in phrase inside a paragraph (see
  below) rather than a numbered heading.
- Typical top-level shape for a technical mission report:
  1. Introduction and context (what the org does, the problem, the arrival context, the
     constraints/objectives that shaped every later decision)
  2. Technical dimensions (the actual work, organized by sub-problem)
  3. Human / project-management dimensions (learning curve, collaboration mode,
     iterations and turning points, risk management)
  4. Conclusion (technical summary, weak points and improvement axes, skills acquired,
     perspectives)
- Each `N.N` subsection should be answerable in isolation: a reader jumping straight to
  "2.3 Data ingestion" via the TOC shouldn't need to have read 2.1 first to follow it
  (short local recap if truly needed, not a re-explanation).

## The core paragraph pattern: problem, constraint, decision, measured impact

This is the single most load-bearing stylistic habit in this kind of report. A
narrative paragraph about a technical or organizational choice almost always follows
this shape, not a flat description:

> *Initial approach X was used because Y. It broke down when Z happened. That forced a
> decision: switch to W. Measured result: metric went from A to B.*

Example (generic, not from any real project):

> The first version issued one API call per sub-resource, roughly ten calls per record.
> On a dataset of a few thousand records, that meant a multi-day build for a tenth of
> the real data. A colleague familiar with the API pointed out an undocumented `fields`
> parameter that returns every nested entity in a single call. Applying it cut the
> ingestion cost from N×M×10 calls to N×M.

Apply this pattern whenever describing a technical decision, not just once at the top:
it's what turns a changelog-style report into a narrative one.

## Quantify every claim you can

Every factual statement that *can* carry a number should carry one: coverage
percentages, row/column counts, before/after ratios, time saved, confidence thresholds.
"Coverage improved significantly" is not this style; "coverage rose from 24% to over
60% once the campaign parameter was set explicitly" is. When a claim can't be
quantified, say so rather than dressing it up ("This risk is qualitative and hasn't
been measured yet.").

## Bold, italics, monospace: what each one is for

- **Bold**: a technical term or decision at the moment it's introduced or named
  ("the **checkpoint mechanism** persists full pipeline state every 50 records"), and
  the handful of numbers/facts a skimming reader must not miss.
- *Italics*: loanwords and English/foreign technical terms embedded in prose (*dataset*,
  *chunking*, *proof of concept*), quoted informal speech (a stakeholder's own words,
  set off in italics rather than a blockquote when short and inline), and the
  "*Source: author*" / "*Source: [reference]*" line under a figure.
- `Monospace`: file names, API endpoints, parameter names, variable/column names, and
  any literal code or config value mentioned in running prose, even a single
  identifier, not just full code blocks.
- Use a **bold lead-in phrase** to open a paragraph as a mini-heading when presenting
  several parallel points inside a subsection, instead of a bullet list, when each
  point deserves a full paragraph of explanation:

  > **Raw performance.** [reasoning...]
  >
  > **Lazy evaluation.** [reasoning...]
  >
  > **Schema discipline.** [reasoning...]

  This reads as connected prose rather than a slide deck, while still being scannable.
  **Audience-dependent: some readers reject this device outright as machine-written
  filler.** Use it for neutral labels that name a topic ("Data.", "Measurement
  protocol.") and avoid it for lead-ins that assert a thesis ("A deep tree overfits.").
  If the user has ever pushed back on it, drop it entirely and open paragraphs with a
  logical connector instead ("Looking at figure 3c, it appears that...").

- For a **timeline of iterations or versions**, use the same device with a version tag
  and date:

  > **v1 (month year), exploration.** [what happened, in prose]
  >
  > **v2 (month year), structuring.** [what changed and why]

## Lists

Use a dash/bullet list only for genuinely short, parallel items (a checklist of
verifications, a set of mutually exclusive outcomes). Even then, lead each item with a
**bold term** and a colon before the explanation, e.g.:

> - **state_valid**: the value is inside the physically possible range, record kept.
> - **state_flagged**: an isolated statistical outlier, record kept but marked.

Numbered lists are for genuinely ordered/prioritized items (steps in a procedure, an
"in decreasing order of value" recommendation list). Don't use a numbered list where a
dash list would do: numbering implies order or priority the content may not actually
have.

## Figures

- Every figure is referenced in prose *before or right where* it appears: never a
  figure with no surrounding sentence pointing to it.
- Caption goes **below** the figure: `Figure N : one-sentence description of what it
  shows.` Add `*Source: [reference]*` on its own short line when the figure comes from
  somewhere else. For a document where every figure is the author's own and no
  bibliography is expected (a graded lab report, for instance), a `*Source: author*` line
  under each one is noise: omit it unless the user asks for it.
- The caption says what the figure shows, never how to read it. Do not explain line
  styles, bolding, shaded bands or log scales to a reader who knows the field.
- For **architecture/flow diagrams**, use colored boxes connected by arrows, not a
  screenshot of a whiteboard:
  - neutral gray for context/inputs boxes,
  - light blue or purple for the main flow's normal-path steps,
  - light green for a positive/fixed/success outcome,
  - light red/pink for a "before" or failure state, in a before/after comparison,
  - light orange for a transitional or warning step.
  Keep box text terse (a title line in bold, 1-3 short lines under it): a figure is a
  map, not a paragraph.
- A **before/after comparison** (old broken behavior vs. fixed behavior) is drawn as two
  side-by-side columns of boxes with a vertical divider, red-tinted column on the left,
  green-tinted on the right, each ending in the measured outcome.
- A **decision tree** (classification/routing logic) is drawn top-to-bottom, one
  diamond-like question box per level, with "yes"/"no" labels on the branching arrows,
  terminal boxes colored by outcome severity.
- Screenshots/external proof (certificates, third-party dashboards) get the same
  captioning treatment, with the real source cited instead of "Source: author".

## Tables

- Use a booktabs-style rule set: one rule above the header row, one below it, one at the
  very bottom, no vertical rules, no shading.
- Caption goes **below** the table (same placement as figures in this style, even though
  some style guides put table captions above: be consistent with whichever you pick,
  and this reference report puts both below).
- Left-align text columns; right-align or center short numeric/code columns.
- A table earns its place when the same information as a paragraph would require
  awkward repeated sentence structure ("group A covers 100%, group B covers 99%, group
  C covers 60%..."): three or more parallel rows of the same shape is the threshold.

## Equations

- Only give an equation a number if you refer back to it by number later in the text.
  A one-off formula stays unnumbered.
- Define every symbol used, in prose, immediately after the equation ("where `z` is the
  99% confidence quantile, `σ` the sample standard deviation, and `n` the sample size").
- Prefer a named formula over an unnamed one when it has a real name in the field
  (state "the modified Z-score is computed as..." rather than just dropping the
  formula).

## Footnotes

Use a footnote for a supplementary reference that would break the sentence's flow if
inlined (a URL, a one-off clarifying aside), not for anything load-bearing to the
argument. If removing the footnote would make the sentence itself wrong, it shouldn't
be a footnote.

## Tone

First person ("I", "we" for a group), reflective and candid rather than purely
self-congratulatory. A strong report documents what didn't work and how it was
corrected, not just the polished final state: a section like "weak points and
improvement axes" or a risks/obstacles subsection is expected, not optional. Present
tradeoffs as tradeoffs ("this is a partial compromise: X, but Y") rather than pretending
every decision was strictly better on every axis.

## Bibliography format

Numbered entries `[N]`, this shape:

> **[N] Author or Organization**, Year: *Title, in italics*. Edition/publisher if a
> book; journal, volume, pages if a paper. For a web resource: "Available online:
> `url`. Accessed [year]."

Cite tools/libraries/standards the same way as papers, not as inline links: if a
library, an API spec, or a named statistical test is used, it gets a bibliography entry
and an inline `[N]` citation the first time it's named. Use real, verifiable citations
only (correct authors, year, venue) - never invent a plausible-looking reference.

## Appendices

Reserve appendices for: a full rule/decision table too long for the body, a complete
data schema, supporting certificates or proof, or an extended derivation. If a reader
would need the appendix to understand the main narrative, it isn't appendix material:
move it inline instead.

## Register: the failure mode to avoid

The most common way this goes wrong is drifting into persuasive-blog register: titles
that seek an effect, aphorisms, short sentences with a punchline, suspense between
sections, a number placed at the end of a sentence to land a blow. A technical reader
reads that as rhetoric where they expect evidence.

Concrete pairs, from a real revision:

| Avoid | Write instead |
|---|---|
| Title: "What actually decides in a mixture model" | Title: "TP2: Gaussian mixture models" |
| Section: "What we can verify" | Section: "Selecting the number of components in two dimensions" |
| Section: "The setting that was deciding for us" | Section: "Influence of covariance regularization" |
| "A mixture model leaves two settings free, and nothing in the data supplies them." | "A mixture model requires fixing the number of components and the covariance shape. The assignment proposes selecting them with a penalized criterion, which we do first on a dataset with three known populations." |
| "This is the turning point of the story." | "Accuracy then drops to about 0.5, and we first attributed that drop to dimensionality." |

The rules that follow:

- Section titles are labels for their content, never theses and never wordplay.
- Sentences are joined by connectors and subordination, not juxtaposed for rhythm.
- Numbers sit inside the reasoning, not at the end as a reveal.
- No rhetorical questions, no suspense, no hook announcing what comes next.
- The introduction states the final result immediately: the reader should know the
  outcome before reading the body.
- Do not blame the brief. If the assignment's premise fails, delimit where it holds and
  where it does not, and attribute the effect to the data regime rather than to what the
  brief did or did not say.

## Calibrate every claim to its evidence

Quantifying is not enough. The strength of the assertion must match the strength of the
evidence behind it.

- Plain assertion for something measured: "the two models are indistinguishable
  (McNemar, p = 1.00)".
- Hedged for an interpretation: "the projection suggests a substructure", not "these
  classes are bimodal".
- A causal claim needs an intervention. Without one, say the mechanism is consistent with
  the observation, not that it explains it.

Keep measured facts and their interpretation in separate sentences.

## Every number must be traceable

Each figure quoted in the text is regenerated from the artifact that produced it, never
transcribed from memory or from an earlier draft. Before delivering, check every number
in the prose against the output it came from. Timings in particular depend on machine
load and thread settings: state the protocol or leave them out.

State the instrument's resolution before comparing anything with it. On a test set of N
examples one error is worth 1/N, and a difference below the detection threshold is
reported as undecided rather than commented on.

## Cutting to a length limit

When the draft runs long, do not compress sentences. Compressed prose is what makes a
report unreadable.

Rank what the document says by distance from what was actually asked:

1. direct answers to the questions in the brief;
2. what justifies or corrects one of those answers;
3. added rigor that answers no question at all.

Delete whole ideas from level 3, then from level 2, and leave the sentences of what
remains intact. A report that answers everything in plain sentences beats one that says
more in cramped ones.

## When producing the actual file

- If the deliverable needs to be a polished PDF and LaTeX is available in the
  environment, this style maps naturally onto a standard `report` class with `booktabs`,
  `tikz` (for the boxed diagrams), `fancyhdr` (for the running headers), and
  `hyperref`/`natbib` for cross-references and citations.
- If producing Markdown, HTML, or a Word document instead, replicate the same structural
  conventions (front matter order, caption placement and wording, bold-lead-in
  paragraphs, quantified claims, figure color-coding) even without LaTeX: the
  conventions are about structure and rhetoric, not about a specific typesetting tool.
- Always ask the user for the real title-page metadata (institution, org, supervisor
  names, dates) rather than inventing placeholders that might get left in by mistake.
