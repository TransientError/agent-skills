# Repository Instructions

## Personal-repository workflow

This is an informal personal repository. For requested implementation work here,
there is standing authorization to commit completed, verified, in-scope changes
and push them to the verified tracked remote branch without asking separately.
Direct updates to `main` are fine when it is the current branch; do not invent a
PR or extra review ceremony unless requested or required by an actual remote policy.

Keep commits focused, preserve unrelated work, run applicable checks, and honor
Git hooks. Do not silently switch branches, force-push, rewrite history, or bypass
remote protections. Explicit read-only, draft-only, no-commit, or no-push requests
override this default; surface genuine conflicts or rejected pushes instead of
forcing them through.

This agreement applies only to authoring this repository. It does not authorize
commits, pushes, or PR actions in repositories that these skills operate on.

## Adding Skills

When adding a new skill to this repository:

1. Create a `skills/<name>/` directory with a `SKILL.md` file
2. **Update `README.md`** with an entry for the new skill (description, trigger, prerequisites)

Do not merge a new skill without a corresponding README update.
