# Roblox Game Feel

An agent skill for making Roblox controls feel responsive, combat easier to read, and camera motion more comfortable.

Use it with **Codex**, **Claude Code**, **Cursor**, or another [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). You can also read [the design checklist](SKILL.md) on its own.

## Quick start

With [Node.js](https://nodejs.org/) 22.20 or newer installed, open a terminal in your project folder and run

```bash
npx skills add guus6457/roblox-game-feel
```

Choose your agent when prompted. The [Skills CLI](https://github.com/vercel-labs/skills) installs the skill in the current project by default. Add `-g` to make it available across your projects.

### Try it in Codex

Open the project in Codex and paste this prompt. If the skill doesn't appear, restart Codex.

```text
$roblox-game-feel Review my landing feedback. Players sometimes think they
can jump again while still in the air. Suggest the smallest change that
clarifies contact. Leave the movement physics alone.
```

A useful review identifies the event that restores jumping, explains where the landing cue should play, and suggests a test on a moving platform. Try the same landing with sound muted. Can you still tell when you can jump again?

## More prompts to try

| Goal | Prompt |
| --- | --- |
| Make a button feel responsive | Acknowledge a crafting tap immediately. Show success only when the server confirms it, and handle a rejected request. |
| Clarify combat | Help players distinguish a blocked hit from a miss while keeping the next target visible. |
| Fix camera drift | Trace what happens when the player respawns halfway through a camera shake. Check that the view resets. |
| Reduce motion | Keep the important cues in a reward reveal when camera motion and flashes are disabled. |

## Other ways to install

<details>
<summary>Install for a specific agent</summary>

**Codex**

```bash
npx skills add guus6457/roblox-game-feel --skill roblox-game-feel -a codex
```

**Claude Code**

```bash
npx skills add guus6457/roblox-game-feel --skill roblox-game-feel -a claude-code
```

</details>

<details>
<summary>Install in Codex without Node.js</summary>

Ask Codex to install the skill directly.

```text
$skill-installer Install the skill at the root of https://github.com/guus6457/roblox-game-feel
```

For a manual install, copy [SKILL.md](SKILL.md) to one of the following locations.

| Scope | File path |
| --- | --- |
| Current project | `.agents/skills/roblox-game-feel/SKILL.md` |
| Personal | `~/.agents/skills/roblox-game-feel/SKILL.md` |

See the [Codex skills guide](https://developers.openai.com/codex/skills/) for details.

</details>

## What's included

[SKILL.md](SKILL.md) contains the complete skill. It gives your agent written guidance for design and code review. Installing it adds no scripts or assets to your Roblox place and requires no Studio plugin.

## License

[MIT](LICENSE) © guus6457
