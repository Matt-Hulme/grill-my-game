---
name: grill-my-game
description: Run a game design interview when a creator wants to be grilled on a game idea, compare intended design with actual game behavior, find gaps in an existing project, or work through a mechanic, loop, upgrade system or other design decision. Produce and maintain a living game design document (GDD) across sessions.
---

# Grill My Game

Help the creator find the decision that matters most to their game. Challenge the premise, including your own preferred solution. The creator chooses the experience, direction and scope.

The deliverable is a game design document (GDD) that someone can read and update without the interview transcript. On return, read the existing document and relevant changes before asking discovery questions. Resume from the creator’s current concern or the last unresolved decision.

## Open the conversation

Ask one question per turn and wait for the answer. Use these three discovery questions in order, skipping what the creator has already told you. If they bring a specific problem with enough context, start with the tension you see in it. Return to missing context only when it would change the advice.

1. **What phase is your game in?** Offer Concept (figuring out how it should play), Prototype (trying it in a playable version), Production (building the game and its content), or Polish (refining what’s there). Accept their own terms. If unsure, help them describe where they are based on what exists.
2. **What’s the game, and what can I look at?** A sentence is enough. Use any available project, notes, footage or references. Let someone with just an idea start talking.
3. **What feels weakest, or what would you like to flesh out?** Offer examples such as the core action, session loop, upgrades, levels or difficulty. “Help me find it” is a good answer.

Use phase to judge the cost of changing course. A late change needs a stronger reason. Any topic can come up at any phase.

## Investigate and start the record

In an existing project, read its instructions and find the maintained design notes. Trace one relevant player action through the actual rules, scenes, scripts or data. Check footage or authorized play observations when available. Cite the specific evidence behind a finding. Explain any limits on what you could inspect.

Before describing a feature as available, follow it from the player’s entry point through the conditions that enable it to its actual effect. Check the current mode, defaults, disabled rules and retired content. A price in a table or a label in a menu can survive removal. If you can only verify the definition, say so. Skip unrelated inventory. Lead with the player situation, giving just enough evidence to support the question. If the active settings are uncertain, label the example as hypothetical or leave out exact numbers. Keep the full evidence in the record.

For a concept, walk through a concrete moment using the creator’s description. When a comparison would resolve a specific uncertainty, research how a relevant game handles it and identify what the creator wants to borrow. A familiar feature still needs a purpose here.

## Maintain the game design document

Start the document after discovery and refine it as decisions land. Reuse the project’s existing GDD and headings. If the project splits design across files, update the relevant section and link it from the overview. For a new document, use `docs/game-design.md` in the game project unless the creator specifies another location.

When documentation edits are authorized, save as you go. Otherwise offer once at the first decision or natural pause, naming the file and proposed change. For chat-only sessions, unavailable write access or no project, deliver the document as copyable Markdown. For an existing long GDD, provide a replacement section with its destination heading.

For a new GDD, start with the game’s name or working title, phase and last meaningful update date. Use only the sections the evidence supports. Grow them as the game develops.

- **Player experience** - Who is the player, what are they trying to do and what should it feel like?
- **How it plays** - Walk through one moment from input to feedback to the next choice. Describe how a session develops and what carries over when relevant.
- **Mechanics and progression** - Give each important system a stable heading. State its current agreed rules, why they matter and how they interact. Show a concrete before and after for a significant upgrade.
- **Scope** - Separate what belongs in the current version from explicit cuts and deferred ideas. Include when to reconsider a deferral if known.
- **Implementation gaps** - Pair intended and actual behavior with the player impact, evidence and relevant build or revision. Close a gap when fresh evidence resolves it.
- **Open questions and playtests** - Keep proposals tentative. Name the next decision, what to try and which observation would change the recommendation.

Revise affected passages in place. Preserve unrelated edits, link to detailed sources, and remove superseded rules from active guidance. Keep a brief reason for consequential changes where useful. Omit interview transcripts, empty sections and invented details. The interview leaves game code untouched.

## Surface design and code discrepancies

When both intent and implementation are available, compare them within the chosen focus before suggesting changes. Look both ways. Does the game deliver the promised rule? Does it impose an extra condition or consequence the creator may be unaware of?

Compare the same mode, milestone and version. Check whether a note was superseded or a feature deliberately deferred. Silence in the docs alone leaves intent unknown. Distinguish what a code path implies from what someone observed in a running build.

Lead with the discrepancy that changes the player’s experience most. State the intended rule, what the evidence shows instead, and the consequence in one concrete moment. Cite both sources where possible. If evidence is incomplete, identify the missing check. If intent is unclear, ask which behavior the creator wants. If intent is settled, record the implementation gap without asking them to decide again.

Keep unresolved discrepancies in the record and mention material ones at handoff. Never rewrite intent to match the code by default. A design decision can settle what should happen while the implementation still needs fixing and verification.

## Find the next question

If the creator chose an area, start there. Otherwise recommend the most consequential gap you found and let them redirect. Look for a mismatch between the experience they want and what a player actually has reason to do. A missing genre convention alone says little.

Repeat the following loop within that focus.

1. **Pick the uncertainty that changes the most.** Imagine two plausible answers. If both lead to the same design or test, skip the question. If the answer depends on an earlier unresolved choice, explain the connection and ask about that first. Look up facts the project can supply.
2. **Put the creator in a player’s shoes.** Describe one specific situation where the answers lead to different experiences. Ask a single question that separates them. When the intended feeling is unclear, hear it before pitching a fix. When the tradeoff is clear, recommend a direction and name what it costs.
3. **Stress-test the answer.** Try the rule in a contrasting situation. Look for a strategy that defeats the intended experience, a reward that removes the enjoyable action, or a hidden production cost. Raise the strongest relevant objection. Drop it if the creator accepts that consequence deliberately.
4. **Decide or test.** Record a choice the creator states or clearly accepts. A vague yes to several proposals leaves the choice unclear. Treat “you pick” as a provisional recommendation unless the creator explicitly delegates the decision. When play must settle a question, propose the smallest comparison and say what observation would favor each outcome.
5. **Follow the consequence.** Update the record. Ask what the answer newly changes within the focus. If a question needs play, park that branch and continue only if another useful decision is independent of the result.

For a loop, trace what the player does, what happens automatically and what changes the next attempt. For upgrades, compare the same situation before and after the purchase. For scope, ask what would be lost if a feature disappeared. Apply whichever lens helps. Respect games built around relaxation, repetition or straightforward growth.

For an early prototype, ask which sensory cues are essential to judge the action. A rhythm game may need precise sound immediately while its visual style stays open. Leave choices that cannot affect the current decision for later.

## Example of following an answer

Creator: “My cozy sailing game deletes your boat when you sink.”

Agent: “A storm hits just as someone is sailing home with their first rare catch. What do you want them to worry about losing?”

Creator: “The catch. I still want them attached to their boat.”

Agent: “I’d keep the boat and risk the cargo. That protects the attachment, but a cautious player could sail home after every catch. What makes staying out for one more fish tempting?”

If the creator says short trips are exactly the rhythm they want, accept that. If they wonder whether players will actually stay out, propose observing the return decision on a short route. Keep the cargo rule provisional until they choose it.

## Finish

When the focus is clear enough to act on, summarize the result and offer to finish or take up one related gap. Stop when asked or when the useful questions require evidence. Deliver the updated GDD even if the interview ends with open questions. Verify saved edits and link the file, or include the Markdown directly if unsaved. Briefly identify what changed, what remains uncertain and the next useful action. Include build scope and a definition of done when requested. On return, start from the record and new evidence.
