# Full trial identity in eval summaries

Issue: #161
Agent: yehor-codex-161

## Goal

Match trials and references on full identities while keeping the current report labels.

## Files I own

- eval/summarise.py
- eval/tests/test_summarise.py
- eval/tests/test_manifest.py

## Don't touch

Comparison eligibility, scoring, Harbor jobs and existing results.

## Handoff

The summary groups and matches on full hashes and formats prefixes at render time. The source retains its dirty state separately.
Run `cd eval && uv run --with pytest pytest -q` to check the synthetic fixtures.
