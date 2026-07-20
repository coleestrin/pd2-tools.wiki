# Damage Calculator Contract and QA

This is the single process reference for damage-calculator changes. Keep it short and stable: put executable rules in tests or the audit, and do not add run-specific counts, resolved bug logs, or a standing backlog here.

## Modeling contract

- Game mechanics come from the committed Season tables (`Skills.txt`, `Missiles.txt`, `SkillDesc.txt`, `MonStats.txt`, `ItemStatCost.txt`, and `Properties.txt`). Flat elemental item damage should use raw modifier expansion; rendered item text is its compatibility fallback.
- A profile total has one explicit unit, such as per hit, projectile, charge release, weapon cycle, summon hit, pulse, or second. Hit chance, attack/cast rate, target count, overlap, AI, and uptime are excluded unless the scope says otherwise.
- Server skill missile fields and server missile child fields are authoritative. Client-only child missiles are visual effects and must not enter totals without server evidence.
- Martial Arts charge profiles include only the selected stage's standalone attack payload. Earlier stages, other charge skills, and kick-finisher releases are excluded.
- Direct attack payloads are instant damage. Poison and source-backed stream/ground effects remain damage over time.
- Gear poison is shown as an excluded component. It is not folded into combined totals because exact poison rate/length stacking cannot be derived safely from the available item payload. Skill and aura poison remain modeled when their source duration is known.
- Detected item/mercenary auras, Call to Arms Battle Command, and allocated castable buffs initialize the same removable selection rows used for manual choices; base profiles contain no hidden aura contribution. Same-name sources use the highest automatic level, and a user-selected level overrides it only when higher.
- Corpse life, target current life, compiled server-function behavior, and other missing runtime inputs must be explicitly excluded or scoped. Do not invent a precise value.
- Summon results are per source-backed summon hit. Pet count, attack cadence, AI choice, hit chance, and uptime are excluded.

## Source hierarchy and boundaries

- `Skills.txt` is authoritative for skill parameters, source-damage flags, direct damage, synergies, aura/passive formulas, and server missile roots.
- `Missiles.txt` is authoritative for missile damage and server-reachable child payloads. `SkillDesc.txt` is display evidence, not combat authority.
- `MonStats.txt` supplies stable summon attack ranges when the summoned skill graph does not expose a better source.
- `Properties.txt` expands item property codes into concrete stats; `ItemStatCost.txt` defines those stats and their operators. Raw armory modifiers take precedence over rendered property labels.
- Armory weapon ranges are the weapon source. `Armor.txt`, applied during armory enrichment, supplies missing boot-kick ranges.
- Formula tables do not describe every engine behavior. Opaque `srvstfunc`, `srvdofunc`, event hooks, target state, rounding, or ProjectD2 binary hooks require verified tests or an explicit exclusion.

Flat elemental item damage follows this path:

```text
raw modifier/property -> Properties.txt expansion -> concrete item stats -> damage component -> skill/aura scaling
```

Do not add character-specific exceptions when this source path can express the mechanic. Do not preserve local installation paths, binary hashes, one-off investigation notes, or extracted table catalogs in project documentation; versioned game tables, tests, and source references are the durable evidence.

## Required workflow

1. Trace the affected path through the calculator and relevant game-table rows. For missile skills, follow the complete server-reachable child graph.
2. Classify each material mechanic as modeled, explicitly scoped, or unavailable from committed data.
3. Add the narrowest test that fails for the defect. Shared parsing, timing, compatibility, component aggregation, and scope changes require cross-skill coverage.
4. Run the fast gate from `api`:

   ```bash
   npm run damage:qa
   ```

5. Run the full API suite. For UI/type changes, also run web lint and build.

   ```bash
   npm test -- --runInBand --no-forceExit
   cd ../web
   npm run lint
   npm run build
   ```

## Executable gate

`npm run damage:qa` runs the API TypeScript check and focused damage-calculator unit suite. Keep executable guarantees in repository tests; do not make the wiki or archived artifacts a CI dependency.

## Archived regression QA

The following artifacts were captured during the calculator review and are retained as reference evidence. They are not part of `main`, are not executed by CI, and may require adaptation before reuse with later calculator types. Until wiki Git write access is available, the raw artifacts remain on the temporary `documentation` branch:

- [regression snapshot corpus](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/fixtures/damage-regression-snapshot.json)
- [snapshot serializer](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/utils/damage-regression-snapshot.ts)
- [snapshot regression test](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/utils/damage-regression-snapshot.test.ts)
- [live snapshot generator](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/scripts/generate-damage-regression-snapshot.ts)
- [offline snapshot refresh](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/scripts/refresh-damage-regression-snapshot.ts)
- [outlier audit](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/scripts/audit-damage-outliers.ts)
- [stress validator](https://github.com/ChaseBianchi/pd2-tools/blob/documentation/api/src/scripts/stress-damage-calculator.ts)

The snapshot is an empirical cross-build corpus, not the definition of mechanic completeness. Game-table evidence and targeted repository tests remain authoritative.

## Severity and follow-up

- `error`: impossible output or a definite model violation. Blocking.
- `warn`: plausible but materially misleading or incomplete modeled output. Blocking until fixed or deliberately removed from the modeled surface.
- `info`: do not use informational findings as a permanent queue. Encode actionable risk as a warning/error or keep deliberate exclusions in profile notes and tests.

When a mechanic cannot be resolved, record the exact table evidence, current scope, missing runtime input, and proposed test in the issue or task that owns the follow-up. Avoid adding another project document for transient review state.
