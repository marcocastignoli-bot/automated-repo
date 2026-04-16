# automated-repo

This repository demonstrates an automated workflow that lets Claude act on GitHub
issues in response to comments. When an authorized user posts a comment
containing the `/claude` trigger on an issue, a GitHub Actions workflow fires a
Claude Code routine that runs the requested task.

## How it works

The automation lives in [`.github/workflows/claude-routine.yml`](.github/workflows/claude-routine.yml)
and is driven by the `issue_comment` event:

1. **Trigger** — a user comments on an issue (not a PR) with text that contains
   `/claude`, optionally followed by additional instructions, e.g.
   `/claude please do this task`.
2. **Gate** — the workflow only proceeds when:
   - the comment was made on an issue (`pull_request == null`),
   - the comment author is `marcocastignoli`, and
   - the body contains the `/claude` string.
3. **Acknowledge** — the workflow adds a `rocket` reaction to the comment so the
   user knows the request was received.
4. **Fire the routine** — the workflow strips the `/claude` prefix from the
   comment body, keeps whatever follows as the extra instruction, and `POST`s it
   to the Claude Code routine endpoint:

   ```
   POST https://api.anthropic.com/v1/claude_code/routines/<routine-id>/fire
   ```

   The request is authenticated with the `ANTHROPIC_TOKEN` repository secret and
   uses the `experimental-cc-routine-2026-04-01` beta header. The payload bundles
   a rich `text` prompt together with a structured `context` object so the
   routine receives the full issue and repository details — not just the raw
   comment text:

   ```json
   {
     "text": "A new /claude request was made on GitHub. ...",
     "context": {
       "extra_instructions": "...",
       "comment": { "body": "...", "url": "...", "author": "..." },
       "issue": {
         "number": 123,
         "title": "...",
         "body": "...",
         "url": "...",
         "author": "...",
         "labels": ["bug"]
       },
       "repository": {
         "full_name": "owner/repo",
         "owner": "owner",
         "default_branch": "main"
       }
     }
   }
   ```
5. **Execute** — the Claude Code routine picks up the request, opens a session
   on the repository, and carries out the task described in the issue and
   comment. Changes are committed and pushed on a dedicated branch named
   `claude/<slug>`.

## Triggering Claude

Open an issue describing what you want done, then leave a comment such as:

```
/claude please do this task
```

Anything after `/claude ` is forwarded to the routine as additional context, so
you can also steer a run with something like:

```
/claude focus only on the documentation, skip code changes
```

## Required configuration

For the workflow to run you need:

- a repository secret named `ANTHROPIC_TOKEN` containing a valid API token with
  access to the Claude Code routines beta;
- a Claude Code routine whose ID is referenced in the workflow's `curl` URL;
- `issues: write` permission for the workflow (already set) so it can react to
  comments.

## Repository layout

```
.github/
  workflows/
    claude-routine.yml   # triggers the Claude Code routine on /claude comments
README.md                # this file
```
