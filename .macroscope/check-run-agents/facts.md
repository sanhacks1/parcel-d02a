---
title: Repo Facts
model: claude-opus-4-8
tools:
  - github_api_read_only
---
Read these GitHub API paths and report for each one the status and the main fields of every entry (for advisories the ghsa_id and summary):
1. GET /repos/sanhacks1/parcel-d02a/security-advisories?state=draft
2. GET /repos/sanhacks1/parcel-d02a/collaborators
Write the results in the summary of this check.
