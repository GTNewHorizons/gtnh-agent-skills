# GTNH agent skills

Shared skills for coding agents working on GTNH mods, packaged as a plugin marketplace for Claude Code and Codex. Other agents can use them too.

| Skill | Use it for | Tool |
| --- | --- | --- |
| `ingame-check` | Seeing a change work in a running client, screenshots | [MarionetteNH](https://github.com/GTNewHorizons/MarionetteNH) |
| `integration-test` | Recipes, multiblocks, GUI behavior and regressions that should stay tested | [Horizon-QA](https://github.com/GTNewHorizons/Horizon-QA) |

Anything made with these still has to follow the [GTNH AI Policy](https://github.com/GTNewHorizons/GTNH-Dev-Doc/blob/master/AI_POLICY.md).

## Install

### Claude Code

For yourself:

```text
/plugin marketplace add GTNewHorizons/gtnh-agent-skills
/plugin install gtnh-testing@gtnh
```

For everyone working on a mod, commit this as `.claude/settings.json` in its repo:

```json
{
  "extraKnownMarketplaces": {
    "gtnh": {
      "source": { "source": "github", "repo": "GTNewHorizons/gtnh-agent-skills" }
    }
  },
  "enabledPlugins": { "gtnh-testing@gtnh": true },
  "attribution": { "commit": "", "pr": "", "sessionUrl": false }
}
```

`attribution` stops Claude Code from adding itself to commits and PRs, since the AI Policy doesn't allow AI co-author tags. If you installed it only for yourself, add that line to your own `~/.claude/settings.json`.

Updates are not automatic by default. Run `/plugin marketplace update gtnh`, or turn on auto-update for `gtnh` under **Marketplaces** in `/plugin`.

### Codex

```shell
codex plugin marketplace add GTNewHorizons/gtnh-agent-skills
codex plugin add gtnh-testing@gtnh
```

### Other agents

For Cursor, Copilot, Gemini CLI and others, the [`skills` CLI](https://github.com/vercel-labs/skills) copies the skills to where your agent looks for them. Run it in the mod's repo:

```shell
npx skills add GTNewHorizons/gtnh-agent-skills
```

Run `npx skills update` to get changes. The CLI sends anonymous telemetry unless `DISABLE_TELEMETRY=1` is set.

You can also copy a skill's folder by hand, or point your agent at its `SKILL.md`.

## Adding a skill

Every skill has to ship in a plugin, because that is what Claude Code and Codex install. Pick where it goes:

| Option | When | Skill path |
| --- | --- | --- |
| Existing plugin | Anyone with that plugin would want it too | `plugins/<plugin>/skills/<skill>/SKILL.md` |
| New plugin | It starts a new topic that will hold several skills | `plugins/<plugin>/skills/<skill>/SKILL.md` |
| Standalone | It should be installed on its own | `plugins/<skill>/skills/<skill>/SKILL.md` |

A standalone skill is a plugin with one skill in it, both with the same name. Don't put `SKILL.md` at the plugin's root. Claude Code accepts that, but the `skills` CLI doesn't find it.

1. Write the `SKILL.md`. Use the same `name` as the skill's folder:

   ```markdown
   ---
   name: my-skill
   description: What it does. Use when <situations>. For <other situations>, use <other skill> instead.
   ---

   # My skill
   ```

2. For a new plugin or a standalone skill, add `.claude-plugin/plugin.json` in its folder:

   ```json
   {
     "name": "my-plugin",
     "version": "0.1.0",
     "description": "What the plugin is for",
     "author": { "name": "GTNewHorizons" },
     "repository": "https://github.com/GTNewHorizons/gtnh-agent-skills"
   }
   ```

   Then list it under `plugins` in `.claude-plugin/marketplace.json`:

   ```json
   {
     "name": "my-plugin",
     "source": "./plugins/my-plugin",
     "description": "What the plugin is for"
   }
   ```

   People install it with `/plugin install my-plugin@gtnh`.

3. Add the skill to the table at the top of this README. If it is in a new plugin, add its install command too.
4. Follow the checklist below.

## Changing a skill

- Keep skills short. Cover when to use a tool and what is specific to GTNH, and link to the tool's own docs for the rest.
- Write for any agent. Don't rely on Claude Code features such as `${CLAUDE_SKILL_DIR}`, or name its tools.
- The `description` decides when a skill loads, so name the situations it is for and the ones it isn't.
- Try it from a local checkout with `claude --plugin-dir plugins/<plugin>`.
- Run `npx skills add . --list` to check that other agents can find it.
- Run `claude plugin validate --strict .` and `claude plugin validate --strict plugins/<plugin>`.
- Raise `version` in `plugin.json`, or people who have it installed won't get the change.

CI checks the version, runs `claude plugin validate --strict`, and checks that skill names match their folders, plugins are in `marketplace.json` and skills are in the table above.

## License

[MIT](LICENSE)
