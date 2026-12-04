# Changelog

## 5.13.0 (2026-12-04)
5 skill updates synced from internal source (changes since 2026-11-20), sanitized. +11 / −7 lines. 46 skills total.

### Development Pipeline
- `/grill-me` — a piece that carries a business rule or reads a source of truth, with a second caller that exists or is named, is flagged "may be foundational" in the Intent Summary risks
- `/research-gate` — the Prior Art Search agent becomes Reuse Check: for each piece flagged foundational it gives a reuse / bolster / rework verdict against what already exists

### Session Management
- `/session-notes` — a PR merged into a component CI does not deploy is merged, not live; a queued question's context states only measured facts; a run worktree with no credentials records its read-back as unchecked, not failed; a generated memory index is never hand-edited
- `/start-day` — alerts come from pinned memory files rather than a hand-kept section of a generated index; clear one by editing its fact file and regenerating

### Reference & Conventions
- `/model-selection` — a long-lived session you start is itself a main loop, so its brief may name the top-tier model

## 5.12.0 (2026-11-20)
4 skill updates synced from internal source (changes since 2026-11-13), sanitized. +11 / −1 lines. 46 skills total.

### Session Management
- `/session-notes` — when the vault is a git clone, the append helper pulls first, then commits the day note alone and pushes it, rather than trusting an auto-commit plugin that can silently stop on one machine. "Written and confirmed but NOT pushed" gets its own exit code and is retried by re-running
- `/start-day` — a scheduled close-out that stamps only the newest note and keeps a `closed_through` watermark is checked by comparing the watermark with the schedule's last slot, never by grepping each note for the marker

### Reference & Conventions
- `/model-selection` — escalate one rung at a time on a sonnet/low → opus/max ladder when a result fails its acceptance check, instead of re-running at the same rung

### Development Pipeline
- `/write-plan` — bare `node --test <glob>` prints `fail 0` when the glob matched nothing, so a `fail 0` EXPECT passes on zero tests; wrap it in a script that also requires a non-zero count

## 5.11.0 (2026-11-13)
15 skill updates + 1 new skill synced from internal source (changes since 2026-10-14), sanitized. +227 / −65 lines. 46 skills total.

### Design
- **NEW `/mockup-from-real-data`** — a mock of a live view is read as a picture of what the screen will show, so every value in it comes from a saved pull of real records, never an invented one. One scratch folder per item: save the pulls, a data module that names the source of every value, a generator that writes one fragment, a lint of that fragment, and a render check at three widths in both themes. Options are then judged from the same four inputs each (page text, outline, same-width crops, and a dump of hover text, which no screenshot shows)
- `/design-showcase` — invented data is for comparing style only; a mock someone will approve as what the screen shows goes to `/mockup-from-real-data`

### Session Management
- `/session-notes` — a checkpoint is a direct file append, never the Obsidian CLI, which can hang past two minutes, launch the app instead of acting, or stall on its update check. The append recipe writes the block from a scratch file and confirms it landed; work from an earlier day goes in that day's note. Unattended close-out: a queued question reaches its reader or fails loudly (repair a malformed entry and keep one whose send failed, never drop and count), and the recommendation is written in the answer labels' exact words
- `/start-day` — vault files are read directly, not through the CLI. The pull clears a stale `MERGE_AUTOSTASH` ref first (stored losslessly in the stash list) and reads `git status -sb` rather than the pull's last line, which can say "Already up to date" while the branch is still behind. A conflicted autostash pop stages the files it applied cleanly, so unstage them before dropping the stash. The two summary agents are pinned to `sonnet`
- `/triage-ideas` — the inbox and roadmap are read directly and searched with `grep` or a local index, not the Obsidian CLI

### Skill Maintenance & Learning
- `/evolve` — **a per-session analysis trigger adds up**: one setup measured about 19 analyses a day at roughly 5% of total model spend. Run the analysis once a day from a scheduler instead, with a larger observation cap sampled evenly across the day's sessions and a bounded look-back after a missed night. New usage measure: log when a session reads an instinct file, and report loads and citations per instinct, with review passes counted apart
- `/skill-audit` — new **Check 1b: Usage**: skills with no run in 30 days are review candidates (stale, mis-described or seasonal), never deleted on that signal alone. The learning-pipeline check grades only the active project hash, since worktree and agent hashes legitimately read `Last analysis: never`
- `/wisdom` — skill usage is an optional analyzer input: weigh a proposal to change or retire a skill against how often it runs

### Reference & Conventions
- `/model-selection` — new section for **sessions started from a task brief**: every brief carries explicit model and effort lines and the launcher refuses a line it cannot read, because a missing line falls back to the most expensive default (60% of started sessions in one 30-day measurement). Ships the measured defaults table: ordinary builds at `medium` effort cost about 40% less with the same rework, no-code runs finish more often on the smaller model, production steps stay on the larger one, and `max` is never a default. Name the main-loop model by alias, not a version-pinned id
- `/throwaway-script` — an exploration script that ends in a real write (a Send click, a POST) repeats the write every time it is re-run to look at the page; stop before the write or put it behind an off-by-default `--send` flag

### Quality & Verification
- `/webapp-testing` — driving a long console page: snapshot to a file, grep it for the role and label, act by uid, re-snapshot after every step, and never type until the target field shows `focused`, or the keys fire page shortcuts
- `/audit-components` — the read-only audit agents are pinned to `sonnet`; the checks are mechanical and verifiable

### Development Pipeline
- `/write-plan` — ticking a gate is a write to a shared file: fetch, re-read the ledger after the fetch, tick only what you measured, and fill the evidence with the command, time and commit
- `/debug-collaborate` — the investigation agents carry an explicit `opus` pin; an unpinned agent inherits the main-loop model

### Build Orchestration
- `/worker-build`, `/full-stack-build` — the parallel build agents are pinned to `sonnet`; review and verification stay on `opus`

## 5.10.0 (2026-11-12)
7 skills removed, matching the internal source, which retired them on 2026-11-12. 45 skills total.

### Removed
- `/algorithmic-art`, `/canvas-design`, `/slack-gif-creator`, `/theme-factory`, `/web-artifacts-builder` (Creative Tools) and `/internal-comms`, `/mcp-builder` (Document & Data). They had no use in the source workflow; `/html-slides` remains the one Creative Tools skill
- `/docx` — its description no longer points at `/internal-comms`

## 5.9.0 (2026-10-14)
13 skill updates + 1 new skill synced from internal source (changes since 2026-09-04), sanitized. +255 / −35 lines. 52 skills total.

### Development Pipeline
- **NEW `/premise-audit`** — verify a plan's claims about EXISTING code (paths, symbols, endpoint verbs, column types) after `/write-plan` and before the build fan. A wrong premise does not fail loudly: the agent builds exactly what the plan said, its own tests pass, and the defect ships. Parallel dimension sweeps extract every claim, then **one adversarial refuter per finding** defaults to "refuted" when unsure; on a real run about 60% of plausible findings died at refutation, so that stage is the skill. Commit the plan before the sweeps run (a worktree has no copy of an uncommitted file), give every sweep the same base ref, trust the symbol over the line number, and treat a plan that contradicts itself as pointing at the defect. Ships with a catalogue of premise shapes that produce a green build on a false fact
- `/write-plan` — gate checks must be able to fail, and a green is only evidence once you know what it was measured on. **Existing is not runnable**: run the `CHECK:` from the ledger's working directory with the right test runner, and treat "no tests found" as a broken gate. Assert the specific error token, not a generic failure flag; match user-facing prose, not a file that also carries a keywords array; the same command in a `Verify:` line and a `CHECK:` is two commands. **Negative-test your own oracle** — mutate what it should detect, and if it still passes, find which layer is vacuous (assertion, mock, runner or fixture) — and pick fixtures that cross the boundary the bug lives on
- `/cascade-orchestration` — every dispatch carries an explicit `model:`, the cheapest capable model by default, escalating only for critical review, security, architecture and migration gates; route effort per task. Replaces an intro line that put every agent on the top model at max effort, which contradicted the skill's own anti-patterns table
- `/debug-collaborate` — **when the failure is a CI run, a re-run hides the attempt you were diagnosing**, because the run view serves only the latest attempt. Pin the attempt first and capture attempt 1's failed log and attempt 2's full log to files; the set difference of test names is the flake. Also: an empty commit cannot unstick a path-filtered workflow (no file matches the `paths:` filter), so dispatch it manually

### Build Orchestration
- `/worktree-guard` — `git cherry` survives a squash-merge only for a **one-commit** branch. It matches per commit, so a 2+ commit branch squashed into one shows `+` for every commit even though it merged; compare the whole range as one patch with `git patch-id --stable` instead

### Quality & Verification
- `/schema-check` — pick the next migration number from more than the local directory (other remote branches, open PRs and the applied-migrations tracker) and re-check just before pushing. New checklist items: an `ON CONFLICT` target must be the key of a real unique index (join `pragma_index_list` to `pragma_index_info`); index assertions must compare the exact key list and predicate, because `CREATE INDEX IF NOT EXISTS` is a no-op against a same-named index; never test a CHECK list with `ddl.includes("'x'")`, since a `DEFAULT` clause puts the literal in the DDL by itself. Plus what changes once dev and prod databases are genuinely split: a dev apply proves the DDL runs, not that production's data satisfies it, and a split database does not split KV, R2 or other bindings
- `/env-audit` — enumerate projects and workers from the repo, never a hardcoded list that silently omits newer ones. Derive each worker's scan root from its `wrangler.toml` `main` line, glob `.mjs` too, follow the shared-module import graph (a `functions/`-only grep misses env reads in shared code), and include service and Durable Object bindings. Workers get a single secret column instead of a Dev/Prod pair; dotenvx key names are plaintext and listable without a decryption key

### Design
- `/frontend-design` — reference legends (a key to a table, not a chart) come from one shared panel whose swatch is the real rendered component or CSS class, never a hand-written colour prop that drifts from the CSS. Group with an eyebrow label and a hairline rather than nested boxes. A lint that checks legend *presence* is satisfied by a bare `<Legend />`

### Reference & Conventions
- `/throwaway-script` — patch scripts **declare an expected hit count per anchor and write nothing unless every count matches**, threading each edit through the accumulated text (re-reading the pristine source per anchor silently discards the first of two edits in one file). New **entrypoint guard** for scripts that are both imported and run as a CLI: `pathToFileURL(realpathSync(argv[1]))`, never a hand-built `file://` string, which never matches on Windows and makes the CLI exit 0 having done nothing; such a script needs a test that spawns it on a failing input. The loader-noise example now redirects to a file before filtering, since piping the run into `grep` replaces its exit code

### Session Management
- `/session-notes` — checkpoint is the default and the only mode Claude may pick; the full close-out runs only on explicit request. Block headings carry `(session {id8}, {host})` so a multi-machine note stays attributable after an auto-backup commit merges everyone's lines. An append is unconfirmed until re-read, since a stale auto-sync commit can delete the note you are writing (recovery recipe included). The conflict-marker scan is anchored to line starts. New **unattended close-out** section: a dry-run must gate outbound side effects, not just repo writes; judgment calls become queued questions; coverage is the window since the last successful run
- `/start-day` — a backgrounded indexer that reads `$HOME/.config` can no-op with exit 0 when the shell's `HOME` is not the real home, so pin it and run once in the foreground. The closed-out marker must carry a value. Never report "Event Log: clear": report untriaged against total, because zero untriaged is not zero errors. Check a blocked-on-you item's body for a settled decision before re-asking

### Skill Maintenance & Learning
- `/wisdom` — new **Phase 1.5 corpus census and slicing**: a single-context read of hundreds of instincts is unrunnable, and a skill that silently cannot do its job reads exactly like one with nothing to report. 40 pending instincts per pass, at most 3 passes, ordered by `created:` (never mtime), with a progress watermark and the pending count reported as a metric. Auto-marking covers only the slice actually read. Plus a read-only memory consolidation report, and draft skills (max 2 per run) for ceiling-confidence uncovered instincts, written outside the live skills directory so a draft never loads unread
- `/skill-audit` — resolve a `/name` pointer against the user-level commands tree before calling it dangling; an unreachable signal source makes attachment checks N/A, not PASS; find skills by their `SKILL.md` with `find -L` rather than a depth-1 glob, which reports a nested or symlinked tree as zero collisions; count tracked changes only as dirtiness. A completion stamp is written on every run, including a clean one, or a clean audit never resets its own re-run trigger
- `/skill-creator` — descriptions get a hard byte budget, because every description loads into every session's system prompt; mechanism and formats belong in the body. In description optimization the budget is a hard filter on candidates, since an optimizer scoring trigger rate alone drifts monotonically longer

## 5.8.0 (2026-09-04)
7 skill updates synced from internal source (changes since 2026-08-28), sanitized. +219 / −3 lines. 51 skills total.

### Quality & Verification
- `/review-impl` — **new Phase 1b: probe the worktree when the implementer was an agent.** Reading a diff tells you what changed, not whether it is right, and this phase is what turns a review that only reads into one that executes. Four beats: **fix the base first** — read the agent's actual base commit from its own log rather than from your idea of the integration branch's tip, because a worktree branched from an older commit makes every intervening commit read as the agent's own work; write probes in a scratch dir and **not** in the worktree, so the tree stays exactly as it will merge, each probe answering one behavioral question; **mutate what the agent's tests claim to pin** — copy the module aside, break the specific behavior a test names, and confirm the test goes red, because a test that stays green under mutation is not coverage; and run build/test/lint yourself, since a result the agent *reported* is not one you observed
- `/pre-merge-review` — a **Fix Application** phase, so the deliverable is a merge-ready branch rather than a findings list: verify each finding before fixing it, triage into apply / flag / outward-facing, fix on a branch cut from the reviewed commit with a regression test that fails against the unfixed code, then re-run the full pre-flight and report what was applied versus held. Plus two security patterns — a guard and the surface that resolves it drifting onto different cost bases, and an auth fence proven on one branch but never on the default or fallback path — and a note that a secret scanner needs base64url and UUID coverage alongside false-positive tuning

### Development Pipeline
- `/throwaway-script` — new **"grounding a claim"** section: the rule that a repro built from inputs you invented can only confirm your hypothesis, never falsify it, needs a mechanism, and this is it. One short script per claim, written to *disprove* that claim, run against the real source. Two surfaces — a standalone script for live external data, and a disposable probe test for the behavior of a project module, which needs the project's own resolution to import it. **Name the script after the claim it attacks, not the subject**: the name is the record of what you tried to break. Probe tests are disposable and must be deleted, prefixed so the set is batch-removable, because leaving one behind ships an unreviewed test. And gate the *document* on the scripts — commit a plan or decision doc only once every claim has had a script aimed at it and survived; a claim no script attacked is a hypothesis, so write it as one
- `/throwaway-script` — fixed a self-contradiction the skill had been carrying: the location table said to prefer the session scratchpad while the anti-patterns section twice prescribed a legacy temp directory instead. The table wins. The anti-pattern now names the real trap rather than prescribing it — on Windows the shell's `/tmp` and Node's `C:\tmp` are **different directories**, so a file written through one and read through the other fails with ENOENT
- `/write-plan` — a gate's `CHECK:` must name a command that **exists when the gate is claimed**. A lint that validates the oracle's *shape* cannot tell whether the binary or path resolves, so a phantom check passes lint and then fails, or is never run at all, at claim time. If the plan's own work creates the test, say so in the gate body and leave the evidence pending rather than inventing a script name and hoping. Also cross-references the intent handback below
- `/research-gate` — Phase 0 now also checks for a decided Intent Summary handed back from a prior interrogation session before dispatching any research agent. A remote or chat-surface session cannot continue the gate itself, so it leaves a durable record; not looking for it means re-deriving decisions someone already made

### Session Management
- `/grill-me` — a **chat-surface mode** (pace to one or two questions per turn when the surface is a phone or chat client rather than a terminal) and a **handback** section: paste the Intent Summary back in the same session, or, when the interrogation happened somewhere that cannot continue the work, write it to a durable file on a branch with a `proposed` / `decided` / `consumed` lifecycle so the next session can pick it up
- `/start-day` — two principles worth applying to any morning check. **A verifier's exit code can encode more than pass/fail**: when one code has several sources, read the printed counts and labels rather than treating non-zero as failure. And **silence-by-design needs its own staleness escalation** — a step that deliberately stays quiet on the common case needs a separate threshold, or a dead upstream source reads exactly like a quiet healthy one

## 5.7.0 (2026-08-28)
5 skill updates + 1 new skill synced from internal source (changes since 2026-08-21), sanitized. +210 / −12 lines. 51 skills total.

### Quality & Verification
- **NEW `/gh-repo-recon`** — read a GitHub repo you haven't cloned, through the API rather than a fetch. Six layers, outside-in: shape and file tree, ranged source reads, cross-repo code search, issues/PRs, **governance and security posture** (rulesets, branch protection, deploy keys, Actions permissions, merge attribution, Dependabot alerts — the layer with no local equivalent), and a blobless clone as the last resort for ancestry questions the API cannot express. Carries five traps worth the skill on their own: `mergeable` is UNKNOWN until the host computes it in the background, so **CI-green is not merge-ready**; a review verdict can be **stale-by-head and reads identically to an uncleared one** unless you compare its recorded head to the PR's current head; deleting a branch on merge can **silently close a PR stacked on it**; a code-search zero-result is weak evidence of absence (the index lags pushes); and a 200 response can be an auth login page rather than a success

### Development Pipeline
- `/research-gate` — **new Phase 0, before any research agent is dispatched: check whether someone is already building this.** An open PR on the topic is the cheapest constraint available and the only one that can make the whole gate unnecessary. The trap this closes: a file-level check on the target branch does NOT answer the question — an unlanded PR has none of its files on the branch it is headed for, so the file check reports "not built" for work that is nearly done and in review. Run both halves, and check every repo the feature could land in
- `/write-plan` — the same Step 0 overlap check before writing a single task, plus a new optional **Gate Ledger** pattern for plans where quiet incompleteness is costly. A `Verify:` line inside a task is prose nothing re-checks; it catches nothing when work is built four-fifths of the way and the last piece is simply never mentioned, because no completion claim was ever made to contradict. The ledger makes each independently-omittable outcome a gate with its own proving command, where a ticked box whose evidence still reads `pending` counts as unmet — so the ledger cannot be closed by editing a character. Four authoring rules included, the load-bearing two being **the check must be able to fail** (test it against a deliberately broken version first) and **never let a check accept a hand-supplied number as its own proof** — a check seeded with invented inputs can only confirm the hypothesis that produced it. Abandoned gates get marked with a reason rather than deleted, so the gap stays visible

### Reference & Conventions
- `/throwaway-script` — new **patch-script** pattern for mechanical source rewrites (a throwaway script that transforms a file, when the transformation itself is the unit of work rather than a dozen single-point edits), and the reason it needs a manual lint step: **a post-edit lint hook keyed to editor-tool calls cannot fire for a file written through `fs` from a shell-invoked process.** The edit lands with zero lint coverage, and a build does not close the gap — it catches syntax and types, never a lint-only rule. Same shape as any tool-matched hook a shell-level write slips past: the hook trusts the tool name, not the file's actual change. Also: gitignore the scratch dir you use, since a repo-local one is exposed to `git add -A` sweeping a leftover script into an unrelated commit

### Session Management
- `/session-notes` — **if you script any part of the close-out, have the script write the "this day is closed" marker itself.** A hand-written final step can be skipped with no trace: every artifact it was meant to certify can exist while the marker never gets written, so the next morning reports a close-out as still owed when it already happened. A script-written marker can refuse itself and name which earlier step failed, which is the only way "the checklist ran" becomes a claim you can trust
- `/start-day` — two additions. Sweep dead session worktrees *before* reading the overlap list, or the graveyard drowns the signal; a worktree survives cleanup for one of three reasons (the session was killed before its cleanup hook fired, an interrupted `add` left a locked tree that removal tooling refuses to touch, or the branch outlived the worktree and was rebuilt on resume), and a sweep is only safe unattended when it requires a clean tree and patch-level landing, not mere ancestry. Second: a PR whose checks sit at `action_required` belongs in the **blocked-on-you** bucket, not the agent-ready queue — some CI platforms hold runs for human approval whenever the PR came from a bot account, so the checks read pending or red while nothing is actually failing and no amount of agent effort clears it

## 5.6.0 (2026-08-21)
8 skill updates + 1 new skill synced from internal source (changes since 2026-08-11), sanitized. +755 / −186 lines. 50 skills total.

### Development Pipeline
- **NEW `/consult`** — get an independent second opinion on a **decision** (not a diff) from a second model or agent with its own repo access. The one rule: **transfer the question, not your context** — handing the consultant your reasoning chain anchors it on your conclusion, so the brief carries the question, constraints, options and evidence (labelled *ran it* / *inferred* / *recalled*), and your own recommendation goes last under a `SEALED` marker to be read only after the consultant has formed its view. A vs-neighbours table routes code diffs to review tooling and continuation of your own work to a handoff. Reading the verdict back: report it as theirs, treat disagreement as the finding, never average the two views
- `/cascade-orchestration` — new anti-pattern: **fan-out disguised as sequential dependency** — parallelizing stages that read each other's output re-feeds redundant context for no real concurrency; the session-notes row now reflects its sequential single-agent rewrite

### Quality & Verification
- `/pre-merge-review` — **audit the deploy targets, not just git.** A credential can hide from every repo-side scanner by never entering the repo: a file never `git add`ed is invisible to the secret-scan lint, the pre-push hook and the host's own scanning at once. Scan deploy targets directly for credential literals and list target-only files (source present on the target with no counterpart in git) — that is the blind spot the literals accumulate in. Never write a credential literal into a maintenance script, even temporarily; resolve through a helper that fails closed, and prefer no credential at all when a read-only path already answers the need. Rotation has a coupled blast radius when scratch copies share the live service credential — check what else shares it first. (Found live: five untracked throwaway scripts on a production share carrying the running service's database password since at least five months earlier)
- `/audit-components` — Props Consistency now **derives the render-site set fresh** instead of consulting a static table: a static list rots silently and a coverage gap reads as complete. Every capitalized JSX tag is a render site (not just a suffix pattern), derive against the remote branch rather than the local checkout, and report the derived count so partial coverage is visible

### Build Orchestration
- `/worktree-guard` — new **Bulk Cleanup** section: locked worktrees block both `remove` and `prune`; `gc.worktreePruneExpire` defaults to 3 months so a stale registration needs `--expire=now`; bulk-delete then a single prune beats one-at-a-time removal; a three-check "dirty ≠ real work" heuristic (`git cherry`, untracked-vs-`ls-tree` novelty, then history); `git worktree remove` never deletes the branch; `git fsck --connectivity-only` for corrupt registrations

### Session Management
- `/session-notes` — restructured around **two modes, and picking the right one is the whole cost story.** Checkpoint (append one block, one tool call) is the default and the only mode the assistant may choose on its own; full close-out runs only on explicit request — a repeated ask, the hour of day and a shipped feature are NOT escalation signals. A checkpoint does not discharge the feature-ship checklist; surface the debt in one line instead of pre-emptively spending the checklist. The seven full-close-out artifact steps moved to `references/close-out-artifacts.md` so a checkpoint never pays for them. New **conflict-marker precheck** before any shared-doc edit: `grep -c '<<<<<<<' "$FILE"`, resolve via `git diff :2:FILE :3:FILE`, abort-and-reset-from-remote as the fast exit — a pull-rebase helper is prevention, not detection, so run the grep even when using one. The old End-of-Session Review is now Mode B Step 0 (final state first)
- `/start-day` — Step 3 verifies yesterday's note was a full close-out and not just a checkpoint; Step 4 adds a memory-index size check (archive, never lossy-condense); Step 8.5 adds "retire what you ticked, not just check it" for derived pipeline views

### Skill Maintenance & Learning
- `/skill-audit` — new **Preflight: which tree are you auditing** — audit an exact tree, not a possibly-stale, dirty or ahead checkout; behind-count is not the gate; fall back to a detached worktree or a ref-grep, and abort rather than report from a stale tree. New **Check 7 (Externally-Synced Skills)** for skills consumed by an external system (attachment counts, export-description key, drift) and **Check 8 (Unaudited Extension Surfaces)** for the global skill/command tree that no repo lint sees (name collisions, hardcoded user paths, the Windows/Git Bash `$HOME` gotcha, clone drift). Artifacts are run-stamped with date+time and refuse to overwrite; removed the phantom `trigger-evals`/`trigger-results` listing no check produces
- `/wisdom` — optional **Step D: a background-agent fleet signal** as a third independent behavioral source (hook-derived instincts and transcript-derived usage reports only ever see the operator's own sessions). Task G matches by **subject, never by string** (key spaces coined independently never match literally), with two numeric guards (no trend from a short window; classify capacity failures out before judging health) and the "not-applied is not proof of absence" gotcha. New **Tier 4: global promotion** — per-item, only when the content names no repo-specific system, expected empty most weeks; a downstream automated consumer does not inherit a global-tree change

## 5.5.1 (2026-08-11)
Patch: the v5.5.0 frontmatter sweep missed a variant, and the check that cleared it was the reason.

- `/insight` — removed `user_invocable: true`, a **third spelling** of the no-op key (underscore, alongside the hyphenated `user-invocable` and a typo'd `user-invokable`). It is not a recognised field in any spelling
- `/skill-audit` — Check 0 now says to extract frontmatter keys with `^[A-Za-z_-]+:` and compare against the allowed set, rather than pattern-matching the expected key. A validator anchored on `^[a-z-]+:` skips the underscore form silently, so the check reports clean while the file is still wrong — which is exactly what happened between 5.5.0 and this patch

## 5.5.0 (2026-08-11)
3 skill updates synced from internal source (changes since 2026-08-09), plus a frontmatter correction applied across 28 skills, sanitized. +111 / −44 lines. No new skills (49 total).

### Intent & Design
- `/grill-me` — replaced "one question at a time" with the **design tree / frontier / rounds** model. The frontier is every decision whose prerequisites are already settled; ask that whole set in one round, numbered, each with a recommended answer, then recompute after the user answers. A question that depends on another still open in this round belongs to a later round. Rationale added: the tail of a grilling session is mostly easy questions, and one-per-turn spends the user's attention on ceremony instead of decisions. Also split **facts from decisions** — facts are never the user's job, a running lookup blocks only its own downstream questions, and the rest of the frontier is asked immediately. Question-format block added, with the caveat that a structured multiple-choice prompt fits only an all-closed-choice round; open-ended questions lose their value squeezed into fixed options. Credits the upstream `grilling` skill (MIT). Reframed "Question Branches" as the design tree rather than a walk order

### Skill Authoring
- `/skill-audit` — new **Check 0: Frontmatter Validity**, a deterministic inline parse run before the agent checks. Asserts documented keys, `name` matching the directory, and an invocation mode consistent with the body. Names the trap that survives every other check in the audit: **a field whose value equals the default is a no-op that reads as a restriction** — `user-invocable: true` restricts nothing, while `disable-model-invocation: true` is the field that hides a description from the model, and `user-invocable: false` is a third behaviour again. Guidance is report-don't-mass-fix, because *converting* a no-op to the field the author probably meant silently breaks any skill another skill invokes. Adds the "get the allowed key set from the harness docs, not from neighbouring files" rule, since a wrong key propagates by copy-paste
- **28 skills** — stripped the no-op `user-invocable: true` line (and one typo'd `user-invokable`) from their frontmatter. Zero behaviour change; the line restated the default. Removing it stops the plugin shipping 28 worked examples of a misleading pattern. The two skills using `user-invocable: false` — a real field with real effect — are untouched

### Session Management
- `/start-day` — bug close-out now checks whether the close **actually notifies the reporter**: notification is frequently opt-in, a tracker that once emailed on close may have been switched to silent, and the notify flag usually has to ride the same request that closes the record because many APIs reject a notify against an already-terminal ticket. Decide notify-vs-silent before running the close
- `/start-day` — **reconcile the overnight morning checklist, don't recite it.** Nothing auto-clears those boxes, and a dashboard rendering a status note verbatim shows a finished task as outstanding forever. Two failure modes to design against: nobody owns the note (fix by making ownership **state-scoped** — the worker owns it while running, the reviewer owns it once terminal), and prose is not a checkbox (a generator filtering on `[ ]` vs `[x]` is not cleared by writing "DONE" in the body)

## 5.4.0 (2026-08-09)
9 skill updates synced from internal source (changes since 2026-07-17), sanitized. +319 / −10 lines. No new skills (49 total).

### Quality & Verification
- `/pre-merge-review` — added Convention Audits (grep for the ABSENCE: presence sweep minus population sweep; if no lint owns it, the deliverable is a lint wired into CI, not a findings list); added Test-Validity Checks — a new rejection path needs accept-side tests or the overreach is invisible, a regression test must be shown to FAIL on unfixed code (synthetic per-listener events fake a bubbling keypress and pass against the bug), a runner can report green having run none of the relevant tests, blocking→async API swaps change global event delivery, and `\b` before a digit is a no-op guard
- `/schema-check` — added Check Whether "Dev" and "Prod" Are Actually the Same Database (a `*-dev` database wired only as the preview binding never activates, so a migration is a production change with no rehearsal — split additive-now from destructive-later, probe preconditions, apply via the migration runner so the tracker is recorded); added Production Write Operations (one-off fix vs repeatable backfill, probe → write → re-SELECT verify, `--dry` before `--apply`)

### Build Orchestration
- `/worker-build` — added A Worker Deploy IS a Production Release (single deployment from any branch; "inert until deployed" is a wrong mental model; release branch sits behind live until the merge); added the shared-module resolution trap to bulk redeploy — a bare import added to a shared module resolves from *shared's* location and breaks every consuming worker's deploy while builds, lint and tests stay green (only a deploy or `--dry-run` can see it)
- `/deploy-all` — flagged that worker deploys have no dev/prod distinction, unlike the paired project deploys in the same run

### Session Management
- `/start-day` — added Workspace Integrity (workspace dirs / dependency tree vanishing while the index stays clean; a file count cannot see a partial prune; a gutted package is not repaired by a plain install) and In-Flight Overlap Check (route new work to distinct topics; cross-check the user's stated goals against active branch topics); automated the provable half of the landed-state guard, with the caveats that it needs a citable token and that an unrun detector equals no detector; added prefer-one-aggregate-endpoint over N per-queue calls, route infra alerts into the same log, and an Open Bug Reports step (lead with SLA-overdue and critical/high; a commit reference is evidence, not proof)
- `/session-notes` — added the inline fallback when the Agent tool is unavailable (the mandatory list is OUTPUTS, not subagents; log it as success, not partial); added Route by TYPE for friction ledgers (process frictions only — a ledger that absorbs every technical gotcha drowns its own signal) and fail-closed keyed ingest, with the corollary that you must write learnings in the parseable shape
- `/insight`, `/triage-ideas`, `/session-notes`, `/start-day` — corrected the Obsidian binary auto-detect: `$USER` is EMPTY in the Bash tool on Windows, so a bare `$USER` builds `/c/Users//AppData/...` and reads as "not installed" rather than as a broken path

### Reference & Conventions
- `/throwaway-script` — added the bare-import trap (a scratchpad script never reaches the repo's `node_modules`, so a bare specifier dies with `ERR_MODULE_NOT_FOUND` — it looks like a missing dependency and isn't; fix by moving the script into the repo, never by installing into a shared tree) and reframed the location table around a session scratchpad default

## 5.3.0 (2026-07-17)
18 skill updates synced from internal source (changes since 2026-06-23), sanitized. +206 / −11 lines. No new skills (49 total).

### Development Pipeline
- `/research-gate` — added Scratchpad HTML Discovery Page pattern for stakeholder scoping sessions
- `/write-plan` — expanded living-plan-doc conventions (re-read to recover scope, progressive edits, sub-track forking); added "read both implementations before designing a shared core across parallel worktrees"
- `/cascade-orchestration` — added Seed Agents With Known Hub Paths (name shared hub files up front in fan-out prompts)

### Build Orchestration
- `/deploy-all` — ASCII-only commit messages (dash-parsing CI failure), full-redeploy-after-any-secret-change, verify-production-branch safety bullet
- `/worker-build` — added Business-Logic E2E Verification section (seed → trigger → verify → cleanup beyond deploy-health checks)
- `/worktree-guard` — added Post-Merge Teardown (immediate cleanup + periodic hygiene audit), Sibling Worktrees (per-concurrent-session isolation: create/bootstrap/teardown), shared-hub "keep worktree" conflict rule

### Quality & Verification
- `/pre-merge-review` — added mass-assignment / path-traversal / SSRF checks to Profile A; shared-database-across-environments migration guard in Scalability
- `/schema-check` — added Profile the Data Before Designing a Data Feature (read-only SELECT battery); Prefix-LIKE Index Is Often a No-Op (confirm with EXPLAIN QUERY PLAN)
- `/webapp-testing` — added Server-Generated HTML Template → PNG verification workflow
- `/data-reconciliation` — added snapshot-before-destructive-fix rule (rollback artifact before DELETE/UPDATE)

### Design
- `/frontend-design` — added Collapsible Groups (Expand/Collapse all) pattern; Aligning an Existing Component to the Design System audit loop

### Session Management
- `/start-day` — batched shell calls, `git pull --rebase --autostash` + regen-file conflict recipe, landed-state guard (verify memory claims against live git/CI), skip-if-already-ran wisdom freshness check
- `/session-notes` — derived/materialized backlog files: update sources and regenerate, never hand-edit; route recurring friction into a structured append-only log
- `/insight` — replaced broken frontmatter-write subcommand workaround with embedded-YAML-block-in-create + verify-by-read

### Skill Maintenance & Learning
- `/skill-audit` — explicit `model:` pinning guidance for dispatched check agents
- `/skill-creator` — External CLI dependencies: verify third-party subcommands exist in the installed version before documenting them
- `/wisdom` — Freshness reuse (skip re-running skill-audit if a <7-day result exists); Stamp the run-log at end of Phase 3

### Reference & Conventions
- `/throwaway-script` — added Execution section (`node --check` syntax gate + deterministic-marker bracketing); Cache/KV inspection script shape

## 5.2.0 (2026-06-23)
16 skill updates synced from internal source + 3 new skills (46 → 49 total), sanitized. +661 / −380 on updated skills, plus ~1,900 lines of new skill/reference content.

### New Skills
- `/handoff` (Session Management) — write a disposable session-handoff doc to OS temp so a fresh session/agent can continue one in-flight task slice without re-deriving context
- `/design-showcase` (Design) — build a side-by-side visual comparison of 3–7 design variants for a component/view as a self-contained HTML showcase, then pick a direction before implementing
- `/design-reverse-engineer` (Design) — reverse-engineer a design system from a URL (typography, palette, spacing, components, micro-interactions) into a Claude-ready design spec

### Development Pipeline
- `/grill-me` — added Project Glossary section (read/challenge/sharpen project terms; commit glossary updates alongside the feature)
- `/research-gate` — added Analog Feature Recon section (naming-variant sweep, full-stack read in order, plan with explicit reuse/divergence callouts)
- `/write-plan` — added User Flow diagram section, full Agent Orchestration Spec (file-ownership map, stage design, model + merge-order assignment, guardrails), Execution Modes A/B/C, expanded Plan Quality Checklist
- `/review-impl` — Phase 1 dispatches sonnet (mechanical) + skip rule when the orchestrator built the impl in-session; agent prompts moved to `references/review-checklists.md`; Phase 4 restructured (deterministic e2e-verify runner first, then design-judgment agent on what it can't score); expanded Agent B state/timing/race + refactor checklist
- `/cascade-orchestration` — added "dispatch without an explicit `model:`" anti-pattern row

### Build Orchestration
- `/worker-build` — added CF API token section (OAuth-token extraction pattern, placeholders), Bug-Class Sweep section, improved cron numeric-DOW caveat

### Quality & Verification
- `/pre-merge-review` — added Vibe-Coded Pre-Launch Checklist, Diff-Level Review Pass, "scale the fan-out to the diff" guidance, Component-Deletion & CSS-Graduation discipline, Audit Grep Pack, Refactor/Sweep/Fix-Batch discipline
- `/schema-check` — added Migration Check section (migrations as canonical schema docs, tracked-apply vs `d1 execute` decision tree, destructive-migration exception)
- `/webapp-testing` — added chrome-devtools MCP recovery section, "behind another auth" decision branch, UI Label Audit; created `references/iteration-loops.md` + `scripts/test-local.js`

### Design
- `/frontend-design` — added multi-series chart legend enforcement + color-aware tooltip example, Modal component pattern, CSS pattern audit

### Session Management
- `/start-day` — added 14-day window guard with older-rollup, Pipeline & Plan of Attack (blocked-on-you / agent-ready / needs-scoping buckets), usage-insights reminder before the weekly wisdom check
- `/session-notes` — added incremental-append preference (token economy), Update Project Frontmatter step, sonnet routing
- `/insight` — added p75 (not mean) RUM guidance with nearest-rank SQL, error-trend hot-spot surfacing

### Skill Maintenance & Learning
- `/skill-audit` — added evidence rule (exact-line quoting, hallucination-drop policy, Grep-vs-Explore dispatch)
- `/wisdom` — added usage-signal subsystem (`ingest-usage.mjs` + Phase 1 Step C + Phase 2 usage cross-reference with corroboration/coverage/novel-friction), 2 safety rules

### Reference & Conventions
- `/model-selection` — added the full model stack table, effort mechanics, pre-tiered agents (`routine` / `critical-reviewer`), workflows section, updated routing matrix; generic model-name placeholders

## 5.1.0 (2026-05-14)
27 skill updates synced from internal source, sanitized to match v5.0.0 precedent. +772 / -205 lines.

### Development Pipeline
- `/research-gate` — added Persona block (scout mindset, anti-premature-commitment), new State/Timing/Race Hunt 5th agent, Implementation Boundaries block (ALWAYS/ASK/NEVER) in Phase 2 output template
- `/write-plan` — added Vertical Slicing section with good/bad examples, expanded State/Timing/Race Audit table (12 hazard rows), Always/Ask/Never carry-forward checklist item
- `/review-impl` — added full Persona block, new Phase 4c (Mutation Audit / Agent F) + Phase 4d (Write Cycle Test / Agent G), expanded Agent B with State/Timing/Race checklist
- `/grill-me` — tightened data-source question branch (generic DB/API/cache pattern)
- `/cascade-orchestration` — updated research-gate / review-impl agent counts (4→4-5, 3→3-7)
- `/debug-collaborate` — generalized React fiber-walk field-name example

### Build Orchestration
- `/worker-build` — added numeric-DOW caveat (named-days-only rule, `MON-FRI`/`MON`/`TUE` requirement), bulk-redeploy pattern, `node --check` syntax-check pattern, cron trigger re-registration recipe
- `/propagate-feature` — added Pre-Edit Divergence Check + CSS File Mapping subsection
- `/deploy-all` — added source directory gotcha warning

### Quality & Verification
- `/verify-complete` — added 2 new recipes: Shared-component scope claim + RBAC/permission claim (now 10 recipes)
- `/pre-merge-review` — added soft-default recommendation for 3+ project commits, two new SQL discipline rules (don't repurpose semantic tables; D1 write counter discipline), Section 5b A11y onClick guidance
- `/env-audit` — added CF Access AUD-per-app pattern, `wrangler secret put` redeploy gotcha
- `/audit-components` — added UI Label Audits section with charAt-fallback gotcha
- `/data-reconciliation` — added Phase 0 Identifier Probe (probe-before-fanout pattern), Verification Tooling patterns, identifier ambiguity + WHERE filter drop + record absorption added to Common Root Causes
- `/frontend-design` — added tactical patterns: unstable array deps + AbortController infinite loop, CSS shorthand vs longhand override, flex scroll chain requires every ancestor flex, CSS pattern audit before adding styles, modal overlay-click Pattern 1 vs Pattern 2
- `/schema-check` — placeholders for KV namespace ID and DB names

### Session Management
- `/start-day` — added Step 8 (Event Log Review with D1 query example), Step 9 (Friday Wisdom Check)
- `/session-notes` — `property:set` bug workaround (Obsidian 1.12.7 silent no-op), generalized vault paths
- `/insight` — added RUM/web-vitals section with threshold table
- `/triage-ideas` — added Roadmap.md scaffolding template

### Skill Maintenance & Learning
- `/skill-audit` — Check 6 uses auto-detecting CLI (no `CLAUDE_PROJECT_DIR` prefix needed), added SKILL.md Artifacts section
- `/evolve` — auto-detect project-root, Windows headless spawn improvement, 3 scripts updated (git-based project root resolution, direct `node cli.js` spawn, improved path derivation)
- `/wisdom` — tiered-approval architecture (Tier 1/2/3) with safety note and `status` schema table

### Reference & Conventions
- `/model-selection` — generic skill-type categories table
- `/throwaway-script` — replaced project-specific examples with generic cloud-API-probe + OAuth-token + database-probe shapes

### Misc
- `/html-slides` — generic slide-output default path, removed brand-color specifics
- `/worktree-guard` — generic API handler files in conflict patterns

### Skipped (already current after v5.0.0 sanitization)
- `webapp-testing`, `docx`, `full-stack-build`, `persistent-issue`, `deep-root-cause`, `full-stack-trace`, `isolation-test`, `temporal-forensics`, `regression-bisect`, `skill-creator`, `pdf`, `xlsx`, `mcp-builder`, `internal-comms`, `algorithmic-art`, `canvas-design`, `slack-gif-creator`, `theme-factory`, `web-artifacts-builder` — no behavioral changes since v5.0.0; existing sanitized versions remain current

## 5.0.0 (2026-04-27)
- Added `/model-selection` — per-agent model dispatch guide (Sonnet floor, Opus for critical review, effort-tier ladder)
- Added `/throwaway-script` — pattern for one-shot `.mjs` Node scripts that need `.env` secrets (location, ESM form, Windows path quirks)
- Major rewrite of `/verify-complete` — 8 per-claim-type verification recipes (deploy / CI / migration / cron / UI / checklist / schema / multi-item)
- Major additions to `/webapp-testing` — CF Access cookie-injection bypass, UI label audit + visual verification, RBAC Playwright pattern, bootstrap admin short-circuit gotcha
- Added Cron Trigger Verification section to `/worker-build` — silent-stuck gotcha, `modified_on` check, wipe-then-readd remedy, OAuth token expiry
- Updated `/deploy-all` — Monitor tool preferred over `gh run watch`, Opus-max guidance
- Major additions to `/frontend-design` — full design system stack (CSS tokens, Tailwind v4 `@theme inline`, shadcn/ui, theme system, anti-patterns)
- Updated `/pre-merge-review` — pre-flight validation, live endpoint testing, expanded SQL/migration discipline (NULL-distinct, ON CONFLICT)
- Updated `/session-notes` — Feature-Ship Checklist contract, MANDATORY agent dispatches, expanded help-content + skill-usage tracker steps
- Updated `/audit-components` — pre-edit consumer scan, post-edit completeness + re-grep verification
- Updated `/cascade-orchestration` — multi-project deploy-time smoke pattern
- Updated `/debug-collaborate` — React fiber walking for state inspection
- Updated `/worktree-guard` — 6-step worktree agent cherry-pick lifecycle
- Renamed `Reference & Conventions` category in manifest
- Total: 46 skills

## 4.2.0 (2026-04-06)
- Added .gitattributes to silence CRLF warnings
- Added CHANGELOG.md with full version history
- Added Quick Start section to README
- Added categories to manifest.json for skill discoverability
- Moved scripts/ into skills/evolve/scripts/ (evolve-specific, not general infra)
- Fixed missing YAML frontmatter on debug-collaborate and html-slides
- Removed internal company references from html-slides
- Updated GitHub repo description
- Updated installation docs for new structure

## 4.1.0 (2026-04-06)
- Added `/wisdom` skill — weekly knowledge review that cross-references evolve instincts against CLAUDE.md and skills
- Enhanced `/evolve` — full setup guide, two-directory architecture docs, instinct status lifecycle, Windows `windowsHide` fix
- Enhanced `/skill-audit` — added Check 6 (Learning Pipeline Health), generalized for public use
- Enhanced `/start-day` — Friday `/wisdom` prompt
- Renamed manifest from `agent-team-skills` to `shareable-skills`

## 4.0.0 (2026-04-05)
- Added continuous learning pipeline (`/evolve` + observation scripts)
- Added `/html-slides` — one-shot presentation slides from a single prompt
- Added observation hook scripts (`observe.js`, `observer-analyze.js`, `instinct-cli.js`)
- Total: 43 skills

## 3.0.0 (2026-04-04)
- Added 13 new skills: `/full-stack-build`, `/propagate-feature`, `/worker-build`, `/deploy-all`, `/worktree-guard`, `/verify-complete`, `/pre-merge-review`, `/schema-check`, `/env-audit`, `/audit-components`, `/webapp-testing`, `/data-reconciliation`, `/frontend-design`
- Updated 15 existing skills with generalized content
- Total: 41 skills

## 2.0.0 (2026-04-03)
- Added 11 new skills: `/pdf`, `/docx`, `/xlsx`, `/mcp-builder`, `/internal-comms`, `/web-artifacts-builder`, `/algorithmic-art`, `/canvas-design`, `/slack-gif-creator`, `/theme-factory`, `/debug-collaborate`
- Total: 28 skills

## 1.0.0 (2026-04-01)
- Added 6 meta-development skills: `/session-notes`, `/start-day`, `/insight`, `/triage-ideas`, `/skill-audit`, `/skill-creator`
- Total: 17 skills

## 0.1.0 (2026-03-30)
- Initial release — 11 generalized Claude Code skills
- Development pipeline: `/grill-me`, `/research-gate`, `/write-plan`, `/review-impl`, `/cascade-orchestration`
- Diagnostic escalation: `/persistent-issue`, `/deep-root-cause`, `/full-stack-trace`, `/isolation-test`, `/temporal-forensics`, `/regression-bisect`
