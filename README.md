# Stormshot Battle Planner

[Open the planner](https://zolpho.github.io/stormshot-planner/)

Compare dragon and Soulmark combinations for landmarks and estates, explore hero skill pairings, plan rune swaps and model your Library research.

## Getting started

- **Dragons & Soulmarks** — Choose the target, objective, march type and opposing troops.
- **Hero pairs** — Combine two heroes with a dragon and Soulmark, or compare heroes alone. Open **All marches** for attack, defense and balanced picks by troop type. Open a pair to inspect its skills or plan its runes.
- **Runes** — Try the sample inventory or enter your own. Record current wearers, confirm any empty slots and compare recommended changes by troop type.
- **Research** — Mark completed trees or enter individual levels. Choose a stat to see its sources and remaining gains. Enter the displayed bonus for partial levels without a recorded table. Missing values are excluded. Turn on **Apply research to rankings** to include relevant bonuses in dragon and five-skill hero comparisons.

The planner runs in your browser. It does not connect to your game account. Scores are planning estimates. Check the in-game descriptions before making changes.

## Comparing scoring presets

In **Hero pairs → Full march**, choose **Report-based** in Hero setup or All marches. Pick a troop type and a role. The planner selects the troop factor automatically. You can leave research off or apply your own Library progress.

| Troop type | Attack | Defense |
| --- | ---: | ---: |
| Cavalry | 680 | 750 |
| Infantry | 590 | 650 |
| Distance | 710 | 810 |

**Balanced** scores each lineup twice using the matching attack and defense factors, then takes the geometric mean of the scores.

Report-based is experimental. The factors estimate the hero share of kills after excluding War Master kills, using 215 sides from 139 battles. The sample includes mixed armies and incomplete troop lists. Only two defenses had a confirmed single troop type, both Cavalry. Kill shares cannot establish damage, shield effectiveness or win probability.

**Standard** remains the default at 10,000. **Skill-heavy** uses 1,500. Lower factors give skills and shields more influence. Compare rankings within a preset because the scores use different scales. Heroes only supports the original presets, since Report-based was calibrated with dragons and Soulmarks.

Full march evaluates five matching dragons and 15 Soulmarks per eligible hero pair. Choose **Recorded** to exclude projected level 80 bases. Five-skill comparisons use +100 per attribute and exclude gear and runes.

## Keeping your runes

Use **Runes → Export** before moving to a new browser, device or address. Open the planner at the new location and choose **Runes → Import** to load your JSON backup. Keep that file private.

Research has its own **Export** and **Import** buttons. Both research and rune progress are stored in your browser when available.

For offline use, download `index.html` and open it in your browser. The version history is at the bottom of the page.

An independent fan project. Stormshot and its artwork belong to their respective owners.

© DPG · K126 · Built by Zol
