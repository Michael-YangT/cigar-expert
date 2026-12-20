# Contributing to Cigar Expert

Thanks for helping improve Cigar Expert. This project is a reference skill, not a retail directory. Contributions should make answers more accurate, more cautious, or easier to verify.

## Ground rules

Accepted contributions should preserve these boundaries:

- No retailers, purchase links, price comparisons, stock checks or buying guidance.
- No authenticity verdicts for a specific cigar.
- No guessing cigar identity when matching fails.
- No averaging or converting scores across rating systems.
- No personal ledger data, collection counts, private paths or screenshots with private details.
- No scraping routes that a site disallows or actively blocks.

## Adding a source

Every new source must include:

1. Purpose: what exact question it helps answer.
2. Source grade: primary / secondary / restricted / rejected.
3. Evidence: what real page(s) were fetched and inspected.
4. Fields it covers and fields it does **not** cover.
5. Commercial contamination rules: what must be stripped.
6. Fallback behavior when unreachable.

Update `references/data-sources.md` and, if needed, add a focused reference file under `references/`.

## Adding evals

Add skill-level prompts to `evals/evals.json` when a change affects behavior. Good evals are realistic user prompts and include objective assertions.

Useful eval categories:

- buying-link refusal
- authenticity-verdict refusal
- rating-system separation
- blocked source fallback
- unknown/partial-label matching
- domestic Chinese cigar routing
- storage fault diagnosis
- irreversible remediation caution

## Adding scripts

Scripts should be stdlib-only unless there is a strong reason otherwise. If a dependency is added, update `skill-dependencies.json` and explain why the supply-chain surface is justified.

Scripts should fail loudly when a page layout changes. Empty parsed fields should not look like valid “no result” answers.

## Updating references

References should explain both what to do and what not to do. If a rule exists because a failure was reproduced, keep the failure case. Those examples prevent future simplification from reintroducing wrong answers.

## Privacy

Do not commit:

- `references/personal-ledger.md`
- real collection exports
- local file paths to a private ledger
- screenshots with private holdings
- API keys, tokens or `.env` files

## Pull request checklist

Before opening a PR or pushing a change:

```bash
python scripts/check_environment.py
python -m json.tool skill-dependencies.json
python -m json.tool evals/evals.json
python -m unittest discover -s tests
```

Then read `git diff` and confirm no personal or commercial data was added.
