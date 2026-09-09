# Damage Calculator Contract and QA

This is the single process reference for damage-calculator changes. Keep it short and stable: put executable rules in tests or the audit, and do not add run-specific counts, resolved bug logs, or a standing backlog here.

## Modeling contract

- Game mechanics come from the committed Season tables (`Skills.txt`, `Missiles.txt`, `SkillDesc.txt`, `MonStats.txt`, `ItemStatCost.txt`, and `Properties.txt`). Target defenses and map pools additionally use `MonProp.txt`, `SuperUniques.txt`, `Levels.txt`, and localized game strings. Flat elemental item damage should use raw modifier expansion; rendered item text is its compatibility fallback.
- A profile total has one explicit unit, such as per hit, projectile, charge release, weapon cycle, summon hit, pulse, or second. Hit chance, attack/cast rate, target count, overlap, AI, and uptime are excluded unless the scope says otherwise.
- Server skill missile fields and server missile child fields are authoritative. Client-only child missiles are visual effects and must not enter totals without server evidence.
- Martial Arts charge profiles include only the selected stage's standalone attack payload. Earlier stages, other charge skills, and kick-finisher releases are excluded.
- Direct attack payloads are instant damage. Poison and source-backed stream/ground effects remain damage over time. Ground-fire rates are separate from impact totals; do not add a per-second rate to a per-hit total.
- Formula arithmetic uses integer operations and combat damage retains 1/256 precision through synergy/mastery stages. Invested (`blvl`) and effective (`lvl`) skill levels are distinct.
- Summon variants preserve their source missile levels, attack modes, elements, and difficulty-dependent monster attack ranges.
- Gear poison is shown as an excluded component. It is not folded into combined totals because exact poison rate/length stacking cannot be derived safely from the available item payload. Skill and aura poison remain modeled when their source duration is known.
- Detected item/mercenary auras, Call to Arms Battle Command, and allocated castable buffs initialize the same removable selection rows used for manual choices; base profiles contain no hidden aura contribution. Same-name sources use the highest automatic level, and a user-selected level overrides it only when higher.
- Corpse life, target current life, compiled server-function behavior, and other missing runtime inputs must be explicitly excluded or scoped. Do not invent a precise value.
- Summon results are per source-backed summon hit. Pet count, attack cadence, AI choice, hit chance, and uptime are excluded.

## Optional monster and map targets

Enable **Apply damage to a target** to compare the selected profile with a monster or a map's Hell monster pool. Raw damage remains available underneath. Target selection preserves the profile's unit (hit, projectile, cycle, summon attack, or second); it does not turn that unit into combat DPS.

- The roster includes every enabled, killable hostile `MonStats` row and source-backed named variants. Distinct campaign, map, and uber rows remain separate even when localized names match. Fixed `SuperUniques` modifiers apply in source order; random affixes are not assumed.
- Apply enemy-type enhanced damage before defenses. Resolve ordinary/critical/deadly outcomes independently through flat reduction and resistance before calculating their expected value. Separate weapon-cycle hits, child missile payloads, and stream events keep their own flat reduction/absorption applications.
- Immunity-breaking reductions use half strength against an immune base, with each active reduction halved and rounded down separately. Gear/passive pierce applies only after immunity breaks. Once reductions cross 0%, only the portion below zero has half effectiveness; native negative resistance is preserved, and final resistance has a -100% floor. Player profiles receive full elemental pierce and ordinary summons inherit half; Sentries, Hydra/Lesser Hydra, and Fire Golem inherit none. Native summon pierce remains local. Physical pierce respects skill and weapon scope, with Blade Sentinel's source-backed half-pierce rule kept explicit.
- Target conditions accept active Conviction, Lower Resist, Amplify Damage, Decrepify, Battle Cry, Sanctuary, Static Field, Inferno, Arctic Blast, and Plague Poppy debuffs. Enter debuff strengths before immunity penalties. Only enter multiple curses when they can coexist. The strongest equipped, mercenary, or selected active Conviction source is detected; other debuffs require explicit active-state inputs.
- Curse duration resistance and curse effect reduction are different stats. Poison resistance and poison-length reduction are also separate. Poison pierce affects both poison resistance and poison-length resistance; it can extend duration below the target's native duration, down to the -100% poison-length-resistance floor. Cleansing's source formulas apply to its monster carrier.
- Absorption reduces damage and can separately heal the target before damage is applied. The healing amount is shown separately because actual healing depends on missing life. Aura pulses remain separate from attack totals.
- Known immunity-aura recipients have an explicit +200 resistance condition. Invulnerability is a separate condition. Base target selection does not infer encounter tier, phase transitions, spawned reinforcements, healing AI, hit chance, or uptime from resistance tables.
- Map results are the arithmetic mean of damage calculated **against each distinct monster type**, using the map's own `Levels.nmon*` rows and excluding bosses. The selector groups expansion area levels 87, 88, and 89 as tiers 1, 2, and 3; other eligible endgame areas are grouped as dungeons and special areas. Duplicate spawn slots do not add weight. `NumMon` is not a population-frequency weight. Never average resistances before resolving immunities. The result is an equal-type baseline, not a density-weighted simulation of a rolled map or a clear-speed estimate.

Target data can be refreshed with `scripts/extract-damage-target-data.ps1` and `scripts/compile-monster-names.py`. Use an explicit installation/output directory, review the extracted table diff, and commit only the required tables and compiled names. Raw archives and intermediate extraction files are not runtime dependencies. The extractor uses StormLib to support the archive compression used by the game. The compiler verifies resistance and summon attack-base fields against `MonStats.bin` before writing localized names, rejecting a stale table or changed binary layout.

## Source hierarchy and boundaries

- `Skills.txt` is authoritative for skill parameters, source-damage flags, direct damage, synergies, aura/passive formulas, and server missile roots.
- `Missiles.txt` is authoritative for missile damage and server-reachable child payloads. `SkillDesc.txt` is display evidence, not combat authority.
- `MonStats.txt` supplies stable summon attack ranges when the summoned skill graph does not expose a better source.
- `Properties.txt` expands item property codes into concrete stats; `ItemStatCost.txt` defines those stats and their operators. Raw armory modifiers take precedence over rendered property labels.
- Armory weapon ranges are the weapon source. `Armor.txt`, applied during armory enrichment, supplies missing boot-kick and shield-Smite ranges.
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

5. Run the full API suite against a disposable test database. For UI/type changes, also run the actual calculator TypeScript project, all web tests, lint and build. The root web `tsconfig.json` is a reference-only solution: plain `tsc --noEmit` there does not check source files.

   ```bash
   npm test -- --runInBand --no-forceExit
   cd ../web
   npm run damage:qa
   npm test
   npm run lint
   npm run build
   ```

6. Exercise the real API and browser together: target off/on, monster variants, difficulty, live debuffs, reset/protection, map selection, empty searches, weapon/skill changes, and desktop/mobile layouts. Save screenshots of the relevant result states.

## Executable gate

`npm run damage:qa` runs the API TypeScript check and focused damage-calculator unit suite. The web `damage:qa` command checks `tsconfig.damage.json` and runs target/aura arithmetic tests. Literal hand-worked fixtures must cover mechanics independently of the implementation; roster/profile sweeps check breadth and finite/reconciled output but are not numerical accuracy oracles. Keep executable guarantees in repository tests; do not make the wiki or archived artifacts a CI dependency.

## Engine references

The committed PD2 season tables are the version authority. These base-engine references explain parser and damage-stage semantics; they do not prove that every PD2 binary hook has identical behavior:

- [PD2 resistance reduction, immunity, pierce, and negative-resistance rules](https://wiki.projectdiablo2.com/wiki/Game_Mechanics#Reducing_Resistances)
- [PD2 Season 5 summon, trap, and physical-pierce changes](https://wiki.projectdiablo2.com/wiki/Patch%3ASeason_5)
- [Integer formula evaluator](https://github.com/ThePhrozenKeep/D2MOO/blob/master/source/Fog/src/Calc.cpp)
- [Damage, resistance, absorption and enemy-type bonuses](https://github.com/ThePhrozenKeep/D2MOO/blob/master/source/D2Game/src/UNIT/SUnitDmg.cpp)
- [Ordered unique modifiers](https://github.com/ThePhrozenKeep/D2MOO/blob/master/source/D2Game/src/MONSTER/MonsterUnique.cpp)

## Regression QA methodology

The wiki-native [Damage Calculator QA Tools](Damage-Calculator-QA-Tools) page documents the archived regression snapshot methodology, serializer, replay and refresh behavior, outlier audit, stress validator, package commands, and limitations. These review aids are not part of `main` and are not executed by CI.

The snapshot is an empirical cross-build corpus, not the definition of mechanic completeness. Game-table evidence and targeted repository tests remain authoritative.

## Severity and follow-up

- `error`: impossible output or a definite model violation. Blocking.
- `warn`: plausible but materially misleading or incomplete modeled output. Blocking until fixed or deliberately removed from the modeled surface.
- `info`: do not use informational findings as a permanent queue. Encode actionable risk as a warning/error or keep deliberate exclusions in profile notes and tests.

When a mechanic cannot be resolved, record the exact table evidence, current scope, missing runtime input, and proposed test in the issue or task that owns the follow-up. Avoid adding another project document for transient review state.
