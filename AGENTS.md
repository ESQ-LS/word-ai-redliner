# Codex review instructions

## Independent Codex code review

Review the proposed diff against its base and applicable repository guidance. Report concrete, actionable regressions introduced by the change, with severity, affected location, impact and a practical correction. Prioritize security, confidentiality, data integrity, compatibility, and material correctness; avoid stylistic or speculative findings. Do not modify code, resolve findings, approve or merge PRs as part of review. A review receipt is not a passing CI check, formal approval, or proof of deployment; identify any material validation gap without claiming tests were run.

- Flag changes that lose authored document text, formatting, tracked revisions, comments or bookmarks, or apply asynchronous results to a stale or incorrect Word range.
- Flag new external document-content transfers, credential exposure or sensitive logging; preserve explicitly configured backend boundaries and require synthetic fixtures for regression tests.
