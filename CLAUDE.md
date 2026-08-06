# CLAUDE.md

## Locating sibling repo folders in multi-repo sessions

This repo is sometimes worked on alongside `Author-Profile-Tool` in the same
Claude Code Remote / Cowork session. Any skill or script that needs to find
that sibling repo's folder should NOT assume it lives at
`/workspace/<owner>/<repo-name-lowercased>` just because the `add_repo` tool's
response text says "should be at" that path — that path only exists if
something actually clones it there during the session.

In this environment, attached repos are pre-cloned by a session-start hook to
`/home/user/<RepoName>`, using the **exact casing from GitHub** (e.g.
`Author-Profile-Tool`, not `author-profile-tool` as shown in the lowercased
system-prompt repo-scope list).

Before hardcoding or constructing a sibling-repo path:

1. Look under `/home/user/<repo>` first, matching the folder name
   case-sensitively against `git -C <candidate> remote get-url origin` —
   never against a lowercased/slugified guess.
2. Only fall back to cloning into `/workspace/...` if no existing checkout is
   found under `/home/user`.

Skipping step 1 is why a repo-folder lookup can fail on every attempt and a
skill can abort after only a few turns, reporting it "can't find the repo
folders it needs."

## Agent skills

### Issue tracker

GitHub Issues, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context — one `CONTEXT.md` + `docs/adr/` at the repo root (created lazily as needed). See `docs/agents/domain.md`.
