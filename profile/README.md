**Agent Skills that cover the small print of a framework: the facts coding agents get wrong.**

Coding agents already know the basics of popular frameworks. They slip on the details: a default that changed two releases ago, an option the docs say is ignored, a flag that only exists in one command. Each skill here targets those details for one pinned version, is checked against its official documentation and is measured with blind evals before it ships.

By [Vicente Priego Avilés](https://github.com/vicente-priego-aviles) · 🇪🇸 [En español](https://github.com/agent-paradise/skills/blob/main/docs/es/README.md)

## Skills

| Skill | For | Without → with the skill |
|---|---|---|
| [`archunit`](https://github.com/agent-paradise/skills/tree/main/skills/archunit) | ArchUnit 1.5.x | 81.6 % → 93.0 % |
| [`lombok`](https://github.com/agent-paradise/skills/tree/main/skills/lombok) | Project Lombok 1.18.x | 89.0 % → 97.3 % |
| [`likec4-extended`](https://github.com/agent-paradise/skills/tree/main/skills/likec4-extended) | LikeC4 1.61.1 | 36.8 % → 100 % (compared with the official skill alone) |
| [`camunda-8-10`](https://github.com/agent-paradise/skills/tree/main/skills/camunda-8-10) | Camunda 8.10 | 71.4 % → 94.3 % (one case got worse) |

The cases, the rubric and the results are [published](https://github.com/agent-paradise/skills/tree/main/evals), including what did not improve.

## Install

They work with Claude Code, Cursor, Codex and other agents, through the [skills CLI](https://skills.sh):

```sh
npx skills add agent-paradise/skills --list            # see what is available
npx skills add agent-paradise/skills --skill lombok    # install one in your project
```

## Take part

Found a wrong fact, or missing a framework? [Open an issue](https://github.com/agent-paradise/skills/issues). To see how a skill is made and measured, read the [skills repository](https://github.com/agent-paradise/skills#how-a-skill-is-made).
