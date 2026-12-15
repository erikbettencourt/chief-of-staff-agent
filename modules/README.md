# Modules

A module adds to the core and never changes it. If a module isn't installed, no core rule mentions it.

Every `module.md` uses the same five headings, so the setup skill can install any of them the same way:

1. **What it needs from the core.** The core pieces its rules rely on.
2. **What it creates.** Its databases and pages, with every field, in build order.
3. **Rules it adds.** Each block names the `module:<slot>` marker in `templates/working-agreement.md` (or `module:jobs` in the System map) where it goes.
4. **What the person does.** Kept as small as possible.
5. **How Claude checks it works.** A short test that leaves nothing behind.

To add a module, open the repo in Claude Code and say "add the Journal module". To write a new one, copy a folder here and keep the five headings.
