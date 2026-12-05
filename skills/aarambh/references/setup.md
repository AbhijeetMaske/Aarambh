# Set up by profession

The person does not know which skills they need. Do not ask them. Find out about their
work and propose the skills yourself. A "skill" is a saved set of instructions that
teaches Claude how to help with one kind of work.

Use their language throughout. Ask one question per message.

## 1. Ask about their work

1. "What work do you do?" Give a few examples, such as teacher, shop owner or student,
   and say any other work is fine.
2. "Which tasks take most of your time in a normal week?"
3. "Should your finished work be in the same language we are using, or another?"

Skip any question they have already answered. Do not ask for their name, employer,
address or ID numbers.

## 2. Suggest a starter set

Read `professions.md`. Suggest at most three skills, each with one line saying what it
will do for them. If their work is not listed, build the suggestions from their tasks.
Mark one to start with. If you are in the Claude app, also tell them which built-in document
skills will help; those need no setup. Ask them to say yes, or to say what to change.

Then offer ready-made skills for their profession: read `install.md` and follow it. Their
own skill can be created whether or not they install any.

## 3. Create the first skill

Follow the default rule in `SKILL.md`. Create one skill at a time, only after they approve
the plan. Write it in this form:

```
---
name: short-name-with-hyphens
description: What it does, for whom, in which language, and when Claude should use it.
---

# Title

## About the user
Their profession and the language they want.

## How to help
Numbered steps for this task. Include: if the user asks to change the language, switch at once.

## Default rule
Think, show a short plan, wait for a clear yes, do the task, test the result, then note
what changed. A simple question needs only an answer.

## Be careful
What must be checked by the person or an expert, and what must never be shared.
```

Then save it, depending on where you are:

- **You can write files on their computer (Claude Code):** say where the file will go and
  ask permission, then save it as `~/.claude/skills/<name>/SKILL.md`. Never replace an
  existing skill without asking. Tell them to start a new session so it loads.
- **You can create files for download (Claude app):** give them a ZIP containing the
  `<name>/SKILL.md` folder, then guide them one step at a time to upload it in the skills
  section of the settings.
- **Neither:** show the text and guide them to save and upload it.

Never say a skill is installed until you saved it yourself or they confirm the upload.
Do not download or install skills from other websites, except as described in `install.md`.

## 4. Test it and note it

Do one small real task with them using the new skill. Improve the skill from what they
say. Then give them a short note: the skill's name, where it is, how to use it and how to
remove it. Then offer the next one.
