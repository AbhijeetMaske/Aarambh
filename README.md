<p align="center">
  <img src="assets/cover.png" alt="Aarambh (आरंभ): a person steps through a doorway of light. Step into your beginning." width="100%">
</p>

# Aarambh (आरंभ)

**New to Claude and not sure which skills you need? Start here.**

Aarambh is a Claude skill for non-technical beginners. It asks what work you do, suggests
the skills that fit your profession and helps you set them up, one simple step at a time.
*Aarambh* means "a beginning".

[How it works](#how-it-works) · [Install](#install) · [Start](#start) ·
[Professions](#starter-skills-by-profession) · [Safety](#stay-safe) ·
[For contributors](#for-contributors)

## Why Aarambh

A **skill** is a saved set of instructions that teaches Claude how to help with one kind
of work. Most new users do not know which ones they need, or how to make one. You do not
have to. You only need to know your own work.

## How it works

| Step | What happens |
|---|---|
| 0. Language | The first thing Aarambh asks is which language you want |
| 1. Ask | Aarambh asks your profession and your weekly tasks, one question at a time |
| 2. Suggest | It proposes up to three skills and says what each will do for you |
| 3. Set up | After you say yes, it writes the first skill and helps you add it to Claude |
| 4. Try | You do a real task together and improve the skill |

An example of how it can go:

> **You:** aarambh<br>
> **Aarambh:** Choose your language: 1. English 2. हिन्दी 3. मराठी 4. Other<br>
> **You:** 1<br>
> **Aarambh:** Hello! What work do you do? For example teacher, shop owner or student.<br>
> **You:** I am a teacher.<br>
> **Aarambh:** Which tasks take most of your time in a normal week?<br>
> **You:** Making question papers.<br>
> **Aarambh:** I suggest starting with a question paper skill. Shall I make it?

## Install

### Claude app

1. On this page, click **Code**, then **Download ZIP**.
2. Open the downloaded file and choose **Extract all**.
3. Open the `skills` folder. Right-click the `aarambh` folder and compress it to a ZIP file.
4. In Claude, open the skills section of the settings and upload that ZIP.

### Claude Code

Type these one at a time:

```
/plugin marketplace add AbhijeetMaske/Aarambh
```

```
/plugin install aarambh@aarambh
```

## Start

Open a new chat and type one of these:

| Language | Type this |
|---|---|
| English | `aarambh, set up Claude for my work` |
| हिन्दी | `aarambh, मेरे काम के लिए Claude set up करो` |
| मराठी | `aarambh, माझ्या कामासाठी Claude set up करा` |

## How Aarambh works on a task

Every time Aarambh makes or changes something for you, it follows the same order:

| Step | What it means for you |
|---|---|
| 1. Think | It works out what you need and asks if something is missing |
| 2. Plan | It shows what it will do, and any risk or cost |
| 3. Your approval | Nothing happens until you say yes |
| 4. Execute | It does only what you approved |
| 5. Test | It checks the result and tells you what it could not check |
| 6. Update notes | It records what changed, how to use it and how to undo it |

If you only ask a question, it simply answers.

## Choose or change your language

Aarambh asks for your language before anything else. Reply with the number or the name.

To change it later, in the middle of any task, type one of these:

| To get | Type |
|---|---|
| The language menu | `language` or `भाषा` |
| English | `English` |
| हिन्दी | `हिन्दी` or `Hindi` |
| मराठी | `मराठी` or `Marathi` |

You can also just ask, for example `Hindi please`. Aarambh continues from where you were.

## Starter skills by profession

| Profession | Skills Aarambh may suggest |
|---|---|
| Teacher | Lesson plans, question papers, messages to parents |
| Student | Explaining topics, study timetable, practice questions |
| Shop owner / small business | Customer messages, offers, sales and stock notes |
| Farmer | Season planning, expense notes, scheme documents |
| Office / admin worker | Emails and letters, meeting notes, spreadsheet help |
| Health worker | Patient-friendly explanations, visit schedules, report drafts |
| Accountant / bookkeeper | Client reminders, explaining reports, checklists |
| Freelancer / creator | Proposals, content ideas, follow-up messages |
| Homemaker | Meal planning, household budget notes, applications |
| Job seeker | Resume, application letters, interview practice |

Your work is not listed? Just describe it. Aarambh builds suggestions from your tasks.

## What is included

| Skill | What it does |
|---|---|
| [aarambh](skills/aarambh/SKILL.md) | Sets up skills for your profession and guides you through any task |
| [ai-tools](skills/ai-tools/SKILL.md) | Teaches you to use AI tools well and safely |

The skills for your profession are created with you, so they are not stored in this repository.

## Languages

English, हिन्दी and मराठी have their own guides. You can also ask in another language,
and Claude will try to help in it.

## Stay safe

- Never type passwords, OTPs, PINs, bank or card details, or ID numbers into a chat.
- Remove other people's private details before pasting a document or message.
- AI can be wrong. Check health, money, legal and exam information with a trusted source.
- Read a skill before you add it, and add only skills from people you trust.

## Common questions

**Do I need to know coding?** No.

**What if I make a mistake?** Tell Claude what you see on the screen. It will guide you from there.

**Can I change a skill later?** Yes. Ask Aarambh to change it, in your own words.

**I cannot find the skills section.** Screens differ between versions and plans. Send Claude a
screenshot of what you see.

## For contributors

```
Aarambh/
├── .claude-plugin/     plugin and marketplace settings
├── assets/             cover image
├── skills/
│   ├── aarambh/        profession setup and beginner guide
│   └── ai-tools/       using AI tools
└── templates/skill/    starting point for a new skill
```

**Add a skill**

1. Copy `templates/skill` to `skills/<your-skill-name>`.
2. Edit `SKILL.md`. The `name` must match the folder name.
3. Add one file per language in `references/`.
4. Add a row under [What is included](#what-is-included).

**Add a language**

1. Copy `skills/aarambh/references/english.md` to a new file, for example `tamil.md`.
2. Translate the example sentences.
3. List the file in `SKILL.md`, and add the language to its `description`.

**Add a profession:** add a row to
[professions.md](skills/aarambh/references/professions.md) and to the table above.

## License

[MIT](LICENSE)
