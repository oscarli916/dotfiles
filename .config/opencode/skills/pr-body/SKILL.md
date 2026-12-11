---
name: pr-body
description: "Use for generating body summary of the pr. Wordings like *pr body* will trigger this."
---

Use this template for writing the PR body:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Dependency

<Mermaid dependency chain and required companion changes, when applicable>

## Evidence

| Scenario | Before | After |
| --- | --- | --- |
| Revision | <baseline revision> | <changed revision> |
| <scenario> | <before evidence> | <after evidence> |

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>

**Risk:** <low/medium/high>

<optional: access the risk of merge>
```

## Sections

Skip all preambles and keep prose brief.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Dependency

Assess cross-service dependencies before writing the body. Inspect the diff, callers, contracts, configuration, and linked issues or PRs available to you. Trace upstream prerequisites and downstream consumers through each affected contract until no further coordinated changes are needed or the available evidence ends.

Include this section when the PR depends on another service's change or affects a service that depends on it. Otherwise, omit it. If missing context prevents an assessment, include the section and state what still needs verification.

Show the relevant dependency chain in a `mermaid` flowchart when relationships are confirmed. Arrows point from consumer to provider and carry the API, event, schema, shared package, or configuration that connects them. Identify the service changed by this PR. Draw only relationships supported by evidence.

```mermaid
flowchart LR
    Web["Web app: update required"] -->|Transfer API| Transfer["Transfer service: this PR"]
    Transfer -->|Token claims| Auth["Auth service: prerequisite update"]
```

Below the diagram, account for every service shown:

- State the required companion change, or explain why the service remains compatible without an update.
- Link the companion PR or issue when available. Mark required work without a known PR or issue as outstanding.
- State merge or deployment order and any compatibility window. Distinguish changes that must ship together from independently deployable changes.

When verification is incomplete, name the service or contract to check and the unanswered question. Keep confirmed requirements separate from unknowns so the reader can tell which services need updates alongside this PR.

### Evidence

Compare the same scenario before and after the change. Check available capture and upload tools, then choose the first format that can show the result and be shared:

1. Short videos, including for static UI changes.
2. Screenshots if video is unavailable or cannot show the result.
3. Actual test results, API responses, or console output if media is unsuitable. Pseudocode is not evidence.

Briefly explain any fallback. Add another format only if it proves a different result, and order evidence video, screenshots, then text.

#### Capture

1. Invoke the applicable verification skill. Confirm recording support before choosing video.
2. Run both revisions with the same steps, test data, and viewport. Run the baseline in a separate checkout or worktree to preserve working changes. For bug fixes, capture the failure before and success after. If a revision cannot run, mark its evidence unavailable and give the reason.
3. Store captures under `/tmp/opencode`. Inspect them and redact credentials, personal information, and sensitive financial data before sharing.

#### Comparison table

Use one row per scenario, with `Before` on the left and `After` on the right. Name both revisions and link their commits when available. Put screenshots and labeled video links in the cells. Videos are links, not inline players.

Before upload, use local media paths. Keep only the rows needed:

```markdown
| Scenario | Before | After |
| --- | --- | --- |
| Revision | <baseline commit link> | <changed commit link> |
| Sign-in recording | [Before recording](/tmp/opencode/before.mp4) | [After recording](/tmp/opencode/after.mp4) |
| Validation message | ![Before validation](/tmp/opencode/before.png) | ![After validation](/tmp/opencode/after.png) |
| `npm test -- sign-in` | `exit 1`, assertion failed | `exit 0`, 1 test passed |
```

For text, put the exact command in `Scenario` and observed output in each revision's cell. Include exit status or test counts. Mark checks not run and explain why. Use inline code, `<br>` for line breaks, and escaped pipes. Put long logs in a collapsible block below the table.

#### Publish

For draft-only requests, return the body without changing a PR. List media awaiting upload outside the proposed body.

When authorized to publish:

1. Check `gh pr create --help` or `gh pr edit --help` for `--attach` support. Upload each media path through that flag so the CLI replaces its body reference with a GitHub attachment URL. Use [GitHub's attachment instructions](https://docs.github.com/en/github-cli/github-cli/attaching-files-with-github-cli) for syntax and access requirements. Upload only through the CLI, not a browser, another host, or a repository commit.
2. If attachments are unsupported or access is denied, keep local captures and report the blocker. Use actual text evidence in the body instead of local paths or temporary signed links.
3. Read back the body with `gh pr view --json body`. Check that each local reference became a GitHub attachment URL in the correct cell. After a partial failure, check the printed PR URL before retrying to avoid duplicates.
4. Report whether you checked only the URLs or also image display and video playback. Browser tools may check rendering. State any checks you could not complete.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.
