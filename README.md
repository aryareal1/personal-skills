# personal-skills

Personal collection of agent skills containing coding style, architecture, and workflow conventions.

## Structure

Each skill lives in its own folder under `skills/`:

```text
skills/
  <skill-name>/
    SKILL.md
```

External reference skills managed via `skills-lock.json` live under `.agents/skills/`.

## Install

```sh
npx skills add aryareal1/personal-skills
```

## Usage

Each `SKILL.md` defines its own name and trigger description in YAML frontmatter. Skills are added, updated, and split as conventions evolve.
