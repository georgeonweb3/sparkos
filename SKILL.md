---
name: sparkos
description: Phone-first companion workflow for the Spark ecosystem bug hunt — track bug-hunt targets, organize findings, and prepare submissions from an Android phone with no laptop. Use when working Spark bug bounties, triaging Spark issues, or drafting a Spark bug submission.
---

# SparkOS

A phone-first Spark ecosystem companion, built after getting Spark running on Android with no laptop: the bug hunt is real, but flying blind wastes submissions. SparkOS keeps targets, findings, and submission prep in one place.

## When to use

- Running a Spark bug-hunt session from a phone
- Triaging candidate Spark bugs before spending time on a full write-up
- Drafting and organizing Spark bug submissions

## Workflow

1. List current bug-hunt targets and note which surfaces are in scope.
2. For each candidate finding, record: affected component, reproduction steps, observed vs expected behavior, and evidence (logs, screenshots, tx hashes where relevant).
3. Triage: discard duplicates and out-of-scope items before writing anything up.
4. Draft the submission with a clear title, minimal reproduction, impact statement, and evidence links.
5. Track submitted items and their review state so nothing is filed twice.

## Rules

- Reproduce before reporting; an unreproduced bug is a rumor, not a finding.
- One finding per submission; bundled reports get rejected or underpaid.
- Keep evidence with the finding from the first note, not reconstructed later.
