# Grill My Game

A game design interview for Claude Code and Codex. Bring a rough idea, a half-built game, or one decision you're stuck on. The agent reads what you have, challenges the design one question at a time, and can save decisions in your project as you go.

## Two ways to start

Say “Grill my game” or ask about a specific topic. On your first visit, the agent checks for existing docs and asks [how to save your ideas and decisions](#what-you-leave-with) before showing the menu. If you asked about a topic, it goes straight to that topic after setup.

On return, it reads your notes and skips questions you’ve already answered. You can change how it saves at any time.

### Grill My Game · Start

**1. Scan** - See what’s open across your game.

**2. Drill** - Explore a specific topic.

👉 **My pick: Scan.** It helps us choose what to tackle first.

Where do you want to start?

## How the conversation works

**Scan** walks through what a player does and suggests up to three areas to explore. In a fishing game, a full boat might leave the player with no reason to keep fishing. Pick that topic and **Drill** follows the decision one question at a time.

> **You** - I want players to be tempted by one last cast.
>
> **Grill My Game** - Would you use a fish you’ve already caught as bait for a sea monster?
>
> **You** - I’d just use a tiny minnow.

### Grill My Game · Drill

**Risk** · Question 2 · Edge cases

Then you’re barely risking anything. What if the monster only bites for your most valuable fish?

👉 **My pick: Yes.** The better the catch, the harder it is to risk it.

*Reply with Back to Scan · Menu · Previous · Skip · Done*

If you accept that rule, you can go deeper on the odds of a bite or switch to Cargo. How does the player know which fish they’re about to lose?

Say **Back to Scan** to see what changed and what's still open. **Menu** takes you back to the start with an option to resume your unfinished topic. **Previous** revisits an answer, **Skip** leaves a question for later and **Done** ends the interview. You can use your own words throughout.

## When the design and code disagree

Run **Scan** after a gameplay change, or ask “Where does the game differ from what we designed?” The agent checks the relevant rules against the path a player can actually take. Here’s an example of the kind of finding it should bring back.

> The design says a better rod shortens the wait for a bite. In the prototype, the upgrade also doubles the tension limit. That lets players reel in the first fish without ever easing off. Was removing that challenge intentional?

The agent shows meaningful differences in chat. You can update the design, keep the original rule and flag a bug, or explore another option. With saving enabled, the agent records new or resolved gaps and what it checked. An unchanged Scan leaves the files alone.

Grill My Game checks for changes when you run it. It doesn’t monitor your project in the background or require other agents to maintain the document.

## Install

With the skills CLI, run this from your project.

```sh
npx skills add Matt-Hulme/grill-my-game --skill grill-my-game
```

Or copy the [grill-my-game folder](skills/grill-my-game) into `.claude/skills/` for Claude Code or `.agents/skills/` for Codex. The skill is a single Markdown file. You can also [read the instructions](skills/grill-my-game/SKILL.md) and paste them into a chat.

## Try it

In Claude Code, try `/grill-my-game`. In Codex, try `$grill-my-game`. Add whatever context you have.

- “I have a concept for a game about running a night train. Help me figure out what the player actually does.”
- “Read the prototype. Everyone picks the same upgrade. Help me work out why.”
- “We're polishing the last level. Players miss the exit even after the tutorial. Grill me on that.”

## What you leave with

- **Use my existing docs** keeps your current structure and filenames. This option appears when you already have design notes.
- **Single-page GDD** keeps everything in one file. For a new project, that’s `docs/GDD.md`. The agent won’t suggest splitting it.
- **Structured GDD** starts with the same overview and adds linked pages as needed. The agent asks before moving existing content.
- **Chat only** leaves your files untouched. You get copyable Markdown and may hear some questions again next time.

A structured project might eventually look like this:

```text
docs/
├── GDD.md
├── systems/
│   ├── combat.md
│   └── progression.md
└── decision-history.md
```

Change your mind anytime. Say “Keep everything on one page”, “Split out crafting” or “Stop saving”. You’ll pick up at the same question. A short Markdown comment in the GDD remembers an explicit format choice across interviews. If permission is unclear next time, the agent asks whether to keep saving to that destination. Chat only leaves no saved preference.

With saving enabled, the agent saves and verifies each confirmed decision, correction or deferral before the next question. You can close the conversation without saying Done. Ideas you suggest or build on are saved just as quickly in the relevant section, with your uncertainty preserved. You can say “leave that one out.”

For example, “Maybe storms could push the boat off course” stays tentative. Scan won’t flag missing storms as a bug unless you decide they belong in the game.

Updates stop when you leave the interview, including when you switch to coding in the same chat. The skill never commits your notes.

The document grows as you settle the player experience, core loop, mechanics, progression and scope. Here’s how the fishing conversation could update one section.

> ### Rod upgrades
>
> **Design** - Better rods shorten the wait for a bite. Keeping tension on the line stays equally demanding because that’s the part players should master.
>
> **Prototype gap** - The first upgrade also doubles the line’s tension limit. The code suggests that mistakes become easier to survive. We still need to check how that feels in play.
>
> **Next playtest** - Keep tension fixed and compare two wait times. Do players welcome the faster pace or miss the quiet between catches?

You can edit the document yourself. Next time, try “Read the design doc and my latest playtest notes. Grill me on what changed.” The agent revises the relevant sections in place and flags any differences it finds between the design and the game. The interview leaves game code untouched.

## License

[MIT](LICENSE)
