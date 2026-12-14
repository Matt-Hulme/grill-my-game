# Grill My Game

A game design interview for Claude Code and Codex. Bring a rough idea, a half-built game, or one decision you're stuck on. The agent reads what you have, challenges the design one question at a time, and keeps your decisions in a living design document.

> **You**<br>
> I'm making a fishing game. I want better rods to feel powerful, but catching fish gets boring after the first upgrade.
>
> **Grill My Game**<br>
> Walk me through reeling in the same fish with both rods. Which part do you still want the player to have to get right?
>
> **You**<br>
> Keeping tension on the line. I just want less time spent waiting for a bite.
>
> **Grill My Game**<br>
> That gives us two separate things to tune. I'd try shortening the wait while keeping the same tension rules. The risk is losing the quiet moments between catches. When you picture a good fishing trip, how much of it is about that downtime?

## When the design and code disagree

Ask “Where does the game differ from what we designed?” The agent checks the relevant rules against the path a player can actually take. Here’s an example of the kind of finding it should bring back.

> The design says a better rod shortens the wait for a bite. In the prototype, the upgrade also doubles the tension limit. That lets players reel in the first fish without ever easing off. Was removing that challenge intentional?

The agent points to the design notes and code behind the finding and tells you what still needs a playtest. You decide which behavior to keep.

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

The interview starts with your phase, what exists, and what feels weakest. It skips anything you've already answered. If you're unsure where to start, it recommends a gap based on what it finds.

## What gets saved

The agent starts a record in chat. With your go-ahead, it updates your existing design document or creates `docs/game-design.md` in your game project. It keeps your decisions separate from what the game currently does and what still needs testing. Say “chat only” to keep the interview out of your files.

You can stop at any time and ask for a summary. Come back after playing and tell it what happened. The interview itself makes no changes to game code.

## License

[MIT](LICENSE)
