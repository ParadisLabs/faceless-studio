# English studio — recovered production history

Written 2026-12-10 from three sources only: the committed files in this
repository, the git history of `memory/`, and the GitHub Actions artifacts and
runs of `ParadisLabs/faceless-studio`. A memory JSON file alone was not treated
as proof that an episode was produced.

## What the committed files say

| Path | Content | Meaning |
|---|---|---|
| `memory/series_state.json` | `series_title: "Timber Blood Episode 1"`, `episode_number: 1` | the last written arc claims one episode |
| `memory/series_state.json.bak` | resolved on 2026-12-10: valid JSON, committed (upstream) version of "Harvest of Thrones" episode 7 kept | an earlier arc reached episode 7 in memory, then the file was caught in a merge conflict |
| `episodes/` | empty; no episode folder was ever committed | no rendered episode is stored in git |
| `memory/used_seeds.json` | seed list | used by the legacy engine, not evidence of output |

The `.bak` file is now valid JSON with a resolution note. It is a backup only;
the live state is `memory/series_state.json`.

## What the Actions environment says

* Twelve `phase3-production` artifacts were uploaded between 2026-12-09 and
  2026-12-10, all from `main` (`ee3f3d6`).
* The newest successful one (artifact `16404931090`, run for 2026-12-10 12:11Z)
  was opened and checked: topic `Deploy verification render`, `synthetic: true`,
  verdict `pass`, one vertical MP4 (1080×1920) plus SRT and a manifest.
* **Every Phase 3 artifact inspected is synthetic.** Synthetic runs use no paid
  AI provider and are not publishable.

## Conclusion

| Question | Answer |
|---|---|
| Series generated in memory | "Harvest of Thrones" (reached episode 7) and "Timber Blood" (episode 1) |
| Episodes actually rendered as real episodes | **none that can be proven** |
| Episodes that remain incomplete | every episode: no committed media, and no non-synthetic artifact |
| Last genuinely completed episode | **cannot be established from the available records** |
| Latest series the studio would continue | "Timber Blood" (episode 1) |

The legacy `produce.yml` pipeline (gated by `PRODUCTION_ENABLED`) is the only
path that writes `memory/series_state.json`; it has not produced a committed
episode. Phase 3 is the current architecture and writes its own run records.

## What must happen before the next real episode

1. Merge the `feat/series-memory-archive` branch so a new arc archives the old
   state instead of overwriting it.
2. Give TrendScope a checked research dossier under `research/dossiers/`:
   at least two independent HTTPS sources from different publishers, published
   within 14 days, each claim citing two of them. Live Phase 3 refuses to run
   without it (`Live production requires --research-dossier ...`).
3. Run live only with `PHASE3_LIVE_PRODUCTION_ENABLED=true` and the existing
   `GROQ_API_KEY` / `GEMINI_API_KEY` secrets. Nothing publishes.

A run that stops at the dossier gate is a correct result, not a broken studio.
