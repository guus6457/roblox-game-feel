# Roblox Game Feel

An agent skill for making Roblox controls feel responsive, combat easier to read, and camera motion more comfortable.

Use it with any [agent that supports skills](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), share the instructions in an AI chat, or read [the design checklist](SKILL.md) yourself.

## Quick start

With [Node.js](https://nodejs.org/) 22.20 or newer installed, open a terminal in your project folder and run

```bash
npx skills add guus6457/roblox-game-feel
```

Choose your agent when prompted. The [Skills CLI](https://github.com/vercel-labs/skills) installs the skill in the current project by default. Add `-g` to make it available across your projects.

### Use it in an AI chat

If your assistant doesn't support skill installation, attach [SKILL.md](SKILL.md) or paste its contents into the conversation. Include the relevant code or describe what happens in your game.

## Try it

With the skill installed or shared, try this prompt in your preferred assistant.

```text
Use the roblox-game-feel skill to review my landing feedback.
Players sometimes think they can jump again while still in the air.
Suggest the smallest change that clarifies contact.
Leave the movement physics alone.
```

A useful review identifies the event that restores jumping, explains where the landing cue should play, and suggests a test on a moving platform. Try the same landing with sound muted. Can you still tell when you can jump again?

## More prompts to try

| Goal | Prompt |
| --- | --- |
| Make a button feel responsive | Acknowledge a crafting tap immediately. Show success only when the server confirms it, and handle a rejected request. |
| Clarify combat | Help players distinguish a blocked hit from a miss while keeping the next target visible. |
| Fix camera drift | Trace what happens when the player respawns halfway through a camera shake. Check that the view resets. |
| Reduce motion | Keep the important cues in a reward reveal when camera motion and flashes are disabled. |

## Installation options

| Goal | Command |
| --- | --- |
| Preview the skill before installing | `npx skills add guus6457/roblox-game-feel --list` |
| Install for the current project | `npx skills add guus6457/roblox-game-feel` |
| Install across your projects | `npx skills add guus6457/roblox-game-feel -g` |

For a manual install, copy [SKILL.md](SKILL.md) into a folder named `roblox-game-feel` inside [your agent’s skills directory](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## What's included

[SKILL.md](SKILL.md) contains the complete skill. It gives your agent written guidance for design and code review. Installing it adds no scripts or assets to your Roblox place and requires no Studio plugin.

## License

[MIT](LICENSE) © guus6457
