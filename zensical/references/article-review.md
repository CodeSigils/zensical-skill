# Optional article-content review

Use this reference when the user asks to create, draft, review, or improve an article
(whether human- or agent-written). Apply editorial guidance during drafting to avoid
AI slop, not just as a post-hoc pass. Read and follow any editorial guidance in the target repository
first. This is a portable suggestion pass, not a house style, an SEO formula,
or a publication gate.

When guidance conflicts, follow the target repository's published editorial
rules first, then the user's explicit instruction, then a supplied writing
sample, then general defaults. A writing sample lends style traits only; it
never supplies facts, claims, or experiences.

Start with the [shared target-first method](../SKILL.md#shared-target-first-method).
This reference adds article-review observations after that method.

## Article-start handoff

When creating or substantially drafting an article, do this after inspecting
the target's editorial guidance and before writing substantive prose. Keep the
result compact and in the working conversation unless the target already owns
an article-brief format:

- name the article form and the reader's question;
- state the bounded insight, recommendation, or uncertainty the author can
  actually support;
- name the evidence boundary: direct observation, repository evidence, current
  primary sources, or clearly labelled community reports;
- identify volatile facts that need a current source and any personal context
  the agent must ask the maintainer to supply; and
- sketch only the sections needed to carry the reader from opening observation
  to useful takeaway.

At roughly a third of the draft, pause when the article is evidence-heavy or
has grown beyond its original shape. Check that the claim remains supportable,
the evidence is explaining rather than accumulating, and the structure still
fits the chosen form. This catches scope drift while a draft is cheap to move.

This is a target-guidance-first handoff, not a mandatory template, score,
research agent, or publication gate. A short note, reference page, or article
with a target-owned brief can use a smaller version or its existing process.

## Form-fit check

Before applying an evidence-led shape, name what the page is trying to be and
what the reader needs from it. A field note, experiment report, or technical
essay benefits from an observation, its evidence boundary, and a consequence
for the reader. A guide or explainer may instead need a reader problem followed
by a supported path through it. A reference page should lead with the answer
and preserve fast retrieval.

Use this distinction to decline an unnecessary rewrite as well as to suggest
one. Do not give a reference page an invented scene or give a field note a
generic documentation skeleton. Record the chosen form and the reason for any
shape recommendation in the review report.

When adapting working notes, check the draft against the reader's task.
If the reader came to repeat a procedure, can they try it from the article
alone? Keep the starting example, the action and an observable result
together. Preserve a lookup table if readers will need it mid-task. Label
local shortcuts alongside the defaults and show how to get the same result
without the customization when possible. Keep private notes separate from
the publishable example unless the user asks to edit them.

Try a copy of the rendered example when practical. A copied command can lose
a delimiter or depend on an earlier edit. Check that the instructions and
any [screenshots](media.md#screenshots-and-animated-walkthroughs) agree on
the starting state. Distinguish a result you reproduced from an explanation
you inferred, especially for performance claims.

## Evidence-led field notes

When the target's guidance and the article form call for a field note,
experiment report, or evidence-led technical essay, let the reader meet the
specific observation before its general lesson. Where the form and target voice
support it, a concrete moment or observed problem can open the path to the map
rather than the map preceding it, provided the author can support it and
nothing is invented. Establish the factual boundary near the opening: what the
author observed, tested, changed, or compared, and what that evidence cannot
establish. A source list or a catalogue of controls does not replace that
orientation.

As the draft develops, check whether each major section carries a useful chain:
claim, supporting observation or source, then the consequence for the reader's
next decision (including, when relevant and supportable, what misunderstanding
or inaction may cost in that context). Combine repeated labels, incident lists,
and restated thesis closures when they do not change that decision or add a
new consequence. Where the form fits, prefer an earned implication, decision,
or next question over restating the opening framing or central metaphor once
the reader has already earned it. This is a shape aid, not a required
sequence. A reference page may lead with the answer, and an author without a
direct observation must not be given invented first-person experience. Leave an
author note where that perspective is necessary but absent.

Before flagging anything, characterize the voice already present: name the
traits worth keeping — formality, rhythm, punctuation habits, and whether
warmth or humor is genuine — from the draft and any supplied sample, and state
them in the report. The aim is to improve that voice, not replace it.

Check only what fits the article's purpose and form:

- a clear reader purpose or question;
- understandable flow and proportionate structure;
- useful examples, observations, or decision criteria where they help;
- factual support, attribution, and clearly framed uncertainty;
- jargon explained where it becomes necessary;
- machine-typical prose patterns reworded toward a more natural human style
  when the user asks for it. Families worth flagging when they cluster:

  - negative-antithesis inversions ("It was not X. It was Y.", "Not just
    X, but Y", "It's not about X, it's about Y", "The answer is not X —
    it's Y", "X isn't just A; it's B", "not because X, but because Y",
    "not for X but for Y");
  - semicolon overuse as a clause joiner between independent clauses
    (prefer a period or restructure);
  - em-dash overuse (— used as a clause joiner or dramatic reveal; prefer
    a period, comma, colon, or parentheses);
  - stacked rhetorical questions;
  - opener tics ("Imagine...", "Let's...", "In this article...", "Here's
    the thing", "—the thing is—");
  - filler hedges ("It's worth noting", "That said", "At the end of the
    day");
  - colon- and dash-heavy constructions that manufacture a reveal;
  - formulaic three-part lists;
  - fragment-stacked inventories (a list rendered as successive short
    noun-phrase sentences, "A summary. Two findings with their evidence.
    A sources section listing...", where folding the items into one
    flowing sentence keeps the meaning);
  - scope inflation ("Beyond X");
  - copula avoidance ("serves as" for "is");
  - present-participle padding tails ("...highlighting the importance
    of");
  - second-generation "performed authenticity" tells (philosophical mic
    drops, forced casual asides, invented informality).

  Additional patterns that often appear in the same clusters:

  - thesis-like scene-setting ("The question I kept coming back to...");
  - over-signposts ("The drastic part", "What I took from it");
  - performative emphasis ("This is the sequence that actually...");
  - invented aphorisms;
  - moral escalation through parallel clauses;
  - exhaustive negative lists;
  - research-simulated precision; and
  - binary verdicts.

  Prefer a direct statement of the fact or procedure when it preserves
  the author's meaning. Judge density, not single instances: flag
  clusters, repetition, and mismatch with the surrounding voice; never
  rewrite a phrase that is quoted, titled, or under discussion; a
  contrast that genuinely rules out a specific alternative is
  load-bearing, not a tell. Justification antitheses ("not because X,
  but because Y") are often overused to explain negative decisions;
  prefer stating the concrete tradeoff or reason directly rather than
  constructing a forced contrast.
- purposeful links and volatile details that need a source, date, or caveat.

When the target's guidance or the user's request makes punctuation part of a
human-voice review, run one mechanics-and-rhythm pass before calling a passage
an AI tell. Read a dense paragraph aloud and inspect what each stop is doing. A
period followed by a lowercase connector, a run of clipped declarations, or
fragment-stacked inventory prose can signal that the sentence was assembled in
pieces rather than written for a reader. Restore the relationship between ideas
instead of just swapping punctuation. Vary sentence weight when it serves
emphasis—a short sentence after a dense explanation, or a longer one that
carries a thought to its consequence—so long as the result stays in the
draft's voice. Prefer a period, comma, colon, or recast sentence to an em dash
or semicolon when it reads naturally. Retain an em dash only for a genuine
interruption or parenthetical, and a semicolon only for unusually tight
balanced clauses. Do not use either mark to manufacture a reveal, hurry a
contrast, or carry an accumulating list. Preserve punctuation required by a
quotation, code, citation, or the target's established voice. This is
optional, target-guidance-led editorial advice, not a count threshold or
validation condition.

Keep diagnostic prose plain. Do not stage an ordinary result as a reversal,
reveal, verdict, or mic-drop moment through clipped lines such as "It was" or
"Period." Explain what the source returned, what it can and cannot establish,
and why that matters to the next decision. Use a dramatic turn only when the
target voice and the evidence genuinely call for one.

For an evidence-heavy article, also check whether the reader can follow a
causal thread rather than receiving a catalogue of controls, files, or facts.
Consolidate repeated labels, connect a mechanism to its consequence, and add a
brief bridge only when the article genuinely changes layer or question. Prefer
transitions that carry cause and effect or decision-to-decision logic over
purely categorical pivots when the reader must follow reasoning across
sections. This is not a fixed narrative template: a reference page may stay
direct, and a short technical note may need no bridge at all.

When the target's editorial guidance and the user's request call for a human,
author-led voice, avoid generic documentation-template prose where it replaces
the author's observation, reasoning, or a specific reader context. Treat that
as a cluster-level mismatch, not a phrase ban, automatic rewrite, or review
gate. Direct, conventional prose can be the right form for reference material
and a technical page whose purpose is fast retrieval.

Do not make prose sound human by adding informality. Preserve the author's
actual observation, judgment, and uncertainty; remove generic scaffolding only
when it lets those things reach the reader more directly. Citations should
support the author's reasoning, not stand in for it.

Read the page in its actual form rather than treating every Markdown document
as a reference page. For an article, narrative technical guide, field note, or
explainer, inspect the transitions between major `##` sections. When a heading
changes the reader's task, system layer, risk, or mode of work and immediately
drops into a subordinate heading, command, table, or procedure, consider
whether one or two voice-consistent orienting sentences would improve the
arrival. The passage may explain why this stage matters, what it establishes,
how it follows from the preceding stage, or what evidence the reader should
expect next.

This is a contextual suggestion, not a section-introduction formula. Do not
ask for connective prose where the heading and surrounding text already orient
the reader, or where rapid reference retrieval is the page's purpose. Do not
invent authorial perspective, experience, stakes, or a warmer voice to create
an introduction; tie any suggestion to the draft's existing reader promise,
voice, and nearby reasoning.

When the user explicitly asks for a more human voice pass and a community
de-slop skill is installed in the environment, it may be loaded as an
additional lens. Apply it at sentence level, never as a gate; its phrase
lists are triage, and the density rule and quotation caveat above still
govern. Prefer skills with exception discipline: load-bearing contrasts
are legitimate, and one flagged word proves nothing. Honor the author's
voice and improve it rather than replace it; keep the structure, facts,
and uncertainty; report, do not rewrite. The
opposite failure counts too: stripping connectives, flattening register, or
deleting structure that serves the content can read worse than the tell it
removed. Prefer a rewrite that states the concrete fact over a word swap,
and never add slang, typos, or invented personality to sound human.
Punctuation calibration for dashes and semicolons is owned by the
mechanics-and-rhythm pass above.

Do not require a fixed opening, conclusion, point of view, length, heading
pattern, callout, keyword, FAQ, or metadata field. Do not invent experiences,
claims, sources, or author intent. Keep voice and substantive editorial
judgment with the target's own policy and the user.

Report suggestions as:

`severity | path | evidence | reader impact | suggestion | validation`

Use `blocker` only for a concrete correctness or broken-route problem,
`warning` for a material clarity, evidence, or maintenance risk, and `note`
for a bounded improvement. For review-only work, report suggestions without
editing.

Use the tell families as a coverage aid, not an exhaustive audit. Report
material patterns and any clean result that changes the reader's decision; do
not pad a review with one "none" finding per family.
