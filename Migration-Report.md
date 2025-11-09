# Bitbucket to GitHub Migration Report

**Migration Date:** 2025-11-07 14:14:45
**Source:** Bitbucket `kloostermannerflab/falcon-behavior-extensions`
**Destination:** GitHub `falcon-eyrie/falcon-behavior-extensions`

## Executive Summary

- **Total Issues Migrated:** 1
  - Real Issues: 1
  - Placeholders: 0
- **Total Pull Requests Processed:** 3
  - Migrated: 3
  - As GitHub PRs: 1
  - As GitHub Issues: 2
- **Total Attachments:** 0

## Table of Contents

1. [Issues Migration](#issues-migration)
   - [Issue Types](#issue-types)
2. [Pull Requests Migration](#pull-requests-migration)
3. [Milestones](#milestones)
4. [User Mapping](#user-mapping)
5. [Attachment Handling](#attachment-handling)
6. [Link Rewriting](#link-rewriting)
7. [Migration Statistics](#migration-statistics)

---

## Issues Migration

**Total Issues:** 1

| BB # | GH # | Title | Reporter | State | Kind | Comments | Attachments | Links | Remarks |
|------|------|-------|----------|-------|------|----------|-------------|-------|---------|
| [#1](https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/issues/1/behavior-estimator-based-on-posterior) | [#1](https://github.com/falcon-eyrie/falcon-behavior-extensions/issues/1) | Behavior estimator based on posterior likelihood | marine chaput | new | bug | 0 | 0 | 0 | - |

### Issue Types

**Unique Issue Types Found:** 1

**Issue Types:**

- **bug**: 1 issues

**Issue Type Mapping Summary:**

- **Using native GitHub issue types:** 1 issues
- **Using labels (fallback):** 0 issues
- **No type specified:** 0 issues

**Successfully mapped to native GitHub types:**

- **bug** (1 issues) → GitHub type **Bug**

**Note:** Use these types in your `issue_type_mapping` configuration to map to GitHub issue types.

---

## Pull Requests Migration

**Total Pull Requests:** 3

| BB PR # | GH # | Type | Title | Author | State | Source → Dest | Comments | Links | Remarks |
|---------|------|------|-------|--------|-------|---------------|----------|-------|---------|
| [PR #1](https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/pull-requests/1) | [Issue #2](https://github.com/falcon-eyrie/falcon-behavior-extensions/issues/2) | Issue | BehaviorZMQ processor | marine chaput | MERGED | `behaviorZMQ_pro` → `master` | 23 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #2](https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/pull-requests/2) | [Issue #3](https://github.com/falcon-eyrie/falcon-behavior-extensions/issues/3) | Issue | follow the modification of the datatype ... | marine chaput | MERGED | `follow_datatype` → `develop` | 5 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #3](https://bitbucket.org/kloostermannerflab/falcon-behavior-extensions/pull-requests/3) | [PR #4](https://github.com/falcon-eyrie/falcon-behavior-extensions/pull/4) | PR | Speed threshold processor | marine chaput | OPEN | `speed_threshold` → `master` | 5 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |

---

## Milestones

No milestone data available.

---

## User Mapping

**Total Users Processed:** 10
  - Successfully Mapped: 5
  - Failed Mappings: 5

| Bitbucket User | GitHub User | Success | Timestamp | Reason |
|----------------|-------------|---------|-----------|--------|
| Davide Ciliberti | dcili | ✅ | 2025-11-07 14:14:45 | Mapped successfully |
| Fabian Kloosterman | fkloosterman | ✅ | 2025-11-07 14:14:45 | Mapped successfully |
| fkloosterman | fkloosterman | ✅ | 2025-11-07 14:14:45 | Mapped successfully |
| Fabian | fkloosterman | ✅ | 2025-11-07 14:14:45 | Mapped successfully |
| Hugo Bohy | N/A | ❌ | 2025-11-07 14:14:45 | No GitHub user found or invalid mapping |
| James Collier | N/A | ❌ | 2025-11-07 14:14:45 | No GitHub user found or invalid mapping |
| Luca La Fisca | N/A | ❌ | 2025-11-07 14:14:45 | No GitHub user found or invalid mapping |
| Unknown (deleted user) | N/A | ❌ | 2025-11-07 14:14:45 | No GitHub user found or invalid mapping |
| marine chaput | MarineChap | ✅ | 2025-11-07 14:14:45 | Mapped successfully |
| thpar | N/A | ❌ | 2025-11-07 14:14:45 | No GitHub user found or invalid mapping |

### Recommendations for Failed Mappings

For users that failed to map:
- Verify that the GitHub user exists and is spelled correctly in the mapping configuration.
- Check if the user has a GitHub account and update the mapping accordingly.
- For account IDs, ensure they are resolved to usernames via API lookup.
- Consider manual intervention: Create GitHub accounts or update mappings in the configuration file.

---

## Attachment Handling

No attachment data available.

---

## Link Rewriting

**Total Links and Mentions Processed:** 4
  - Successfully Rewritten: 4
  - Failed Rewrites: 0

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #1 Comment #11 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #1 Comment #13 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #1 Comment #16 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #1 Comment #17 |

---

## Migration Statistics

### Issues

- Total issues processed: 1
- Real issues: 1
- Placeholder issues: 0
- Open issues: 1
- Closed issues: 0
- Total comments: 0
- Total attachments: 0

### Pull Requests

- Total PRs processed: 3
- Migrated as GitHub PRs: 1
- Migrated as GitHub Issues: 2
  - Due to merged/closed state: 2
  - Due to missing branches: 0
- Total PR comments: 33

### Pull Request States

- MERGED: 2
- OPEN: 1

---

## Notes

- All issues maintain their original numbering from Bitbucket (with placeholders for gaps)
- Pull requests share the same numbering sequence as issues on GitHub
- Merged/closed PRs were migrated as issues to avoid re-merging code
- Original metadata (dates, authors, URLs) are preserved in issue/PR descriptions
- All comments include original author and timestamp information
**Migration completed:** 2025-11-07 14:14:45

---

*This report was automatically generated by the Bitbucket to GitHub migration script.*