# Changelog

Releases are dated and numbered (semver on the belt as a whole — see
[SENSIBILITIES.md §12](SENSIBILITIES.md#12-release-discipline)). A breaking change is anything that
makes a clone that pulls need to re-run something or change a habit; it bumps the major version
and gets a **Re-run** line here.

## Unreleased

- `openai-image` (`oimg`), changed defaults: the model is `gpt-image-2.6-sunburst` (was
  `gpt-image-2`) and the quality is `high` (was `low`). Plain `gpt-image-2.6` is not a model id.
  The 2.6 models now have a price table (one observed render; the rest are guesses on the high
  side) and token rates, so the preview estimates them and the 24h hard ask counts their spend.
  `--model gpt-image-2` and `--quality low` give the old behaviour. `responses` is still
  estimated on gpt-image-2's table.

## 0.3.0 — shared belt (2026-10-07)

- First release of the shared belt: the kit, the doctor, and the tools that work on anyone's own
  Mac and accounts. Owner-specific tools and research dossiers stay in the owner's private belt.
- `docs/PERSONAL-SETUP.md`: setting the belt up for your own texts, mail and calendar.
