# Workspace guide

Use `/workspace` as the starting directory. Run `ls -la` to see what is available for the current task.

## Working with files

- Check `library-files/` and `shared/downloads/` for supplied files. Preserve originals unless the user asks to edit them in place.
- Keep drafts, temporary scripts, and intermediate results in `work/`. Create it when needed.
- Open the finished file in its intended format and check it against the request before delivery.

## Working with code

- Locate the project root and read any applicable `AGENTS.md` and README files.
- For a Git checkout, run `git status --short` in the project directory before editing. Preserve existing changes.
- Use the project's documentation and configuration to identify build and test commands. Run the checks relevant to the change and report any gaps in verification.
