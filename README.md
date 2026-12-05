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

> Uploading your own skill in the Claude app needs a Pro, Max, Ultra, Team or Enterprise plan with code execution turned on.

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

Each profession needs two kinds of skills:

- **Your own skills**, which Aarambh creates with you. Start with the first one in your row.
- **Built-in skills** for Word, Excel, PowerPoint and PDF files. They come with the Claude app
  and work automatically. They are not available in Claude Code.

The [ai-tools](skills/ai-tools/SKILL.md) skill is useful for every beginner.

### Education

| Profession | Your own skills (created with you) | Built-in |
|---|---|---|
| School teacher | `question-paper`, `lesson-plan`, `parent-message` | Word, PDF, PowerPoint |
| Tutor / coaching class | `practice-sheet`, `progress-note`, `class-schedule` | Word, Excel, PDF |
| Student | `topic-explainer`, `study-timetable`, `practice-quiz` | Word, PDF, PowerPoint |
| Job seeker | `resume-builder`, `job-letter`, `interview-practice` | Word, PDF |

### Business and sales

| Profession | Your own skills (created with you) | Built-in |
|---|---|---|
| Shop owner / small business | `customer-message`, `offer-text`, `stock-notes` | Excel, Word |
| Food business / home caterer | `menu-card`, `order-tracker`, `costing-sheet` | Excel, Word, PDF |
| Sales / marketing worker | `sales-pitch`, `follow-up`, `campaign-plan` | PowerPoint, Excel, Word |
| Real estate agent | `property-listing`, `visit-follow-up`, `lead-tracker` | Word, Excel, PDF |

### Office and professional

| Profession | Your own skills (created with you) | Built-in |
|---|---|---|
| Office / admin worker | `office-letter`, `meeting-notes`, `sheet-helper` | Word, Excel, PowerPoint, PDF |
| HR / recruiter | `job-post`, `interview-questions`, `staff-notice` | Word, Excel, PDF |
| Accountant / bookkeeper | `payment-reminder`, `report-explainer`, `filing-checklist` | Excel, PDF, Word |
| Lawyer / legal assistant | `case-notes`, `draft-letter`, `date-checklist` | Word, PDF |
| Software developer | `code-explainer`, `test-writer`, `project-docs` | Word, PDF |

### Health and community

| Profession | Your own skills (created with you) | Built-in |
|---|---|---|
| Health worker | `patient-explainer`, `visit-schedule`, `report-draft` | Word, Excel, PDF |
| NGO / social worker | `field-report`, `funding-proposal`, `awareness-message` | Word, PowerPoint, Excel |

### Skilled and field work

| Profession | Your own skills (created with you) | Built-in |
|---|---|---|
| Farmer | `season-plan`, `farm-expense`, `scheme-explainer` | Excel, PDF |
| Electrician / plumber / technician | `job-estimate`, `work-bill`, `customer-update` | Word, Excel, PDF |
| Tailor / artisan | `order-book`, `price-quote`, `product-description` | Excel, Word |
| Beautician / salon owner | `appointment-plan`, `service-menu`, `salon-offer` | Excel, Word |
| Driver / delivery partner | `trip-expense`, `complaint-letter`, `document-reminder` | Excel, PDF |

### Home and independent work

| Profession | Your own skills (created with you) | Built-in |
|---|---|---|
| Homemaker | `meal-plan`, `home-budget`, `form-helper` | Excel, Word, PDF |
| Freelancer / content creator | `proposal-writer`, `content-ideas`, `invoice-follow-up` | Word, Excel, PowerPoint |

Your work is not listed? Just describe it. Aarambh builds suggestions from your tasks.

## Ready-made skills

If you use a **Pro, Max, Ultra, Team or Enterprise** plan, Aarambh can also help you install
popular ready-made skills for your profession. It asks your plan, shows who made each skill
and how many GitHub stars its repository has, and installs one only after you say yes.

| Plugin | Made by | Stars | Adds |
|---|---|---|---|
| [`document-skills`](https://github.com/anthropics/skills) | Anthropic | 204k | Word, Excel, PowerPoint and PDF files |
| [`example-skills`](https://github.com/anthropics/skills) | Anthropic | 204k | writing documents together, design and creating skills |
| [`productivity`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | tasks and daily planning |
| [`small-business`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | invoices, cash flow, stock, customers and posts |
| [`sales`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | call preparation, follow-ups and pipeline |
| [`marketing`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | content and campaign planning |
| [`human-resources`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | recruiting, onboarding and policies |
| [`finance`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | accounting and financial statements |
| [`legal`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | contract review and legal drafts |
| [`engineering`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | code review and technical decisions |
| [`operations`](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | process notes and planning |
| [`law-student`](https://github.com/anthropics/claude-for-legal) | Anthropic | 10k | case briefs, outlines and exam practice |
| [`marketing-skills`](https://github.com/coreyhaines31/marketingskills) | Community | 64k | copywriting, SEO and growth |
| [`humanizer`](https://github.com/blader/humanizer) | Community | 77k | making writing sound natural |

Stars are for the whole repository, checked on 5 December 2026, and show popularity, not
safety. These projects are maintained by others under their own licenses. See the
[full catalog by profession](skills/aarambh/references/catalog.md).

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
[professions.md](skills/aarambh/references/professions.md) and to the matching table above.

## License

[MIT](LICENSE)
