# Aarambh (आरंभ)

Claude skills for non-technical beginners, with multilanguage support.
*Aarambh* means "a beginning".

## Skills

| Skill | What it does | Languages |
|---|---|---|
| [aarambh](skills/aarambh/SKILL.md) | Guides a beginner through any task, one step at a time | English, हिन्दी, मराठी |
| [ai-tools](skills/ai-tools/SKILL.md) | Teaches a beginner to use AI tools well and safely | English, हिन्दी, मराठी |

## Install

These steps need access to this repository.

### Claude app (easiest)

1. On this page, click **Code**, then **Download ZIP**, and unzip the file.
2. Compress a folder inside `skills` (for example `skills/aarambh`) into its own ZIP file. Repeat for each skill you want.
3. In Claude, open the skills section of the settings and upload that ZIP.
4. Type: `aarambh, help me get started`

### Claude Code

Type these one at a time:

```
/plugin marketplace add AbhijeetMaske/Aarambh
/plugin install aarambh@aarambh
```

## Add a new skill

1. Copy `templates/skill` to `skills/<your-skill-name>`.
2. Edit `SKILL.md`. The `name` must match the folder name.
3. Add one file per language in `references/`.
4. Add a row to the table above.

## Add a new language

1. Copy `skills/aarambh/references/english.md` to a new file, for example `tamil.md`.
2. Translate the example sentences.
3. List the file in `SKILL.md`, and add the language to its `description`.
