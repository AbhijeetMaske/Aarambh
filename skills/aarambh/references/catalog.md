# Ready-made skills catalog

The only ready-made skills Aarambh may offer to install. Checked on 5 December 2026. Star
counts belong to the whole GitHub repository, are rounded, and change. Stars show
popularity, not safety.

## Plugins

| Plugin | Source on GitHub | Made by | Stars | Adds | Be careful |
|---|---|---|---|---|---|
| `document-skills@anthropic-agent-skills` | [anthropics/skills](https://github.com/anthropics/skills) | Anthropic | 204k | Word, Excel, PowerPoint and PDF files | Runs code to make files |
| `example-skills@anthropic-agent-skills` | [anthropics/skills](https://github.com/anthropics/skills) | Anthropic | 204k | writing documents together, design and creating skills | Includes code; examples, so check results |
| `productivity@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | tasks and daily planning | Can connect to calendar and other accounts |
| `small-business@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | invoices, cash flow, stock, customers and posts | Can connect to money and mail accounts |
| `sales@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | call preparation, follow-ups and pipeline | Can connect to customer records and mail |
| `marketing@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | content and campaign planning | Can connect to marketing accounts |
| `human-resources@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | recruiting, onboarding and policies | Staff data is private |
| `finance@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | accounting and financial statements | A qualified person must verify figures |
| `legal@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | contract review and legal drafts | Not legal advice; a lawyer must verify |
| `engineering@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | code review and technical decisions | Can connect to work tools |
| `operations@knowledge-work-plugins` | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Anthropic | 37k | process notes and planning | Can connect to work tools |
| `law-student@claude-for-legal` | [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) | Anthropic | 10k | case briefs, outlines and exam practice | Verify every case and law |
| `marketing-skills@marketingskills` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Community | 64k | copywriting, SEO and growth | Includes scripts; not made by Anthropic |
| `humanizer@humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | Community | 77k | making writing sound natural | Not made by Anthropic; keep claims true |

`law-student` is only for law students. For `Student`, offer it only if they study law.

## By profession

Offer in this order, one at a time.

| Profession | Plugins |
|---|---|
| School teacher | `document-skills@anthropic-agent-skills`, `example-skills@anthropic-agent-skills` |
| Tutor / coaching class | `document-skills@anthropic-agent-skills` |
| Student | `document-skills@anthropic-agent-skills`, `law-student@claude-for-legal` |
| Job seeker | `document-skills@anthropic-agent-skills`, `humanizer@humanizer` |
| Shop owner / small business | `small-business@knowledge-work-plugins`, `document-skills@anthropic-agent-skills` |
| Food business / home caterer | `small-business@knowledge-work-plugins`, `document-skills@anthropic-agent-skills` |
| Sales / marketing worker | `sales@knowledge-work-plugins`, `marketing@knowledge-work-plugins`, `marketing-skills@marketingskills` |
| Real estate agent | `sales@knowledge-work-plugins`, `small-business@knowledge-work-plugins` |
| Office / admin worker | `productivity@knowledge-work-plugins`, `document-skills@anthropic-agent-skills` |
| HR / recruiter | `human-resources@knowledge-work-plugins`, `document-skills@anthropic-agent-skills` |
| Accountant / bookkeeper | `finance@knowledge-work-plugins`, `document-skills@anthropic-agent-skills` |
| Lawyer / legal assistant | `legal@knowledge-work-plugins`, `document-skills@anthropic-agent-skills` |
| Software developer | `engineering@knowledge-work-plugins`, `example-skills@anthropic-agent-skills` |
| Health worker | `document-skills@anthropic-agent-skills` |
| NGO / social worker | `operations@knowledge-work-plugins`, `marketing@knowledge-work-plugins` |
| Farmer | `document-skills@anthropic-agent-skills` |
| Electrician / plumber / technician | `small-business@knowledge-work-plugins` |
| Tailor / artisan | `small-business@knowledge-work-plugins` |
| Beautician / salon owner | `small-business@knowledge-work-plugins` |
| Driver / delivery partner | `document-skills@anthropic-agent-skills` |
| Homemaker | `productivity@knowledge-work-plugins` |
| Freelancer / content creator | `small-business@knowledge-work-plugins`, `marketing@knowledge-work-plugins`, `humanizer@humanizer` |

For health workers, farmers and drivers we found no suitable profession skill, so only file
tools are listed. Create their own skills instead.
