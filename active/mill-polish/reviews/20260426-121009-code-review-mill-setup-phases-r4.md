# Review: mill v2 housekeeping: fix, cleanup, and convenience — mill-setup-phases

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: mill-setup-phases
date: 2026-04-26
```

## Findings

### [NIT] Module docstring overpromises on outside-marker content
**Location:** `plugins/mill/scripts/_gitignore.py:1-30` (module docstring)
**Issue:** Docstring says "Outside-marker content is NEVER modified" but `upsert` silently drops any content that appears after the END marker — `prefix = existing[:start_idx]` discards everything from START onward, including a user-added post-END line. Plan spec says "at end of file" so this is intentional design, but the docstring overstates the guarantee and could mislead future callers.
**Fix:** Narrow the docstring: "Content appearing before the marker block is never modified; the block is always maintained at the end of the file."

### [NIT] Semver sort is lexicographic, not version-aware
**Location:** `plugins/mill/templates/shortcut-wrapper.py:18-24`
**Issue:** `sorted(..., key=lambda d: d.name, reverse=True)` uses string comparison. `"1.9.0" > "1.10.0"` lexicographically, so a patch/minor version >= 10 would be ranked lower than it should be.
**Fix:** `key=lambda d: [int(x) for x in d.name.split(".") if x.isdigit()]` (or `packaging.version.Version` if available); the sort is correct for single-digit semver components only.

## Verdict

APPROVE
Both cards satisfy all plan requirements; two minor documentation/sort NITs are the only findings.