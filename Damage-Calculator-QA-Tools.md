# Damage Calculator QA Tools

This page preserves the durable behavior of the regression and audit tooling developed during the damage-calculator review. The tools and generated snapshot were intentionally removed from `main`; they were review aids, not production dependencies or the definition of calculator correctness.

Use the [Damage Calculator Contract and QA](Damage-Calculator-Contract-and-QA) page for the current modeling contract and required validation gate. Use this page when reproducing or extending the archived review methodology.

## Toolchain overview

```text
live character API + committed game tables
  -> select high-confidence character/skill samples
  -> calculate and normalize expected profiles
  -> replay exact summaries in regression tests
  -> audit cross-skill invariants and source coverage
  -> stress every profile and allowed transformation
```

## Preserved source and fixture

- [Snapshot QA source](Damage-Calculator-Snapshot-QA-Source) contains the exact serializer, regression test, live generator, offline refresh script, and archived `api/package.json` in syntax-highlighted code blocks.
- [Audit and stress source](Damage-Calculator-Audit-and-Stress-Source) contains the exact outlier audit and stress validator.
- [Raw regression snapshot fixture](https://github.com/user-attachments/files/30350310/damage-regression-snapshot.json) preserves the generated JSON in the versioned wiki repository without a ZIP or temporary branch dependency. The current fixture was generated at `2026-07-24T01:39:53.909Z` from 148 season-13 softcore skill-mode pairs and contains 229 samples across 78 pairs. SHA-256: `db6da28a2eb483b3de51c07c80a79b67c3fc4fdbba56a49b33848475920f1b7d`.

Each source section records the archived file's SHA-256 so a downloaded or reconstructed copy can be checked for fidelity.

The archived `api/package.json` exposed these commands:

| Command | Archived entry point | Purpose |
| --- | --- | --- |
| `npm run damage:snapshot` | `generate-damage-regression-snapshot.ts` | Build a new corpus from live character data. |
| `npm run damage:snapshot:refresh` | `refresh-damage-regression-snapshot.ts` | Recalculate saved expectations without changing the sampled characters or option IDs. |
| `npm run damage:audit` | `audit-damage-outliers.ts` | Audit snapshot profiles, modeled mechanics, formulas, properties, and missile graphs. |
| `npm run damage:stress` | `stress-damage-calculator.ts` | Validate every profile and allowed transformation for each unique sampled character. |
| `npm run damage:qa` | TypeScript, focused Jest suite, then audit | Run the blocking calculator gate. The current repository command is authoritative. |

## Snapshot generation

The generator queried the skill-usage and character endpoints for each configured game mode, filtered to likely modeled damage skills using `Skills.txt`, and evaluated candidate characters in API order. A sample qualified only when:

- character and item payloads were present;
- the calculator produced a profile for the source skill and a best overall profile with no manually selected aura;
- target base and effective levels met the configured minimums;
- referenced synergy base levels met the configured total and maxed-synergy thresholds; and
- the target profile's average combined damage was a sufficient fraction of the character's best profile.

Qualified samples were ranked by target base level, synergy base total, target-to-best ratio, target-profile average, character level, and finally character name. Only a configured number of the highest-confidence samples per skill and mode were retained. Skills without enough qualifying samples were recorded with evaluated-candidate counts and rejection reasons.

After ranked sampling, the generator ensures that Raise Skeletal Mage includes cold, fire, lightning, and poison expectations. Missing variants are derived from the strongest qualified mage character, retain the same qualification thresholds, and fail generation if a required profile is unavailable or its target-to-best ratio is too low. These variant rows are additional to the configured per-skill sample target.

The generator compacted characters before storage. It retained calculator-relevant character state, real/base skills, equipment, mercenary state, item bases, locations, properties/modifiers, and weapon damage rather than preserving the full API response.

### Generator configuration

The archived generator accepted the following environment variables. Defaults describe the historical review run and should be reviewed before reuse, especially the season and API URL.

| Variable | Archived default |
| --- | --- |
| `DAMAGE_REGRESSION_API_BASE_URL` | `https://api.pd2.tools/api/v1` |
| `DAMAGE_REGRESSION_SEASON` | `13` |
| `DAMAGE_REGRESSION_GAME_MODES` | `softcore` |
| `DAMAGE_REGRESSION_TARGET_SAMPLES_PER_SKILL` | `3` |
| `DAMAGE_REGRESSION_MIN_SAMPLES_PER_SKILL` | `2` |
| `DAMAGE_REGRESSION_CANDIDATE_PAGE_SIZE` | `50` |
| `DAMAGE_REGRESSION_MAX_EVALUATED_CANDIDATES_PER_SKILL` | `20` |
| `DAMAGE_REGRESSION_MIN_CHARACTER_LEVEL` | `80` |
| `DAMAGE_REGRESSION_MIN_TARGET_BASE_LEVEL` | `20` |
| `DAMAGE_REGRESSION_MIN_TARGET_EFFECTIVE_LEVEL` | `20` |
| `DAMAGE_REGRESSION_MIN_TARGET_TO_BEST_PROFILE_RATIO` | `0.5` |
| `DAMAGE_REGRESSION_MIN_SYNERGY_BASE_LEVEL_TOTAL` | `40` |
| `DAMAGE_REGRESSION_MIN_MAXED_SYNERGY_COUNT` | `2` |
| `DAMAGE_REGRESSION_REQUEST_DELAY_MS` | `150` |
| `DAMAGE_REGRESSION_MAX_SKILLS` | `0` (unlimited) |

## Snapshot schema and normalization

The version-1 snapshot contained:

- generation timestamp and source API/season/modes;
- the exact qualification criteria;
- considered, covered, and sampled counts;
- qualified samples; and
- skipped skills with rejection counts.

Each sample stored its skill, mode, season, character identity and level, qualification evidence, normalized expectation, and compacted character payload. Qualification evidence included target and synergy levels, synergy totals, target and best profile averages, their ratio, and human-readable reasons.

The normalized expectation stored the selected skill option plus the profile identity, weapon, source skill and summon/charge variant when applicable, skill level and damage mode, aura selection, transformation, scope, totals, physical/elemental/poison totals, calculation breakdown, damage components, optional aura-pulse totals, and source references.

Profile selection deliberately used profiles with `playerAuraId === "none"`, isolating the base profile from selected aura/buff rows. If this tooling is adapted to the current selection model, automatic sources must enter through the same removable selection path as user choices rather than as hidden profile contributions. Charge-release options were excluded when resolving a source skill. Candidates were ranked by average combined damage, then combined maximum and minimum damage; exact ties kept the earlier profile.

Serialization retained only fields required to detect material output changes. A JSON round trip removed undefined fields so saved expectations compared deterministically.

## Regression replay and refresh

The regression test enforced three contracts:

1. The fixture used schema version 1, contained samples, met its recorded qualification thresholds, and had the required minimum samples per skill/mode.
2. Every compacted character could be enriched and recalculated, the saved skill-option ID still resolved, and the normalized result exactly matched the stored expectation.
3. Sampled Raise Skeletal Mage results covered the cold, fire, lightning, and poison variants.

The refresh command did not discover new characters or change qualification. It replayed every stored character, resolved the existing skill-option ID, replaced only the normalized expectation, and failed immediately if an option no longer produced a profile. Review fixture diffs after refresh; do not accept broad output changes without tracing their source.

## Outlier audit

The audit read the snapshot plus the committed `Skills.txt`, `Missiles.txt`, and `Properties.txt` tables. It wrote `.codex-local/damage-outlier-audit.json`, printed a severity/code summary, and exited nonzero when any `error` or `warn` finding existed.

| Code | Severity | Contract checked |
| --- | --- | --- |
| `TOTAL-INVARIANT` | error | Totals are finite, nonnegative ranges with `max >= min`. |
| `TOTAL-COMPONENT-MISMATCH` | error | Included component averages sum to the profile average within its one-decimal display precision. |
| `TIMING-ATTACK-PAYLOAD` | error | Direct non-poison weapon-skill payloads are not classified as damage over time. |
| `WPN-COMPAT` | error | Weapon hand mode agrees with high-confidence `Skills.txt` item-type restrictions. |
| `WPN-RANGE` | error | Melee-range skills do not use missile weapon profiles. |
| `SRC-DAM-FALLBACK` | warn | A blank-`SrcDam` skill does not gain weapon damage without an explicit source model. |
| `SCOPE-MULTI-PAYLOAD` | warn | Multi-component missile output is not presented under an ambiguous generic per-target scope. |
| `SNAPSHOT-VARIANT-COVERAGE` | warn | Raise Skeletal Mage samples include every modeled elemental variant. |
| `SCOPE-COUNT-CALC` | warn | Count-bearing formulas are explained by the displayed damage scope. |
| `SCOPE-PERIODIC` | warn | Periodic mechanics explain pulse, repeat, duration, frequency, or stream timing. |
| `SCOPE-TARGET-CORPSE` | error | Corpse/target-life-dependent mechanics explicitly state the unavailable input or exclusion. |
| `FORMULA-UNSUPPORTED-TOKEN` | warn | Unsupported damage-like formula tokens are modeled or explicitly excluded. |
| `ITEM-PROPERTY-FUNC` | warn | Flat elemental property expansion uses supported `Properties.txt` functions. |
| `MISSILE-CLIENT-CHILD` | error | Totals do not include missiles reachable only through client child fields. |

Blank `SrcDam` weapon sources were explicitly recognized only for Charged Strike, Dragon Tail, Fire Claws, and Lightning Strike, based on their attack, kick, item-type, server-function, and server-missile fields. This allowlist was evidence for the archived audit, not permission to add name-based calculator exceptions.

## Stress validation

The stress command deduplicated stored characters by mode, season, and name, recalculated every profile, and checked:

- every included component and combined total was finite, nonnegative, and ordered;
- included component ranges summed to the combined range within `0.001`; and
- every allowed non-`none` transformation level produced a valid transformed instant-physical range using the profile's physical multiplier and base damage.

It wrote `.codex-local/damage-stress-summary.json` with the source fixture, unique-character count, profile count, transformed-profile count, and failure count. A thrown invariant stopped the run, so a completed report recorded zero failures.

## Limits and maintenance

- The corpus was empirical cross-build evidence, not a mechanics specification. It could preserve a shared mistake and could not prove unsampled coverage.
- Snapshot generation depended on mutable live API data and season-specific tables. Reuse requires deliberate season, mode, and threshold choices.
- The generated fixture is too large for useful inline wiki rendering, so it is preserved as a versioned raw wiki file. Generated rows are poor long-term documentation and cannot replace targeted tests.
- The archived tools are not present on `main` and are not a CI dependency. Reintroduce only the narrow tool needed for a concrete investigation.
- When behavior changes, update the calculator's focused tests and the main contract first. Update this page only when the reusable QA methodology changes.
