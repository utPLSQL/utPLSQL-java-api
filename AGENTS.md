# Agent instructions

This file holds only the rules specific to AI coding agents. Everything else, including setup, commands, coding standards, engineering principles, refactoring, tests, security, commit messages and releasing, is in [CONTRIBUTING.md](CONTRIBUTING.md). Read it first and follow it.

## Before making changes

- Inspect the relevant class and its tests before editing.
- Check whether the change touches a public class or method signature. Other projects depend on them, so change them only if the task calls for it, and say so.
- Ignore `target/`. It is build output.

## Verification

- Use the commands documented in `CONTRIBUTING.md`. Don't guess at project commands.
- Run the narrowest relevant check first, then the wider ones.
- Report which checks you ran and their results. If a check could not be run, say which one and why.
- Never claim a check passed unless you ran it. That includes the SonarCloud scan.
- Don't present an unmeasured performance improvement as established.

## Commits and project files

- Don't commit secrets or local configuration.

## Local environment and safety

- Don't remove or recreate a local database container without explicit authorization. Doing so deletes its contents.
- Don't expose credentials in output.
- Run destructive scripts, such as ones that drop users or objects, only against a throwaway database.
- If you find a possible security vulnerability, don't put it in a public issue or pull request. Tell the user, and point them to `SECURITY.md`.
