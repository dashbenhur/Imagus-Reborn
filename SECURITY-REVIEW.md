# Imagus Reborn security review runbook

Use this branch to rerun the data-exfiltration and malware-capability review against any source commit. The [2026-12-22 baseline](security-review/baseline-0d2e156.md) records what was observed at `0d2e1569a67ba4a4ab463d14a43e1e09dd8b5bc4`. It is historical evidence, not a verdict on later source, remote rules, or published packages. Use the [report template](security-review/report-template.md) for each new run.

## 1. Select and record the source revision

Keep `security-review` as a single documentation commit above the source being reviewed. Save new reports outside this branch or on a separate reporting branch so they do not get replayed as part of the reusable review setup.

Start with a clean worktree. Confirm the top commit is the documentation-only overlay before using its parent as the old base:

```sh
git switch security-review
git status --short
git log -1 --oneline
git diff --name-only HEAD^ HEAD
```

To move only the overlay to another commit, replace `TARGET_SHA` with the actual commit ID (do not run this with changes in the worktree):

```sh
git rebase --onto TARGET_SHA security-review^ security-review
git rev-parse HEAD^
git diff --name-only HEAD^ HEAD
```

`HEAD^` must equal the selected source SHA, and the overlay diff must contain only audit documentation. If a conflict involves application code or you cannot confirm a documentation-only overlay, stop and use `git rebase --abort` if the rebase is in progress. Rebasing rewrites branch history; it does not update the published branch automatically.

Compare the last reviewed **source** SHA (use the baseline SHA for the first rerun) with the new source. Comparing endpoints this way works even if one is not an ancestor of the other. Check renamed, added, and removed files, not just `src/`:

```sh
git diff --find-renames --name-status LAST_REVIEWED_SHA HEAD^
git diff --find-renames LAST_REVIEWED_SHA HEAD^
```

Review the affected code in context, including unchanged callers and privilege boundaries. If the prior commit is unavailable, the diff is too broad, or the layout has changed substantially, do a full static pass rather than treating unmatched paths or an empty search as evidence of safety.

## 2. Review source before executing it

| Area | Evidence to collect |
| --- | --- |
| Permissions and entry points | Find all manifests and browser-specific variants. Compare required and optional permissions, host matches, incognito handling, content/background scripts, frame scope, browser execution worlds, CSP, and externally reachable messages. Trace message handlers to downloads, tabs, history, storage, network, and script APIs; check sender and input validation. |
| Outbound data | Trace requests in both directions: from network sinks back to their inputs and from sensitive sources to their destinations. Include fetch/XHR, sockets, beacons, redirects, browser APIs, resource loads (images, CSS, media, frames), URL rewriting, and requests initiated by rule code or bundled libraries. For each meaningful flow, record the initiator, trigger/default, data sent, destination, and credentials/referrer behavior. Flag new destinations, automatic sends, and any page content, keys, URLs, settings, or identifiers that cross a trust boundary. |
| Execution and updates | Trace install, first run, scheduled and manual updates, user imports, and retained local rules from fetch/read to parse, validation, storage, and execution. Check signatures/pinning, changes to `Function`/`eval`/script registration, remote response execution, rule scope, and access to page state or privileged extension messages. Verify settings both with fresh storage and with rules already cached. |
| Collection and persistence | Inspect form/keyboard/clipboard handling, main-world page-state access, history lookups, DOM observers, downloads, alarms, and local/session/sync storage. Identify what data is retained, forwarded, or uploaded and whether user action is required. |
| Build and dependencies | Check scripts, lifecycle hooks, lockfile/dependency changes, vendored/minified bundles, and packaging inputs. Investigate unexpected generated files, endpoints, encoded blobs, or post-build modifications. Verify library provenance or artifact parity only when you actually compare against a known source or release. |

Start from the actual files and entry points in the target revision. Paths in the baseline are examples, not an exhaustive file list. Searches locate candidates; read the callers and payloads before drawing conclusions. Do not run dependencies, builds, or rule code as part of this initial pass.

## 3. Recheck the baseline and the rule feed independently

- Assign a disposition to the executable remote-rule channel, first-run fetching, the unrestricted page-state bridge, and raw iframe key forwarding: `unchanged`, `fixed`, `regressed`, or `not verified`, with source evidence. Recheck expected disclosure from media preloads, credentialed downloads, “Send To,” and optional third-party APIs rather than assuming old defaults still hold.
- Compare bundled rules and executable fields in Git. Separately identify the default remote URL and any changes to configured endpoints or update behavior. If reviewing a live feed, retrieve the expected URL as **data only** and record retrieval time (UTC), the effective URL, content hash (label the algorithm), and rule count. Review the changed executable fields and destinations when a prior snapshot is available. Never execute feed contents to inventory them. If network access or an older snapshot is unavailable, state what was not verified.
- Recheck remote feeds even when there are no source changes: a mutable URL can serve different code without changing the extension. Keep bundled rules, fetched feed, and installed/cached rules distinct in the report. A parse or inventory alone is not a safety verdict.

## 4. Validate in isolation, when useful

After static triage, use a disposable environment and a fresh browser profile with no real accounts, history, or secrets. Start with local fixtures and block unexpected outbound traffic; exercise authorized endpoints only as needed. Observe network activity from the page, extension background, and media player during fresh install, preview/preload, update/import, iframe shortcut input, and user-initiated download/share actions as relevant. Use synthetic text and URLs. Record what was run, what was observed, and what was skipped. Stop if unexplained sensitive egress or suspicious code is found; preserve only redacted evidence and investigate before proceeding. Never record real credentials or tokens in a report.

## 5. Publish a scoped result

Create a fresh report from the template. Include the exact source SHA, comparison SHA, reviewed artifacts and feed hash, material outbound flows, finding dispositions, and remaining unknowns. Link findings to files and line ranges at the reviewed revision. Separate observed data disclosure, demonstrated capabilities, and hypothetical abuse; state explicitly when no runtime traffic was captured. A completed run accounts for each baseline finding and the changed trust boundaries without claiming more than the evidence supports.
