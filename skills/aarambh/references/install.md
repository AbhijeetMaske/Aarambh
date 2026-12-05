# Install ready-made skills

Read `catalog.md`. Offer only what is listed there. Follow the default rule in `SKILL.md`.

## 1. Check the plan

Ask: "Which Claude plan do you use: Free, Pro, Max, Ultra, Team or Enterprise?" You cannot
see their plan, so never assume it. If they are not sure, guide them to find it in
Claude's settings, one step at a time.

- **Pro, Max, Ultra, Team or Enterprise:** continue.
- **Free or still unsure:** do not install. Help them with their task directly and give
  them their own skill text to keep.
- **Team or Enterprise:** their organisation may restrict installs. Tell them to check
  their workplace rules first.

## 2. Offer

Suggest the first plugin for their profession. Say in everyday words: what it adds, who
made it, its stars, the caution, and the GitHub link. Say clearly if it is not made by
Anthropic. Mention that popularity does not prove safety.

## 3. Get approval

Show the exact commands or steps and wait for a clear yes. One yes covers one plugin.

## 4. Install

**Claude Code.** The marketplace is the part after `@`. Run, or ask them to run:

```
claude plugin marketplace add <owner/repo from the catalog>
claude plugin install <plugin from the catalog>
```

**Claude app.** Plugins from `knowledge-work-plugins` are for Cowork: guide them to
claude.com/plugins. Word, Excel, PowerPoint and PDF skills are already built in. For other
items, do not guess the steps; ask what their screen shows.

## 5. Connections

Some plugins can connect to mail, money or work accounts. Do not connect any during setup.
If a task later needs one, explain what it can see and do, and get a separate yes. They
sign in themselves.

## 6. Test and note

Check that the plugin is listed (`claude plugin list`), ask them to start a new session,
and try one small task with made-up details. Then note what was installed, from where, and
how to remove it: `claude plugin uninstall <plugin>`.

## Never

Never install anything outside the catalog, never install several at once without asking,
and never say something is installed until you have checked.
