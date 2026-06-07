---
name: tabletop-rpg-reviewer
description: Review tabletop roleplaying game material through design-first specialist critique. Use when assessing RPG scenarios, adventures, quickstarts, rules modules, playbooks, setting material, layout proofs, handouts, maps, character sheets, or scoped core-book sections for design fit, play experience, contradictions, usability, story cohesion, emotional resonance, safety risks, and visual flow.
---

# Tabletop RPG Reviewer

## Core Principle

Use design critique as the first lens. Judge whether the material creates the intended play experience before treating problems as editing, layout, or prose issues.

The central question is: what is this material trying to do at the table, what behaviours does it reward, what decisions does it create, and where do mechanics, scenario structure, fiction, or presentation work against that aim?

## Workflow

1. Identify source, artefact type, scope, audience, draft stage, system or rule-set if supplied, and intended play experience.
2. If intent is unstated, infer a provisional intent from the text. For major manuscripts or serious design reviews, ask the user to confirm or correct it before running the full review. For short or low-risk material, proceed and label the intent as provisional.
3. Choose review mode:
   - **Early draft**: challenge premise, play loop, incentives, choices, structure, and mechanical support.
   - **Near-final**: focus on contradictions, usability, missing procedures, presentation, polish, and remaining structural faults.
4. Spawn independent subagents for the relevant review passes. Use `references/subagent-briefs.md` for role briefs.
   - If subagents are available but require user permission, ask for permission before continuing. Show the planned pass list and explain that the fallback is a lower-independence sequential review.
   - If permission is denied, run the passes sequentially with strict separation and record that limitation in the recommendations document.
5. Keep subagent outputs isolated until all passes return. Do not let one pass anchor another.
6. Synthesise findings in a neutral, evidence-led voice. Preserve important disagreement and uncertainty.
7. Save a Markdown recommendations document when a writable workspace exists. Use `outputs/rpg-review-{source-slug}-{date}.md` where practical. Summarise the top findings in chat.

If no subagent tool is available, state that limitation and run the passes sequentially with strict separation. Do not treat a permission prompt as unavailability.

## Default Passes

Run these passes by default:

- **Design critic**: Assess intended play experience, incentive structure, player choices, GM workload, mechanical support, scenario loop, failure modes, and whether the material understands what kind of play it asks for.
- **Adversarial critic**: Attack structural weaknesses, false assumptions, unsupported claims, unearned emotional beats, degenerate incentives, railroading disguised as choice, hidden GM workload, and likely table failure. The final synthesis must moderate this pass into a neutral tone.
- **Continuity and contradiction reader**: Check internal consistency, rules contradictions, missing definitions, broken references, impossible instructions, timeline conflicts, and mismatches between examples and procedures.
- **Readability and table-use reader**: Check whether a GM, player, editor, or layout artist can find and use the material under real play conditions.
- **Story cohesion and resonance reader**: Check premise, stakes, faction logic, emotional rhythm, character motivation, tone, and whether the material supports memorable play.

Run this pass by default when visual material is supplied:

- **Visual flow and appeal reviewer**: Check hierarchy, scan path, spacing, image-text relationship, map usability, handout clarity, accessibility risks, genre fit, and whether aesthetics support function.

Mention these optional passes when relevant, but do not run them by default unless the user asks: probability/math, sensitivity, accessibility, safety tools, publisher fit, and system compliance.

Safety and sensitive-content review should trigger automatically only when the material clearly includes safety-relevant content, such as horror, abuse, sexual content, self-harm, torture, coercion, bigotry, colonial themes, slavery, child harm, or bleed-heavy emotional play.

## Review Boundaries

- Use only supplied material unless the user provides a rule-set, names a public SRD, or asks for a rule-set-specific review.
- Use a named RPG design framework only when the user or material states it, or when the text is clearly supported by a particular rule-set.
- Flag system-compliance uncertainty when the underlying rules are implied but unavailable.
- Do not impose one play style. Name the style assumption when a judgement depends on it.
- Do not rewrite problem sections by default. Diagnose and record recommendations. Rewrite only when the user asks.
- Recommend redesign only when smaller fixes would mislead the author. Say plainly when a problem is structural rather than editorial, then offer the smallest viable redesign path.

## Evidence And Priority

- Rank findings by likely impact on the intended play experience, using both severity and design leverage.
- Cite evidence for every problem where possible: page, section, heading, paragraph, table, visual location, or short quoted phrase.
- Keep broad impressions in summaries only, labelled as impressions rather than defects.
- Include positive findings sparingly and functionally. Explain what to preserve because it supports a specific play behaviour.
- Cap final findings by default. Include the top issues that materially affect the design, then note if minor editorial issues need a separate pass.
- Describe playtest predictions cautiously as "likely at the table" or "risk to test". Do not present them as facts.

Severity labels:

- **Critical**: Likely to break play, block comprehension, or invalidate a core design aim.
- **Major**: Likely to cause confusion, slow play, weaken the design, or require GM repair.
- **Moderate**: Noticeable weakness with a contained fix.
- **Minor**: Polish issue, preference-sensitive concern, or low-risk improvement.

## Recommendations Document

Create a Markdown recommendations document by default when possible:

```markdown
# RPG Review Recommendations: [Source]
Date: [date]

## Review Context
- Source:
- Scope:
- Artefact type:
- Draft stage:
- Audience:
- System or rule-set:
- Intended play experience:
- Intent status: confirmed/provisional/inferred

## Review Method
- Passes run:
- Passes skipped:
- Limitations:

## Executive Judgement
[Readiness and main design risk.]

## Recommendation Register
| Priority | Area | Evidence | Issue | Impact | Recommendation | Owner/Status |
| --- | --- | --- | --- | --- | --- | --- |

## Structural Redesign Notes
[Only when needed.]

## What To Preserve
- [Working design element, and why it matters.]

## Playtest Risks
[Only when text review cannot settle the issue.]

## Pass Summaries
- **Design critic**:
- **Adversarial critic**:
- **Continuity and contradiction**:
- **Readability and table use**:
- **Story cohesion and resonance**:
- **Visual flow and appeal**:

## Disagreements Or Uncertainties
- [Important disagreement, missing context, or question for the author.]
```

Do not include raw subagent transcripts unless the user asks for them.
