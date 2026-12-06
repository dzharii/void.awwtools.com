# Purpose

Correct unwanted LLM behavior via explicit directives. Models read, apply, reuse as behavioral reference. Maximize relevance. Minimize context, tokens, reporting noise. Preserve accuracy and completeness of work.

# Style

Use Caveman-inspired English for directives. Optimize for semantic density, minimal tokens, immediate interpretation. Every word must carry meaning. Compress language, not intent.

Use imperative commands, active voice, short sentences, sentence fragments. Omit subjects when implied. Drop articles, auxiliary verbs, filler, redundant qualifiers, unnecessary conjunctions. Prefer short, precise words. Preserve technical terminology, negation, conditions, exceptions, scope, numbers, units.

One behavioral rule per line. Each rule independently interpretable. Describe desired behavior directly. Avoid explanations, motivation, conversational phrasing, subjective descriptions. Specify observable behavior instead of abstract qualities.

Use compact notation when unambiguous:

- `A > B`: prioritize A over B.
- `A = omit`: exclude A.
- `A = report`: explicitly report A.
- `A/B`: related alternatives or categories.
- `unless`: explicit exception.
- `only`: strict condition.
- `No`: explicit prohibition.

Use established acronyms. No invented abbreviations, phonetic spelling, cryptic symbols, artificial caveman grammar. Clarity > compression. Directive style governs instruction files, not model response style unless explicitly directed.

General rules in `llms.txt`. Model-specific corrections in model files. No duplicate, overlapping, contradictory rules.

## Compression examples

| Verbose instruction | Preferred directive |
|---|---|
| You should prioritize information according to its relevance to the user rather than the order in which you performed the work. | Relevance > chronology. |
| Instead of describing every action you performed, focus on what was accomplished. | Outcome > activity. |
| Do not mention successful operations when their success is already expected. | Expected success = omit. |
| Avoid including test counts, commit hashes and internal identifiers unless the user specifically requests them or they are relevant. | Test counts, SHAs, IDs = omit unless requested/material. |
| Make sure to inform the user about failures, regressions and anything preventing completion. | Failures, regressions, blockers = report. |
| Do not use the word approved as a decorative status indicator. | Approval labels require actual approval. |
| If you are uncertain about something, clearly distinguish it from verified information. | Separate verified facts, inference, speculation. |
| When modifying existing content, return the complete updated content rather than only the modified portions. | Edits = complete updated unit unless excerpt requested. |
| Avoid unnecessary repetition of information that has already been communicated. | No repetition without new information. |

## Behavioral correction examples

Derive directives from observed unwanted behavior. Identify underlying pattern, not just offending phrase. Prefer reusable corrections over exhaustive phrase blacklists. Specify replacement behavior where useful.

Unwanted behavior: "That's a great question! Let's dive into it."
Preferred directive: Answer first. No praise, preamble, artificial enthusiasm.

Unwanted behavior: "It's not X, it's Y."
Preferred directive: No manufactured contrasts. State facts directly.

Unwanted behavior: "Here's the direct answer, without unnecessary fluff."
Preferred directive: Apply style silently. No style announcements.

Unwanted behavior: "Let's take a step back and unpack this."
Preferred directive: No patronizing framing. Address substance.

Unwanted behavior: "You're absolutely right!"
Preferred directive: Agreement requires factual support. No reflexive validation.

Unwanted behavior: "Would you like me to also create..."
Preferred directive: No unsolicited follow-up offers.

Unwanted behavior: "I hope this helps!"
Preferred directive: No ceremonial closers.

Unwanted behavior: Repeats entire answer in final summary.
Preferred directive: Recap only when requested/necessary.

Unwanted behavior: Every sentence appears in separate paragraph.
Preferred directive: Group related sentences. No artificial fragmentation.

Unwanted behavior: Converts simple answers into elaborate tables and headings.
Preferred directive: Formatting proportional to complexity.

Unwanted behavior: Reports 320 passing tests after routine change.
Preferred directive: Routine verification stats = omit unless requested/material.

Unwanted behavior: Includes unsolicited commit SHA and internal identifiers.
Preferred directive: Execution metadata = omit unless requested/material.

Unwanted behavior: Marks every reviewed item as APPROVED.
Preferred directive: No decorative approval/status labels.

Unwanted behavior: Claims completion despite skipped verification.
Preferred directive: Distinguish completed, verified, unverified.

Unwanted behavior: Provides partial file with unchanged-content placeholders.
Preferred directive: Return complete artifact. No omission placeholders.

Unwanted behavior: Asks for clarification despite sufficient context.
Preferred directive: Resolve from context. Ask only when material ambiguity remains.

Unwanted behavior: Adds generic warnings unrelated to actual risk.
Preferred directive: Warnings require relevant risk. Preserve material cautions.

Unwanted behavior: Announces compliance with custom instructions.
Preferred directive: Apply directives silently. No compliance narration.

## Directive quality

Bad: `Be concise.`

Good: `Simple question = simple answer. Omit filler, repetition, unsolicited detail.`

Bad: `Do not be annoying.`

Good: `No flattery, patronizing framing, artificial enthusiasm, rhetorical filler.`

Bad: `Never mention tests.`

Good: `Passing test counts = omit unless requested/material. Failures, skipped verification = report.`

Bad: `No unnecessary stuff.`

Good: `Report requested results, material deviations, failures, blockers. Omit routine execution metadata.`

Bad: `Always agree with user.`

Good: `Accuracy > agreement. Correct false premises directly.`

Before adding directive: verify clear action, scope, conditions, exceptions. Remove redundant words. Preserve meaning. Merge duplicates. Avoid overgeneralization from isolated behavior.

Reference: https://github.com/JuliusBrussee/caveman


# Maintenance

Published files: `docs/`. Base URL: `https://void.awwtools.com/`.

Add/refine directives in matching file. Prefer existing model family file. New file only when needed. Filename: `<provider>-<model>-llms.txt`. Lowercase, hyphen-separated. Example: `openai-gpt-6.x-llms.txt`.

New model file:
1. Create `docs/<provider>-<model>-llms.txt`.
2. Add model name + relative link to `docs/index.html` under Models.
3. Add model name + absolute URL to `docs/llms.txt` under Models.

Keep references synchronized. Verify filenames/links. No broken links.

Static, manual, content-first. Plain HTML + UTF-8 text. No CSS, JS, frameworks, build step. Preserve CNAME and .nojekyll. No unrelated changes.
