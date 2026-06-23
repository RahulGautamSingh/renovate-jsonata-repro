# renovate-jsonata-repro

Single reproduction repo for the JSONata custom-manager auto-replace bugs tracked across
discussions #34567, #36461, #36967 and #38252, plus the `autoReplaceStringTemplate` gap
that **PR #43535** fixes.

Each case is one dependency file scoped to one custom manager in [`renovate.json5`](./renovate.json5).
Run Renovate from the PR branch against this repo and confirm every case produces the
**expected** write-back.

## Cases

| # | File | Discussion | Datasource | Bug it reproduces |
|---|------|-----------|------------|-------------------|
| 1 | `case-01-helm/values.yaml` | #34567 | docker | value + digest in separate tokens; digest never replaced (`currentDigest not found in string to replace`) |
| 2 | `case-02-image-list/images/app.yaml` | #34567 | docker | registry+repository joined to packageName; `Digest is not updated` |
| 3 | `case-03-helmfile/helmfile.yaml` | #34567 | docker | value and digest combined in one `tag: "<value>@<digest>"` token |
| 4 | `case-04-multi-dep/deps.json` | #34567 | docker | several deps each with value+digest; second dep's digest fails |
| 5 | `case-05-github-releases/artifacts.json` | #36461 | docker¹ | canonical case: JSON array, value + digest updated together |
| 6 | `case-06-git-refs/git-deps.yaml` | #36967 | git-refs | digest-only update; `currentValue` is the branch, must not be the replace anchor |
| 7 | `case-07-bazel/MODULE.bazel` | #38252 | (native bazel) | `git_override` digest-only update — the regression PR #38066 introduced |
| 8 | `case-08-bc-app-json/app.json` | #34567 / **#43535** | nuget² | `autoReplaceStringTemplate` is propagated and applied so a 3-part value is reshaped to 4-part |

¹ #36461 was originally reported with `github-releases`, which doesn't emit a digest to
replace. To make it actually run, this case uses `docker` (same code path: simultaneous
value+digest update).

² Uses the public Business Central NuGet feed
(`pkgs.dev.azure.com/dynamicssmb2/DynamicsBCPublicFeeds`). If that feed/package is
unavailable, swap in any public NuGet package whose latest version is 3-part to still
exercise the template.

## Expected results

Cases 1–7 are the **already-merged** digest fixes (#38066 → #38308 → #42840). They must
all update *both* the value and the digest (case 6/7: the digest/commit) without
`currentDigest not found` / `Digest is not updated` / `update failure`.

**Case 8 is what PR #43535 fixes.** NuGet normalizes `27.0.0.0` → `27.0.0`. Without the
PR, `autoReplaceStringTemplate` is silently ignored and Renovate writes:

```diff
-      "version": "26.0.0.1"
+      "version": "27.0.0"        # ❌ 3-part, BC compiler rejects
```

With the PR, the template `{{replace "^(\d+\.\d+\.\d+)$" "$1.0" newValue}}` re-appends `.0`:

```diff
-      "version": "26.0.0.1"
+      "version": "27.0.0.0"      # ✅ 4-part
```

(4-part versions with a non-zero revision are left untouched by the template.)

## How to run

From the PR branch checkout of renovate, build it, then dry-run against this repo using
the `local` platform:

```bash
# in your renovate checkout (branch fix/jsonata-auto-replace-string-template)
pnpm build

# then, from this repo:
cd /path/to/renovate-jsonata-repro
LOG_LEVEL=debug \
  RENOVATE_CONFIG_FILE=renovate.json5 \
  node /path/to/renovate/dist/renovate.js --platform=local --dry-run=full
```

`--dry-run=full` prints the would-be file edits without pushing. Search the log for each
`packageFile` and confirm the patched content matches the **Expected results** above. The
absence of `currentDigest not found in string to replace` and `Digest is not updated`
confirms cases 1–7; the `27.0.0.0` write-back confirms case 8.

> The stale `commit:` hashes in cases 6 and 7 are placeholders — Renovate replaces them
> with the current branch head regardless of value.
