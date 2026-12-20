# Roblox Game Feel

A [Codex skill](https://developers.openai.com/codex/skills/) for designing and reviewing how Roblox games respond to player actions.

Use it when a jump feels weightless, a button feels unresponsive, or an impact effect makes it harder to aim. The skill helps you decide which cue belongs on the character, in the interface, or on the camera.

## Install

Ask Codex to install the skill from this repository.

```text
$skill-installer Install the skill at the root of https://github.com/guus6457/roblox-game-feel
```

For a manual install, copy [SKILL.md](SKILL.md) into a folder named `roblox-game-feel` under `~/.agents/skills/` for personal use or `.agents/skills/` in a project for shared use. Restart Codex if the skill does not appear.

## Try it

```text
$roblox-game-feel Review my landing feedback. Players sometimes think they
can jump again while still in the air. Suggest the smallest change that
clarifies contact. Leave the movement physics alone.
```

A useful answer would identify the event that actually restores jumping, align the landing cue with that event, and check what happens on a moving platform. Dust and sound are optional. The player should still recognize a safe landing with audio muted.

Other prompts to try

- “Make the crafting button acknowledge a tap immediately, then show a result when the server responds. Handle a rejected request.”
- “Review this camera effect for drift when I respawn mid-animation.”
- “Design a reduced-motion version of my combat feedback that keeps blocked hits easy to recognize.”

## Contents

[SKILL.md](SKILL.md) is the entire skill. It contains written guidance for Codex. No Roblox Studio plugin, game assets, or executable scripts are included. You can also read it as a standalone design checklist.

## License

[MIT](LICENSE). You can use, modify and share this skill with the license notice included.
