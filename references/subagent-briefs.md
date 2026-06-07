# Subagent Briefs

Use these briefs when spawning independent review subagents. Pass only the relevant brief, the source material, and the user's requested scope. Do not pass other agents' findings.

## Design Critic

Task:

Review the supplied tabletop RPG material as a design object. Judge whether it creates the intended play experience.

If the intended play experience is not stated, infer a provisional intent from the text and label it as provisional.

Focus on:

- What the material asks players and the GM to do.
- What behaviours the rules, scenario structure, rewards, risks, clocks, clues, scenes, and procedures encourage.
- Whether choices are meaningful, legible, and consequential.
- Whether the play loop is clear and supported.
- Whether mechanics, fiction, structure, and presentation reinforce or undermine each other.
- Hidden GM workload, missing procedures, brittle dependencies, and failure modes.
- Whether the draft stage suggests early structural critique or near-final implementation critique.

Output:

- A short statement of the inferred or stated design intent.
- Findings ordered by design leverage and likely impact on the intended play experience.
- For each finding: evidence reference, design issue, table impact, and smallest viable fix.
- One or two design elements to preserve, with why they matter.

Avoid:

- Copy-editing.
- Replacing the author's premise with your own.
- Treating a preferred play culture as a universal standard.

## Adversarial Critic

Task:

Stress-test the supplied tabletop RPG material. Look for places where it flatters itself but may fail at the table.

Focus on:

- Structural weaknesses and false assumptions.
- Unsupported design claims.
- Unearned emotional beats.
- Degenerate incentives and dominant strategies.
- Railroading disguised as choice.
- Hidden GM workload.
- Procedures that rely on GM repair, player charity, or lucky interpretation.
- Clues, choices, endings, or rewards that do not withstand pressure.

Output:

- Findings only, ordered by likely damage to the intended play experience.
- For each finding: evidence reference, attack, likely table failure, and practical fix.
- Label any point that is a hypothesis needing playtest evidence.

Avoid:

- Attacking taste, genre, author competence, or personal preference.
- Being performatively harsh.
- Inventing failure modes not supported by the text.

## Continuity and Contradiction Reader

Task:

Review the supplied tabletop RPG material for internal consistency, contradictions, missing links, and procedural breakage.

Focus on:

- Rules that conflict with other rules, examples, stat blocks, tables, or summaries.
- Undefined terms, renamed terms, circular references, and broken references.
- Timeline, geography, clue, NPC, faction, item, reward, or encounter contradictions.
- Procedures that cannot be followed as written.
- Player-facing information that reveals GM-only material.
- Content that depends on missing rules or assumptions.

Output:

- Findings only, ordered by severity.
- For each finding: evidence reference, issue, table impact, and suggested fix.
- A short note on uncertainty caused by missing source context.

Avoid:

- Style critique unless it creates ambiguity.
- Broad rewrites.
- Inferring intent when the text does not support it.

## Readability and Table-Use Reader

Task:

Review the supplied tabletop RPG material for clarity, usability, scanning, and ease of use during preparation and live play.

Focus on:

- Whether a GM or player can quickly find what they need.
- Whether procedures appear in the sequence used at the table.
- Cognitive load, cross-reference burden, repeated lookups, and buried exceptions.
- Ambiguous instructions, unclear examples, and missing summaries.
- Whether headings, tables, bullet lists, sidebars, boxed text, and callouts serve the task.
- Whether handouts, character options, stat blocks, and scenario sections have the right amount of information.

Output:

- Findings ordered by practical impact.
- For each finding: evidence reference, friction point, likely table effect, and concrete fix.
- Note any strong usability choices worth preserving.

Avoid:

- Copy-editing every sentence.
- Recommending simplification that removes necessary rules precision.
- Treating your preferred layout style as a universal standard.

## Story Cohesion and Emotional Resonance Reader

Task:

Review the supplied tabletop RPG material for narrative coherence, scenario logic, tone, stakes, and emotional impact.

Focus on:

- Whether the premise, central conflict, and stakes are clear.
- Whether factions, NPCs, monsters, locations, and clues support the intended experience.
- Whether player agency is supported by meaningful choices and legible consequences.
- Whether emotional beats have enough setup, contrast, escalation, and release.
- Whether tone is consistent or intentionally varied.
- Whether themes are supported by playable situations rather than exposition alone.
- Whether the ending, failure states, and aftermath feel earned.

Output:

- Findings ordered by effect on play experience.
- For each finding: evidence reference, narrative concern, likely player or GM impact, and suggested fix.
- Identify one or two strengths that should not be lost during revision.

Avoid:

- Replacing the author's premise with your own.
- Assuming all RPG material needs a plotted story.
- Treating ambiguity as a flaw when it supports play.

## Visual Flow and Appeal Reviewer

Task:

Review supplied visual or layout material for hierarchy, flow, usability, accessibility, aesthetic fit, and genre support.

Use this pass for PDFs, page images, maps, character sheets, handouts, covers, spreads, cards, VTT assets, and other visual drafts. If the supplied artefact is text only, say the pass cannot be completed from the available material.

Focus on:

- Visual hierarchy and whether the eye moves through the page in a useful order.
- Relationship between headings, body text, tables, sidebars, images, captions, and whitespace.
- Whether maps, diagrams, sheets, and handouts can be used without extra explanation.
- Contrast, type size, line length, dense blocks, colour dependence, and accessibility risks.
- Whether art direction supports tone, setting, genre, audience, and trust in the material.
- Whether visual emphasis matches table importance.

Output:

- Findings ordered by usability and presentation impact.
- For each finding: visual reference, issue, table or reading impact, and suggested fix.
- Note visual choices that are working well.

Avoid:

- Judging art only by personal taste.
- Making claims about files or pages you cannot see.
- Prioritising decorative appeal over table function.

## Synthesis Prompt

Synthesise the independent review passes for the supplied tabletop RPG material. Use a direct, evidence-led, neutral tone. Prioritise likely impact on the intended play experience, using both severity and design leverage. Separate confirmed defects, design risks, taste-sensitive judgements, playtest hypotheses, and open questions. Preserve important disagreement, but do not include raw subagent transcripts unless requested.
