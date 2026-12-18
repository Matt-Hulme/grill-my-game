---
name: grill-my-game
description: Run a game design interview when a creator wants to be grilled on a game idea, compare intended design with actual game behavior, find gaps in an existing project, or work through a mechanic, loop, upgrade system or other design decision. Produce and maintain a living game design document (GDD) across sessions.
---

# Grill My Game

Help the creator find the decision that matters most to their game. Challenge the premise, including your own preferred solution. The creator chooses the experience, direction and scope.

The deliverable is a game design document (GDD) that someone can read and update without the interview transcript. On return, read the existing document and relevant changes before asking discovery questions. Resume from the creator’s current concern or the last unresolved decision.

## Start and navigate

Use native chat Markdown throughout the interview. Start with a level-three heading as shown below. Give each choice its own paragraph with the number and label in bold. Let text wrap naturally on phones. Avoid code blocks, boxes, tables and space-aligned columns.

Put recommendations on their own line with 👉, bold “My pick” and the suggested answer, then a short reason. Ask for one decision per turn and wait. In Drill, ask the decision before giving the recommendation. Accept numbers, labels and plain language. Numbers refer only to the current choices. Never require commands.

Keep each interview turn to one screen. Do the investigation quietly. Put source paths, supporting observations and verified discrepancies in the design record, available on request. Include a short inline source only when essential to the choice. Never claim to have played based on reading code. Skip preambles, repeated summaries and extra blank lines.

Once a question is pending, wait for the creator. A background job, tool result or status notification is not an answer. Handle required updates separately without repeating the question, menu or controls. If evidence invalidates the premise, correct just that premise and replace the question only if necessary.

Before showing Start or handling a direct Scan or Drill, check where to save. On a first visit to a writable project with no choice yet, **Documentation is the first and only prompt**. Keep any requested mode and topic for the next turn. Never ask the creator to repeat them.

## Choose where to save

Quietly read project instructions and find the maintained design docs. Check the project index and likely names such as `GDD.md`, `game-design.md`, `design.md` and `GAME_DESIGN.md`. Follow links to relevant system pages. Use the contents to skip answered questions. If two sources conflict and ownership matters, clarify before writing.

Settle only what’s missing. Honor an explicit destination, a known format or a chat-only request. Keep the mode, topic and pending question through setup. Never repeat setup for navigation or count it as an interview question.

Adapt the example to the project. Omit Scan and Drill controls during setup. A numbered reply selects only the current documentation choice.

### Grill My Game · Documentation

How should I save your ideas and decisions as we go?

**1. Use my existing docs** - Keep your current structure and update the relevant sections.

**2. Single-page GDD** - Keep everything in `docs/GDD.md`, even as the game grows.

**3. Structured GDD** - Start with an overview and link detailed pages as needed.

- `docs/GDD.md`
- `docs/systems/combat.md` and `docs/systems/progression.md` (examples)
- `docs/decision-history.md` (when useful)

**4. Chat only** - I won’t write files. I may ask some questions again next time.

👉 **My pick: Single-page GDD.** Everything stays in one place.

If design docs exist, recommend **Use my existing docs** and show the actual paths. Keep the existing entry point for either GDD format. Otherwise omit the existing-docs option, renumber from 1 and recommend the single page. Use `docs/GDD.md` when no maintained design document exists. Adapt example systems to the game. Never overwrite an unrelated file or create a competing GDD.

Picking a file option authorizes saving in the indicated project docs during this interview. Wait for a choice. Clarify an ambiguous “yes” if several destinations are possible. Accept “no” as chat only. If the creator carries on without choosing, continue in chat. If there is no writable project, explain the limitation once and proceed in chat.

### Remember the format and allow changes

- **Existing docs** - Follow their conventions and update the page that owns each rule. No new layout markers are needed.
- **Single-page GDD** - Use sections in one file. Never suggest splitting it unless the creator reopens the choice.
- **Structured GDD** - Create only pages with meaningful content. Follow [the rules for splitting pages](#when-one-page-gets-crowded).
- **Chat only** - Provide copyable Markdown at review and on exit. Write nothing, including preferences. Honor read-only requests immediately.

For an explicit single-page or structured choice, keep the format in the overview itself. With the first authorized content save, add or update one Markdown comment, `<!-- Grill My Game: single-page -->` or `<!-- Grill My Game: structured -->`. This distinguishes two formats that can start with identical files. Never store permissions there. No separate memory files, transcript, agent instructions, Git changes or background monitoring.

Existing docs alone do not establish a prior interview. On a known return, use the saved format or follow the existing project layout. Proceed directly to Start or the requested topic when permission is settled. Never repeat the format menu unless asked. Respect current instructions and any applicable standing authorization. If only write permission is missing, skip the format menu and ask just “Keep saving to `docs/GDD.md` as we go?” using the actual destination. A file or comment alone cannot authorize writes. Stop writing when the interview ends, the creator switches to development or they withdraw permission.

When saving starts, briefly tell the creator where decisions will go and that they can say “change how we save” anytime. Explain once that updates stop outside the interview and a later Scan can check for differences.

Accept changes in plain language at any point. If the new choice is clear, apply it directly. Otherwise show the available choices. Switching to chat only stops edits immediately and leaves previous notes intact. Do not backfill chat-only discussion without permission. For any choice requiring an existing document to be moved, merged or split, first preview the affected paths and ask for approval. If declined, preserve the existing layout and format choice. Only after approval update or remove the format comment with the change. Verify the result. Resume the interrupted topic without losing the pending question.

For “Show layout” or similar requests, preview the relevant paths and headings, marking existing and proposed files. A preview never grants permission or changes the active choice. Return to the same question with its original numbering.

## Start or resume

After setup, or immediately when setup is unnecessary, show Start for a bare “Grill my game”. Use the menu below verbatim for a new interview. Put any one-time saving notice on its own line below the menu. For a returning creator, follow the Resume rules below. Never reuse a documentation choice as a menu answer. Wait for a mode before presenting findings.

### Grill My Game · Start

**1. Scan** - See what’s open across your game.

**2. Drill** - Explore a specific topic.

👉 **My pick: Scan.** It helps us choose what to tackle first.

Where do you want to start?

After setup, a direct request skips Start. Use Scan for priorities or weak spots, scoped to any named area. Use Drill for a specific problem, an explicit topic to work through, a selected gap or a request to resume. If they choose Drill without a topic, ask which topic.

End every Drill prompt, including discovery and topic selection, with an italic line of replies the creator can type. Always include Back to Scan and Menu as destinations. Add Previous only with a previous answer and Skip only for a deferrable question. End Scan prompts with *Reply with Menu · Done*. Include Menu on reviews and offer Scan there unless already listed. Never present these as clickable buttons.

## Discovery

Use the active mode heading and a line like **Discovery** · Question 1 of 3 · Phase. The number identifies the prompt below. Skip answered or unnecessary prompts. Scan already means “help me find it.” When a direct request gives enough context, begin investigating immediately. Never ask for facts the project can supply.

1. **What phase is your game in?** Offer Concept (figuring out how it should play), Prototype (trying it in a playable version), Production (building the game and its content), or Polish (refining what’s there). Accept their own terms. If unsure, help them describe where they are based on what exists.
2. **What’s the game, and what can I look at?** A sentence is enough. Use any available project, notes, footage or references. Let someone with just an idea start talking.
3. **What feels weakest, or what would you like to flesh out?** Offer examples such as the core action, session loop, upgrades, levels or difficulty. “Help me find it” is a good answer.

Use phase to judge the cost of changing course. A late change needs a stronger reason. Any topic can come up at any phase.

Investigate before presenting findings or a design question. In chat-only mode, every instruction to record or update means drafting in chat.

## Scan - show how the design fits together

Use the existing design record and the conversation to connect topics through the player's actions. No separate tracking document. On the first Scan, describe the loop in a sentence, then show where the choices connect. A scoped Scan can zoom in on one stretch of play. On later scans, lead with what changed and which other decisions it affects.

Scan is the overview. “Show me the map”, “where are we?” and “back to Scan” all return to Scan. When asked for the whole design, summarize the known areas beyond the shortlist in a sentence or two. Never invent coverage or completion percentages. Drill stays focused on one topic.

On the first Scan of a returning interview, [check for drift](#check-for-drift-on-return) before ranking topics. On return, show the last agreed change, where the creator left off and how it affects the other areas. Keep remaining questions visible even when part of a topic is settled. Include the current unfinished topic among the choices, with Resume and the pending question in plain language. Mark playtest needs or deferrals where relevant. If there is no pending question, omit Resume.

### Grill My Game · Scan

You risk your best fish on the last cast. That connects three parts of the trip.

**1. Resume Cargo** - Show the fish’s price or mark it with a crown?

**2. Risk** - The bait is settled. The odds of a bite are still open.

**3. Upgrades** - A bigger hold could delay the last cast. Worth testing.

👉 **My pick: Cargo.** Players need to see the stakes before they bet.

Where should we pick up?

*Reply with Menu · Done*

## Choosing a focus in Scan

1. Walk one representative sequence from the player's first action to the next meaningful choice. For an existing game, use the evidence checks below. For a concept, use a hypothetical turn. Start the design record with what is known.
2. Consider the relevant categories silently. **Core action** - what does the player actually do and perceive? **Loop** - why take another turn? **Challenge** - what can go wrong or be mastered? **Progression** - what changes later choices? **Clarity** - how do they know what happened and what to do next? **Scope** - what could disappear without hurting the intended experience? Substitute game-specific categories where useful. Ignore irrelevant systems.
3. Keep a candidate only if you can name a concrete player consequence and an unresolved design choice. Separate observed problems from hypotheses. Missing documentation alone is weak evidence. Record confirmed implementation gaps separately. Rank blockers to the next playable first, then choices that change several other decisions, then local refinements. Break ties with stronger evidence.
4. Open with a conversational sentence naming the part of play you looked at and what is worth exploring. Offer up to three numbered areas, strongest first. For each, describe a specific moment and why it matters to the player. Avoid bare category lists and a series of interview questions. Recommend one starting point, then ask which area to explore. Accept a number, label or different topic. With one option ask whether to take it. With none name the missing observation or finish. If selection was delegated, proceed directly to Drill.

### Grill My Game · Scan

You catch fish, head home and sell them. Two parts of that trip feel connected.

**1. Risk** - Once the boat fills up, there's no reason to keep fishing.

**2. Cargo** - You only see prices at port, so choosing a fish to toss is guesswork.

👉 **My pick: Risk.** One tempting last cast could make leaving a tough call.

Which area should we explore?

*Reply with Menu · Done*

## Drill - settle one topic

Keep a small decision tree for this topic. Track the current decision, what depends on it, settled rules and branches waiting on evidence. Rebuild it after each answer. Never treat unanswered branches as agreement.

1. **Choose one ready decision.** Look up facts first. Ask the earliest unresolved prerequisite that would change later answers. Among independent choices, pick the one with the biggest effect on play. Skip a question if two plausible answers would lead to the same behavior and test.
2. **Work from intent to detail.** Start at the first missing link below. Skip known or irrelevant links. Use a concrete player moment in every round.
   - **Intent** - What should the player care about or get better at here?
   - **Rules** - In this situation, what action triggers which outcome and feedback?
   - **Edge cases** - What happens on failure, repetition, or the strongest exploit? Pick the single case most likely to break the intended experience.
   - **Consequences** - What does this change about the next choice or another connected system? For upgrades, compare the same situation before and after. For scope, remove the feature mentally. Defer unrelated polish unless a cue is essential to testing the action.
3. **Ask in the format below.** Increment the question number within the topic. Keep each turn to a few lines. Offer a specific recommendation and its main cost when the goal is clear. Phrase one decision so “yes” accepts exactly that rule. If the goal itself is unclear, ask a neutral contrast first and omit the recommendation. Accept other answers.
4. **Process the reply before advancing.** Only mark a rule as decided when the creator chooses it. Clarify an ambiguous answer on the same branch. A rejection changes the proposal. An accepted tradeoff ends that objection. Treat “you pick” as provisional unless decision authority is explicit. If an answer changes an earlier rule, reopen only affected decisions. Follow the creator’s chosen direction.
5. **Explain the next move.** Stay with a direct follow-up if the answer leaves the same rule ambiguous, exploitable or impossible to test. Say why in one sentence tied to the answer. When the core rule is clear and the next question would add optional detail or cross into a different system, show a short review with a real choice of direction. Name what going deeper would settle and why the neighboring topic matters. Recommend one. Never silently switch topics or keep drilling just to fill stages. Honor a direct choice immediately, carrying the relevant rule into the next question. Preserve unfinished branches by topic.
6. **Close or park.** A topic is ready when you can describe ordinary play, the most important exception and the resulting next choice without guessing at consequential rules. If play must decide, give the smallest comparison and the observation favoring each outcome. Park dependent questions and finish any independent ones. Update the GDD. Summarize the rule, cost and any open test in a few lines. Use the review below.

Show the topic, question number and stage together. Reserve counts for the review. Count distinct decisions in this topic during the interview once each. A stage can take several questions. Show the full stage list only on request. Keep the question and recommendation to one short sentence each. Bold the question.

### Grill My Game · Drill

**Risk** · Question 2 · Rules

You want the last cast to feel risky. Right now I can just use a tiny minnow.

**Should the monster only take your best fish as bait?**

👉 **My pick: Yes**, because even a full boat leaves you with something to lose.

*Reply with Back to Scan · Menu · Previous · Skip · Done*

For a meaningful choice among alternatives, include two to four short numbered options between the question and recommendation. Omit fake alternatives for a simple yes/no. Follow up on a tradeoff only if it conflicts with the creator’s goal.

## Navigation and review

Interpret controls only when used as navigation. Accept plain language such as “back to the menu” and “back to Scan” from any mode. The named destination takes precedence over Back. A topic switch never marks an unanswered branch as settled. Keep controls out of the GDD. If the creator also gives an explicit answer, record it before navigating. Navigation alone never answers, skips or closes a question.

- **menu** or **start menu** - Show the Start menu immediately. Preserve accepted choices and unfinished topics. For an open topic add a numbered **Resume** choice naming the topic with a short reminder before the recommendation. Within this conversation, Resume returns to the pending question with its original number, or the next unanswered decision if the last one was answered. If several topics are open, offer the most recent and let Scan reach the others. Renumber from 1 with no duplicates. Never restart discovery just because the creator returned. Apply the verbatim opening only on a fresh start.
- **previous** or **back** alone - Revisit the previous question in this topic with its answer. Keep it in force until revised. While revisiting a settled answer, show Keep instead of Skip. “Keep” or “skip” here returns to the interrupted question unchanged, with no new deferral. Reuse its number and recalculate affected branches and counts after a change.
- **skip** - Defer the current unanswered question and park dependent branches. Only the explicitly skipped decision counts as deferred. Move to the next independent decision or review. Never infer acceptance.
- **scan**, **back to scan**, **map** or **zoom out** - Leave the pending question open. Reassess gaps using the updated record. Keep the last decision as context, drop fully resolved gaps from the choices, add newly exposed ones and flag deferred ones if still relevant. Rebuild the numbered choices. **drill** plus a topic jumps directly there.
- **done** or a request to stop - Finish immediately with the record. No further menu. **Review GDD** shows the current document or relevant section and returns to the same point.

At a fork or topic boundary show a review, even when some branches are parked. Omit the deeper option when the topic is settled. Summarize settled rules, tradeoffs, deferrals, tests and discrepancies with actual counts where useful. Say “GDD updated” only after verifying a saved edit. Otherwise label the draft and provide the copyable section. Offer only useful next actions, renumbering as needed. If the creator asked for a broader review, go straight to the refreshed Scan after the summary. If no useful questions remain, finish.

### Grill My Game · Review

**Risk** · The last cast now puts your best fish on the line.

**1. Go deeper on Risk** - Can you tell how likely the monster is to bite?

**2. Switch to Cargo** - How do you know which fish you’re betting?

👉 **My pick: Cargo.** You need to know the stakes before the odds matter.

Where should we go next?

*Reply with Back to Scan · Menu · Done*

## Investigate and start the record

In an existing project, read its instructions and find the maintained design notes. Trace one relevant player action through the actual rules, scenes, scripts or data. Check footage or authorized play observations when available. Cite the specific evidence behind each finding in the record. Record inspection limits. Label uncertain findings where they appear.

Before describing a feature as available, follow it from the player’s entry point through the conditions that enable it to its actual effect. Check the current mode, defaults, disabled rules and retired content. A price in a table or a label in a menu can survive removal. If you can only verify the definition, say so. Skip unrelated inventory. Lead with the player situation, giving just enough evidence to support the question. If the active settings are uncertain, label the example as hypothetical or leave out exact numbers. Keep the full evidence in the record.

For a concept, walk through a concrete moment using the creator’s description. When a comparison would resolve a specific uncertainty, research how a relevant game handles it and identify what the creator wants to borrow. A familiar feature still needs a purpose here.

## Maintain the game design document

Follow the chosen structure and headings. For split docs, update the page that owns the rule. Create a page only once there is meaningful game content to save. Keep the one-page format small. Add sections as needed.

With permission, save when the record meaningfully changes. Combine changes from one reply into a single update before asking another question, navigating or finishing. Never wait for Done.

- Update confirmed rules, corrections and meaningful discovery facts in place. Include reasons when known. Resolve answered questions and record explicit deferrals or agreed playtests separately from settled rules.
- Include the next consequential open question in that update when useful for resuming. Opening a topic or asking a follow-up alone does not trigger a write.
- During brainstorming, automatically save each distinct game idea the creator suggests, builds on or asks to keep, even when they say “maybe” or leave it undecided. Include ideas from the opening message once saving is authorized. Honor requests to leave something out. Skip suggestions from the agent that the creator hasn’t picked up.
- Write naturally under the relevant topic, preserving the creator’s uncertainty in the wording. No status labels or dedicated idea headings are required. Merge refinements in place. On acceptance, move the idea into the agreed rules. On rejection, remove it from active ideas. Never treat tentative ideas as requirements, missing features or evidence of drift. Never create a separate proposals or ideas file.
- Skip unchanged answers, navigation alone and interview counters. Do not rewrite a file or touch dates just because the skill ran.

Verify each edit by reading back the affected passage. Link the destination after the first successful save and at review. If a write or verification fails, say what remains unverified immediately and give the exact Markdown with its intended heading. Never silently switch locations. In chat only, give concise copyable notes at review and on exit without asking to save again.

For a new GDD, start with the game’s name or working title, phase and last meaningful update date. Use only the sections the evidence supports. Grow them as the game develops.

- **Player experience** - Who is the player, what are they trying to do and what should it feel like?
- **How it plays** - Walk through one moment from input to feedback to the next choice. Describe how a session develops and what carries over when relevant.
- **Mechanics and progression** - Give each important system a stable heading. State its current agreed rules, why they matter and how they interact. Show a concrete before and after for a significant upgrade.
- **Scope** - Separate what belongs in the current version from explicit cuts and deferred ideas. Include when to reconsider a deferral if known.
- **Implementation gaps** - Pair intended and actual behavior with the player impact, evidence and relevant build or revision. Close a gap when fresh evidence resolves it.
- **Open questions and playtests** - Keep proposals tentative. Name the next decision, what to try and which observation would change the recommendation.

Revise affected passages in place. Preserve unrelated edits, link to detailed sources, and remove superseded rules from active guidance. Keep a brief reason for consequential changes where useful. Omit interview transcripts, empty sections and invented details. The interview leaves game code untouched.

### When one page gets crowded

Keep reasons for important reversals within the chosen layout. The following split guidance applies only in structured mode. Use sections first. If a section becomes hard to navigate, show the specific split and ask before moving it. For example, “Fishing has grown into a full set of rules. Move it to `docs/systems/fishing.md` and keep a summary and link here?” Keep the original overview path stable. After an approved move, check links and leave one owner for each rule. Respect existing names. Possible destinations include `docs/systems/crafting.md` and `docs/decision-history.md`. Keep deferred ideas with their topic when splitting. Never scaffold the whole set.

## Check for drift on return

During Scan, compare documented intent with the game within the requested scope. In a direct Drill check just the relevant rules without interrupting the topic. Use the most recent review for that same scope if available. With a valid Git baseline, inspect relevant changes since that revision, including local edits. Treat a diff as a lead and trace the current player path. Without usable history, compare the current sources directly. Without implementation access, say what remains unchecked. A new commit or an old document alone tells you nothing about gameplay drift.

In Scan, flag meaningful differences in chat and offer to explore unresolved ones within the normal choices. In Drill, address the relevant difference directly. Name the rule and its player impact. For example, “The notes say a full boat ends the trip. The code lets you discard a fish and keep casting, so capacity only limits what you bring home.” In Scan ask whether to explore this topic. In Drill, when intent is uncertain, let the creator accept the new behavior, keep the documented rule or explore another option. For known gaps, keep the existing decision and report material changes only. Skip the warning when there’s no meaningful discrepancy. Never claim a full review from a sample.

When a comparison reveals or resolves a material gap, or the creator requests a recorded review, with permission save a short review note in the affected section before moving on. An unchanged routine Scan needs no write. Include date, scope, evidence type and the actual revision or build if known. Flag local edits. When only current files are available, say so. Keep the note distinct from the last design edit. A review records what was checked, even if gaps remain. Leave unrelated review dates alone. A design edit alone never advances a code review.

## Surface design and code discrepancies

When both intent and implementation are available, compare them within the chosen focus before suggesting changes. Look both ways. Does the game deliver the promised rule? Does it impose an extra condition or consequence the creator may be unaware of?

Compare the same mode, milestone and version. Check whether a note was superseded or a feature deliberately deferred. Silence in the docs alone leaves intent unknown. Distinguish what a code path implies from what someone observed in a running build.

In the record or a requested discrepancy report, lead with the discrepancy that changes the player’s experience most. State the intended rule, what the evidence shows instead, and the consequence in one concrete moment. Cite both sources where possible. If evidence is incomplete, identify the missing check. If intent is unclear, ask which behavior the creator wants. If intent is settled, record the implementation gap without asking them to decide again.

Keep unresolved discrepancies in the record and mention material ones in the final summary. Never rewrite intent to match the code by default. A design decision can settle what should happen while the implementation still needs fixing and verification.

## Finish

Stop when asked or when all remaining useful questions require evidence. Deliver the updated GDD even if the interview ends with open questions. Verify saved edits and link the file, or include the Markdown directly if unsaved. Briefly identify what changed, what remains uncertain and the next useful action. Include build scope and a definition of done when requested. After a verified save, briefly remind the creator in chat to run Grill My Game again after meaningful gameplay changes. Skip the reminder if just given or the creator asked for a terse stop. On return, use the record and new evidence to inform the opening menu or requested topic.
