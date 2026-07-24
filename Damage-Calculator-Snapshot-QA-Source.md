# Damage Calculator Snapshot QA Source

Exact archived source captured during the damage-calculator review. These files are preserved for reference and are not part of `main` or CI. See [Damage Calculator QA Tools](Damage-Calculator-QA-Tools) for behavior, usage, and limitations.

## `api/src/utils/damage-regression-snapshot.ts`

SHA-256: `4b1b1b9e1616eaa61838c6b66e29999f5af98a8c40805deebbffb61f308ad7d3`

```typescript
import {
  DamageCalculation,
  DamageComponent,
  DamageProfile,
  DamageRange,
  DamageSkillOption,
  DamageTotals,
  PoisonDamage,
} from "../types";

export interface DamageRegressionComponentSummary {
  label: string;
  source: DamageComponent["source"];
  damageType: DamageComponent["damageType"];
  timing: DamageComponent["timing"];
  damage: DamageRange;
  baseDamage?: DamageRange;
  poisonDamage?: PoisonDamage;
  includedInTotal?: boolean;
  sourceRefs: DamageComponent["sourceRefs"];
}

export interface DamageRegressionExpectedProfile {
  key: string;
  weaponId: string;
  skillId: string;
  skillName: string;
  sourceSkillName?: string;
  summonVariant?: string;
  chargeVariant?: DamageProfile["chargeVariant"];
  chargeNumber?: number;
  chargeCount?: number;
  chargeLabel?: string;
  skillLevel: number;
  skillDamageMode: DamageProfile["skillDamageMode"];
  playerAuraId: string;
  playerAuraCarrier: DamageProfile["playerAuraCarrier"];
  playerAuraLevel: number;
  transformationId: string;
  damageScope: Pick<
    DamageProfile["damageScope"],
    "label" | "count" | "countLabel" | "note"
  >;
  damageTotals: DamageTotals;
  auraPulseDamageTotals?: DamageTotals;
  totalPhysicalDamage: DamageRange;
  totalElementalDamage: DamageProfile["totalElementalDamage"];
  totalPoisonDamage?: PoisonDamage;
  breakdown: DamageProfile["breakdown"];
  damageComponents: DamageRegressionComponentSummary[];
  auraPulseDamageComponents?: DamageRegressionComponentSummary[];
}

export interface DamageRegressionExpected {
  skillOption: Pick<
    DamageSkillOption,
    | "id"
    | "name"
    | "level"
    | "damageMode"
    | "sourceSkillName"
    | "summonVariant"
    | "chargeCount"
    | "defaultChargeNumber"
    | "chargeLabel"
  >;
  profile: DamageRegressionExpectedProfile;
}

export function normalizeRegressionSkillName(skillName: string): string {
  return skillName.trim().toLowerCase();
}

export function getDamageProfileScore(profile: DamageProfile): number {
  return profile.damageTotals.averageCombinedDamage;
}

export function pickHigherDamageProfile(
  left: DamageProfile,
  right: DamageProfile
): DamageProfile {
  const leftScore = [
    left.damageTotals.averageCombinedDamage,
    left.damageTotals.combinedDamage.max,
    left.damageTotals.combinedDamage.min,
  ];
  const rightScore = [
    right.damageTotals.averageCombinedDamage,
    right.damageTotals.combinedDamage.max,
    right.damageTotals.combinedDamage.min,
  ];

  for (let index = 0; index < leftScore.length; index += 1) {
    if (leftScore[index] !== rightScore[index]) {
      return leftScore[index] > rightScore[index] ? left : right;
    }
  }

  return left;
}

export function getBestProfile(
  profiles: DamageProfile[]
): DamageProfile | undefined {
  return profiles.reduce<DamageProfile | undefined>(
    (best, profile) =>
      best ? pickHigherDamageProfile(best, profile) : profile,
    undefined
  );
}

export function getSkillOptionsForSourceSkill(
  calculation: DamageCalculation,
  sourceSkillName: string
): DamageSkillOption[] {
  const normalizedSkillName = normalizeRegressionSkillName(sourceSkillName);
  return calculation.skillOptions.filter((skillOption) => {
    if (skillOption.chargeVariant === "charge") {
      return false;
    }

    const optionName = normalizeRegressionSkillName(skillOption.name);
    const optionSourceName = skillOption.sourceSkillName
      ? normalizeRegressionSkillName(skillOption.sourceSkillName)
      : optionName;

    return (
      optionName === normalizedSkillName ||
      optionSourceName === normalizedSkillName
    );
  });
}

export function getBestNoManualAuraProfileForSkillOption(
  calculation: DamageCalculation,
  skillOption: DamageSkillOption
): DamageProfile | undefined {
  return getBestProfile(
    calculation.profiles.filter(
      (profile) =>
        profile.skillId === skillOption.id && profile.playerAuraId === "none"
    )
  );
}

export function getBestNoManualAuraProfileForSkillOptionId(
  calculation: DamageCalculation,
  skillOptionId: string
): { skillOption: DamageSkillOption; profile: DamageProfile } | undefined {
  const skillOption = calculation.skillOptions.find(
    (option) => option.id === skillOptionId
  );
  if (!skillOption) {
    return undefined;
  }

  const profile = getBestNoManualAuraProfileForSkillOption(
    calculation,
    skillOption
  );
  return profile ? { skillOption, profile } : undefined;
}

export function getBestNoManualAuraProfile(
  calculation: DamageCalculation
): DamageProfile | undefined {
  return getBestProfile(
    calculation.profiles.filter((profile) => profile.playerAuraId === "none")
  );
}

export function getBestProfileForSourceSkill(
  calculation: DamageCalculation,
  sourceSkillName: string
): { skillOption: DamageSkillOption; profile: DamageProfile } | undefined {
  return getSkillOptionsForSourceSkill(calculation, sourceSkillName)
    .map((skillOption) => ({
      skillOption,
      profile: getBestNoManualAuraProfileForSkillOption(
        calculation,
        skillOption
      ),
    }))
    .filter(
      (
        candidate
      ): candidate is {
        skillOption: DamageSkillOption;
        profile: DamageProfile;
      } => Boolean(candidate.profile)
    )
    .reduce<
      | {
          skillOption: DamageSkillOption;
          profile: DamageProfile;
        }
      | undefined
    >(
      (best, candidate) =>
        best
          ? pickHigherDamageProfile(best.profile, candidate.profile) ===
            best.profile
            ? best
            : candidate
          : candidate,
      undefined
    );
}

export function summarizeDamageRegressionProfile(
  skillOption: DamageSkillOption,
  profile: DamageProfile
): DamageRegressionExpected {
  const summary: DamageRegressionExpected = {
    skillOption: {
      id: skillOption.id,
      name: skillOption.name,
      level: skillOption.level,
      damageMode: skillOption.damageMode,
      sourceSkillName: skillOption.sourceSkillName,
      summonVariant: skillOption.summonVariant,
      chargeCount: skillOption.chargeCount,
      defaultChargeNumber: skillOption.defaultChargeNumber,
      chargeLabel: skillOption.chargeLabel,
    },
    profile: {
      key: profile.key,
      weaponId: profile.weaponId,
      skillId: profile.skillId,
      skillName: profile.skillName,
      sourceSkillName: profile.sourceSkillName,
      summonVariant: profile.summonVariant,
      chargeVariant: profile.chargeVariant,
      chargeNumber: profile.chargeNumber,
      chargeCount: profile.chargeCount,
      chargeLabel: profile.chargeLabel,
      skillLevel: profile.skillLevel,
      skillDamageMode: profile.skillDamageMode,
      playerAuraId: profile.playerAuraId,
      playerAuraCarrier: profile.playerAuraCarrier,
      playerAuraLevel: profile.playerAuraLevel,
      transformationId: profile.transformationId,
      damageScope: {
        label: profile.damageScope.label,
        count: profile.damageScope.count,
        countLabel: profile.damageScope.countLabel,
        note: profile.damageScope.note,
      },
      damageTotals: profile.damageTotals,
      auraPulseDamageTotals: profile.auraPulseDamageTotals,
      totalPhysicalDamage: profile.totalPhysicalDamage,
      totalElementalDamage: profile.totalElementalDamage,
      totalPoisonDamage: profile.totalPoisonDamage,
      breakdown: profile.breakdown,
      damageComponents: profile.damageComponents.map((component) => ({
        label: component.label,
        source: component.source,
        damageType: component.damageType,
        timing: component.timing,
        damage: component.damage,
        baseDamage: component.baseDamage,
        poisonDamage: component.poisonDamage,
        includedInTotal: component.includedInTotal,
        sourceRefs: component.sourceRefs,
      })),
      ...(profile.auraPulseDamageComponents?.length
        ? {
            auraPulseDamageComponents: profile.auraPulseDamageComponents.map(
              (component) => ({
                label: component.label,
                source: component.source,
                damageType: component.damageType,
                timing: component.timing,
                damage: component.damage,
                baseDamage: component.baseDamage,
                poisonDamage: component.poisonDamage,
                includedInTotal: component.includedInTotal,
                sourceRefs: component.sourceRefs,
              })
            ),
          }
        : {}),
    },
  };

  return JSON.parse(JSON.stringify(summary)) as DamageRegressionExpected;
}
```

## `api/src/utils/damage-regression-snapshot.test.ts`

SHA-256: `586c7ca4231338f76666fcd8d80b27111eb79a9843fdb4da6d9044308c11b86d`

```typescript
import fs from "fs";
import path from "path";
import { CharacterData, CharacterResponse } from "../types";
import { enrichArmoryPayload } from "./armory-payload";
import { calculateDamage } from "./damage-calculator";
import {
  DamageRegressionExpected,
  getBestNoManualAuraProfileForSkillOptionId,
  summarizeDamageRegressionProfile,
} from "./damage-regression-snapshot";

interface DamageRegressionSample {
  skillName: string;
  gameMode: string;
  season: number;
  characterName: string;
  characterLevel: number;
  qualification: {
    targetSkill: {
      name?: string;
      baseLevel: number;
      effectiveLevel: number;
    };
    synergySkills?: Array<{
      name: string;
      baseLevel: number;
      effectiveLevel: number;
    }>;
    synergyBaseLevelTotal: number;
    maxedSynergyCount: number;
    targetToBestProfileRatio: number;
  };
  expected: DamageRegressionExpected;
  character: CharacterResponse;
}

interface DamageRegressionSnapshot {
  schemaVersion: number;
  criteria: {
    minSamplesPerSkill: number;
    minCharacterLevel: number;
    minTargetBaseLevel: number;
    minTargetEffectiveLevel: number;
    minTargetToBestProfileRatio: number;
    minSynergyBaseLevelTotal: number;
    minMaxedSynergyCount: number;
  };
  coverage: {
    skillsWithSamples: number;
    totalSamples: number;
  };
  samples: DamageRegressionSample[];
}

const snapshotPath = path.resolve(
  process.cwd(),
  "src",
  "fixtures",
  "damage-regression-snapshot.json"
);

function loadSnapshot(): DamageRegressionSnapshot {
  return JSON.parse(fs.readFileSync(snapshotPath, "utf8"));
}

describe("damage regression snapshot", () => {
  const snapshot = loadSnapshot();

  it("contains high-confidence multi-sample skill coverage", () => {
    expect(snapshot.schemaVersion).toBe(1);
    expect(snapshot.coverage.totalSamples).toBeGreaterThan(0);
    expect(snapshot.coverage.skillsWithSamples).toBeGreaterThan(0);

    const samplesBySkill = new Map<string, number>();
    snapshot.samples.forEach((sample) => {
      const key = `${sample.gameMode}:${sample.season}:${sample.skillName}`;
      samplesBySkill.set(key, (samplesBySkill.get(key) || 0) + 1);

      expect(sample.characterLevel).toBeGreaterThanOrEqual(
        snapshot.criteria.minCharacterLevel
      );
      expect(sample.qualification.targetSkill.baseLevel).toBeGreaterThanOrEqual(
        snapshot.criteria.minTargetBaseLevel
      );
      expect(
        sample.qualification.targetSkill.effectiveLevel
      ).toBeGreaterThanOrEqual(snapshot.criteria.minTargetEffectiveLevel);
      expect(
        sample.qualification.targetToBestProfileRatio
      ).toBeGreaterThanOrEqual(
        snapshot.criteria.minTargetToBestProfileRatio
      );

      const synergyCount = sample.qualification.synergySkills?.length || 0;
      if (synergyCount > 0) {
        expect(sample.qualification.synergyBaseLevelTotal).toBeGreaterThanOrEqual(
          Math.min(
            snapshot.criteria.minSynergyBaseLevelTotal,
            synergyCount * snapshot.criteria.minTargetBaseLevel
          )
        );
        expect(sample.qualification.maxedSynergyCount).toBeGreaterThanOrEqual(
          Math.min(snapshot.criteria.minMaxedSynergyCount, synergyCount)
        );
      }
    });

    samplesBySkill.forEach((count) => {
      expect(count).toBeGreaterThanOrEqual(
        snapshot.criteria.minSamplesPerSkill
      );
    });
  });

  it("matches saved damage summaries for every sampled character", () => {
    snapshot.samples.forEach((sample) => {
      const character = JSON.parse(
        JSON.stringify(sample.character)
      ) as CharacterData;
      enrichArmoryPayload(character);
      const calculation = calculateDamage(character);
      const target = getBestNoManualAuraProfileForSkillOptionId(
        calculation,
        sample.expected.skillOption.id
      );

      expect(target).toBeDefined();
      expect(
        summarizeDamageRegressionProfile(
          target!.skillOption,
          target!.profile
        )
      ).toEqual(sample.expected);
    });
  });

  it("covers every modeled Raise Skeletal Mage variant", () => {
    const variants = new Set(
      snapshot.samples
        .filter((sample) => sample.skillName === "Raise Skeletal Mage")
        .map(
          (sample) =>
            sample.expected.skillOption.summonVariant ||
            sample.expected.profile.summonVariant
        )
        .filter(Boolean)
    );

    expect(Array.from(variants).sort()).toEqual([
      "cold-mage",
      "fire-mage",
      "lightning-mage",
      "poison-mage",
    ]);
  });
});
```

## `api/src/scripts/generate-damage-regression-snapshot.ts`

SHA-256: `efbf6e87a0347cabe105518cfd2e3f19c5d35ae45ea3aa4824cb7f7884976827`

```typescript
import fs from "fs";
import path from "path";
import fetch from "node-fetch";
import { enrichArmoryPayload } from "../utils/armory-payload";
import { calculateDamage } from "../utils/damage-calculator";
import {
  getBestNoManualAuraProfile,
  getBestNoManualAuraProfileForSkillOptionId,
  getBestProfileForSourceSkill,
  getDamageProfileScore,
  summarizeDamageRegressionProfile,
} from "../utils/damage-regression-snapshot";
import { CharacterData, CharacterResponse, IItem } from "../types";

interface SkillUsageResponse {
  name: string;
  numOccurrences: number;
  totalSample: number;
  pct: number;
}

interface CharacterListResponse {
  total: number;
  characters: CharacterResponse[];
  breakdown: Record<string, number>;
}

interface GameTable {
  columns: string[];
  rowsByKey: Map<string, string[]>;
}

interface SkillLevelSummary {
  name: string;
  baseLevel: number;
  effectiveLevel: number;
}

interface QualifiedSample {
  skillName: string;
  gameMode: string;
  season: number;
  characterName: string;
  accountName?: string;
  characterLevel: number;
  qualification: {
    targetSkill: SkillLevelSummary;
    synergySkills: SkillLevelSummary[];
    synergyBaseLevelTotal: number;
    maxedSynergyCount: number;
    targetProfileAverage: number;
    bestProfileAverage: number;
    targetToBestProfileRatio: number;
    reasons: string[];
  };
  expected: ReturnType<typeof summarizeDamageRegressionProfile>;
  character: CharacterResponse;
}

interface SkippedSkill {
  skillName: string;
  gameMode: string;
  season: number;
  totalCandidates: number;
  evaluatedCandidates: number;
  reasonCounts: Record<string, number>;
}

interface DamageRegressionSnapshot {
  schemaVersion: 1;
  generatedAt: string;
  source: {
    apiBaseUrl: string;
    season: number;
    gameModes: string[];
  };
  criteria: {
    targetSamplesPerSkill: number;
    minSamplesPerSkill: number;
    candidatePageSize: number;
    minCharacterLevel: number;
    minTargetBaseLevel: number;
    minTargetEffectiveLevel: number;
    minTargetToBestProfileRatio: number;
    minSynergyBaseLevelTotal: number;
    minMaxedSynergyCount: number;
    maxEvaluatedCandidatesPerSkill: number;
  };
  coverage: {
    skillsConsidered: number;
    skillsWithSamples: number;
    totalSamples: number;
  };
  samples: QualifiedSample[];
  skippedSkills: SkippedSkill[];
}

const API_BASE_URL =
  process.env.DAMAGE_REGRESSION_API_BASE_URL || "https://api.pd2.tools/api/v1";
const SEASON = Number(process.env.DAMAGE_REGRESSION_SEASON || "13");
const GAME_MODES = (process.env.DAMAGE_REGRESSION_GAME_MODES || "softcore")
  .split(",")
  .map((value) => value.trim())
  .filter(Boolean);
const TARGET_SAMPLES_PER_SKILL = Number(
  process.env.DAMAGE_REGRESSION_TARGET_SAMPLES_PER_SKILL || "3"
);
const MIN_SAMPLES_PER_SKILL = Number(
  process.env.DAMAGE_REGRESSION_MIN_SAMPLES_PER_SKILL || "2"
);
const CANDIDATE_PAGE_SIZE = Number(
  process.env.DAMAGE_REGRESSION_CANDIDATE_PAGE_SIZE || "50"
);
const MAX_EVALUATED_CANDIDATES_PER_SKILL = Number(
  process.env.DAMAGE_REGRESSION_MAX_EVALUATED_CANDIDATES_PER_SKILL || "20"
);
const MIN_CHARACTER_LEVEL = Number(
  process.env.DAMAGE_REGRESSION_MIN_CHARACTER_LEVEL || "80"
);
const MIN_TARGET_BASE_LEVEL = Number(
  process.env.DAMAGE_REGRESSION_MIN_TARGET_BASE_LEVEL || "20"
);
const MIN_TARGET_EFFECTIVE_LEVEL = Number(
  process.env.DAMAGE_REGRESSION_MIN_TARGET_EFFECTIVE_LEVEL || "20"
);
const MIN_TARGET_TO_BEST_PROFILE_RATIO = Number(
  process.env.DAMAGE_REGRESSION_MIN_TARGET_TO_BEST_PROFILE_RATIO || "0.5"
);
const MIN_SYNERGY_BASE_LEVEL_TOTAL = Number(
  process.env.DAMAGE_REGRESSION_MIN_SYNERGY_BASE_LEVEL_TOTAL || "40"
);
const MIN_MAXED_SYNERGY_COUNT = Number(
  process.env.DAMAGE_REGRESSION_MIN_MAXED_SYNERGY_COUNT || "2"
);
const REQUEST_DELAY_MS = Number(
  process.env.DAMAGE_REGRESSION_REQUEST_DELAY_MS || "150"
);
const MAX_SKILLS = Number(process.env.DAMAGE_REGRESSION_MAX_SKILLS || "0");
const REQUIRED_MAGE_VARIANTS = [
  "cold-mage",
  "fire-mage",
  "lightning-mage",
  "poison-mage",
] as const;

const OUTPUT_PATH = path.resolve(
  process.cwd(),
  "src",
  "fixtures",
  "damage-regression-snapshot.json"
);

function delay(ms: number): Promise<void> {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function normalizeName(name: string): string {
  return name.trim().toLowerCase();
}

function parseGameTable(fileName: string, keyColumn: string): GameTable {
  const filePath = path.resolve(
    process.cwd(),
    "src",
    "game-data",
    "pd2",
    "season-13",
    fileName
  );
  const lines = fs.readFileSync(filePath, "utf8").trimEnd().split(/\r?\n/);
  const columns = lines[0].split("\t");
  const keyIndex = columns.indexOf(keyColumn);
  const rowsByKey = new Map<string, string[]>();

  lines.slice(1).forEach((line) => {
    const cells = line.split("\t");
    rowsByKey.set(cells[keyIndex], cells);
  });

  return { columns, rowsByKey };
}

function getGameRow(table: GameTable, key: string): string[] | undefined {
  const direct = table.rowsByKey.get(key);
  if (direct) {
    return direct;
  }

  const normalizedKey = normalizeName(key);
  return Array.from(table.rowsByKey.entries()).find(
    ([rowKey]) => normalizeName(rowKey) === normalizedKey
  )?.[1];
}

function getGameCell(
  table: GameTable,
  row: string[],
  columnName: string
): string {
  const index = table.columns.indexOf(columnName);
  return index >= 0 ? row[index] || "" : "";
}

function getGameNumber(
  table: GameTable,
  row: string[],
  columnName: string
): number {
  const value = Number(getGameCell(table, row, columnName));
  return Number.isFinite(value) ? value : 0;
}

function isLikelyModeledDamageSkill(
  skillsTable: GameTable,
  skillName: string
): boolean {
  const row = getGameRow(skillsTable, skillName);
  if (!row) {
    return false;
  }

  if (getGameNumber(skillsTable, row, "SrcDam") > 0) {
    return true;
  }

  if (
    (getGameCell(skillsTable, row, "MinDam") &&
      getGameCell(skillsTable, row, "MaxDam")) ||
    (getGameCell(skillsTable, row, "EMin") &&
      getGameCell(skillsTable, row, "EMax"))
  ) {
    return true;
  }

  if (
    getGameCell(skillsTable, row, "summon") ||
    getGameCell(skillsTable, row, "pettype")
  ) {
    return true;
  }

  return skillsTable.columns.some(
    (columnName, index) =>
      /^(?:srv|clt)missile/.test(columnName) && Boolean(row[index])
  );
}

function getReferencedSynergySkills(
  skillsTable: GameTable,
  skillName: string
): string[] {
  const row = getGameRow(skillsTable, skillName);
  if (!row) {
    return [];
  }

  const references = new Set<string>();
  const rowText = row.join("\t");
  const skillReferencePattern = /skill\('([^']+)'\.blvl\)/g;
  let match: RegExpExecArray | null;
  while ((match = skillReferencePattern.exec(rowText))) {
    if (normalizeName(match[1]) !== normalizeName(skillName)) {
      references.add(match[1]);
    }
  }

  return Array.from(references).sort();
}

function getSkillLevel(
  character: CharacterResponse,
  skillName: string
): SkillLevelSummary {
  const normalizedSkillName = normalizeName(skillName);
  const realSkill = (character.realSkills || [])
    .filter(
      (skill): skill is { skill: string; level: number; baseLevel?: number } =>
        typeof skill === "object" &&
        skill !== null &&
        "skill" in skill &&
        "level" in skill
    )
    .find((skill) => normalizeName(String(skill.skill)) === normalizedSkillName);
  const baseSkill = (character.character?.skills || []).find(
    (skill) => normalizeName(skill.name) === normalizedSkillName
  );
  const baseLevel = realSkill?.baseLevel ?? baseSkill?.level ?? 0;
  const effectiveLevel = realSkill?.level ?? baseSkill?.level ?? 0;

  return {
    name: skillName,
    baseLevel,
    effectiveLevel,
  };
}

function getItemProperties(item: IItem): (string | null)[] {
  if (Array.isArray(item.properties)) {
    return item.properties.filter((property) => property !== undefined);
  }

  if (Array.isArray(item.modifiers)) {
    return item.modifiers
      .map((modifier) => modifier.label)
      .filter((label): label is string => Boolean(label));
  }

  return [];
}

function compactItem(item: IItem): IItem {
  const base = item.base || {
    id: item.base_code || String(item.id),
    category: item.category || "",
    codes: {},
    name: item.name,
    type: "",
    type_code: "",
  };
  const compact: Partial<IItem> = {
    id: item.id,
    hash: item.hash || String(item.id),
    name: item.name,
    category: item.category || base.category,
    base_code: item.base_code || base.id,
    base: {
      id: base.id,
      category: base.category,
      codes: base.codes || {},
      name: base.name,
      type: base.type,
      type_code: base.type_code,
      damage: base.damage,
      stat_bonus: base.stat_bonus,
    } as IItem["base"],
    location: {
      zone: item.location?.zone || "",
      storage: item.location?.storage || "",
      equipment: item.location?.equipment,
    } as IItem["location"],
    properties: getItemProperties(item),
    damage: item.damage,
  };

  return compact as IItem;
}

function compactCharacter(character: CharacterResponse): CharacterResponse {
  return {
    accountName: character.accountName,
    lastUpdated: character.lastUpdated,
    nullReason: character.nullReason,
    character: character.character
      ? {
          name: character.character.name,
          status: character.character.status,
          class: character.character.class,
          attributes: character.character.attributes,
          level: character.character.level,
          skills: character.character.skills,
          season: character.character.season,
        } as CharacterResponse["character"]
      : null,
    items: Array.isArray(character.items)
      ? character.items.map(compactItem)
      : null,
    mercenary: character.mercenary
      ? {
          id: character.mercenary.id,
          name_id: character.mercenary.name_id,
          type: character.mercenary.type,
          experience: character.mercenary.experience,
          name: character.mercenary.name,
          description: character.mercenary.description,
          items: Array.isArray(character.mercenary.items)
            ? character.mercenary.items.map(compactItem)
            : [],
        }
      : character.mercenary,
    realSkills: character.realSkills?.map((skill) => ({
      skill: skill.skill,
      level: skill.level,
      baseLevel: skill.baseLevel,
    })),
    realStats: character.realStats
      ? {
          ...character.realStats,
        }
      : undefined,
  };
}

async function fetchJson<T>(
  endpoint: string,
  params: Record<string, string | number | undefined> = {}
): Promise<T> {
  const url = new URL(`${API_BASE_URL}${endpoint}`);
  Object.entries(params).forEach(([key, value]) => {
    if (value !== undefined) {
      url.searchParams.set(key, String(value));
    }
  });

  const response = await fetch(url.toString());
  if (!response.ok) {
    throw new Error(`${response.status} ${response.statusText}: ${url}`);
  }

  await delay(REQUEST_DELAY_MS);
  return (await response.json()) as T;
}

async function getSkillUsage(gameMode: string): Promise<SkillUsageResponse[]> {
  return fetchJson<SkillUsageResponse[]>("/characters/stats/skill-usage", {
    gameMode,
    season: SEASON,
    minLevel: MIN_CHARACTER_LEVEL,
  });
}

async function getCandidateCharacters(
  skillName: string,
  gameMode: string
): Promise<CharacterListResponse> {
  return fetchJson<CharacterListResponse>("/characters", {
    gameMode,
    season: SEASON,
    minLevel: MIN_CHARACTER_LEVEL,
    page: 1,
    pageSize: CANDIDATE_PAGE_SIZE,
    skills: JSON.stringify([
      { name: skillName, minLevel: MIN_TARGET_BASE_LEVEL },
    ]),
  });
}

function addSkip(reasonCounts: Record<string, number>, reason: string): void {
  reasonCounts[reason] = (reasonCounts[reason] || 0) + 1;
}

function qualifyCharacter(
  character: CharacterResponse,
  skillName: string,
  gameMode: string,
  skillsTable: GameTable
): { sample?: QualifiedSample; reason?: string } {
  const compactedCharacter = compactCharacter(character);
  if (!compactedCharacter.character || !Array.isArray(compactedCharacter.items)) {
    return { reason: "missing-character-or-items" };
  }

  const characterData = compactedCharacter as CharacterData;
  enrichArmoryPayload(characterData);
  const calculation = calculateDamage(characterData);
  const target = getBestProfileForSourceSkill(calculation, skillName);
  if (!target) {
    return { reason: "not-modeled-damage-skill" };
  }

  const bestProfile = getBestNoManualAuraProfile(calculation);
  if (!bestProfile) {
    return { reason: "missing-best-profile" };
  }

  const targetSkill = getSkillLevel(compactedCharacter, skillName);
  if (targetSkill.baseLevel < MIN_TARGET_BASE_LEVEL) {
    return { reason: "target-base-level-too-low" };
  }
  if (targetSkill.effectiveLevel < MIN_TARGET_EFFECTIVE_LEVEL) {
    return { reason: "target-effective-level-too-low" };
  }

  const synergySkills = getReferencedSynergySkills(skillsTable, skillName).map(
    (synergyName) => getSkillLevel(compactedCharacter, synergyName)
  );
  const synergyBaseLevelTotal = synergySkills.reduce(
    (total, skill) => total + skill.baseLevel,
    0
  );
  const maxedSynergyCount = synergySkills.filter(
    (skill) => skill.baseLevel >= MIN_TARGET_BASE_LEVEL
  ).length;
  const requiredSynergyBaseLevelTotal =
    synergySkills.length > 0
      ? Math.min(
          MIN_SYNERGY_BASE_LEVEL_TOTAL,
          synergySkills.length * MIN_TARGET_BASE_LEVEL
        )
      : 0;
  const requiredMaxedSynergyCount =
    synergySkills.length > 0
      ? Math.min(MIN_MAXED_SYNERGY_COUNT, synergySkills.length)
      : 0;

  if (synergyBaseLevelTotal < requiredSynergyBaseLevelTotal) {
    return { reason: "synergy-base-total-too-low" };
  }
  if (maxedSynergyCount < requiredMaxedSynergyCount) {
    return { reason: "not-enough-maxed-synergies" };
  }

  const targetProfileAverage = getDamageProfileScore(target.profile);
  const bestProfileAverage = getDamageProfileScore(bestProfile);
  const targetToBestProfileRatio =
    bestProfileAverage > 0 ? targetProfileAverage / bestProfileAverage : 0;
  if (targetToBestProfileRatio < MIN_TARGET_TO_BEST_PROFILE_RATIO) {
    return { reason: "target-profile-not-main-damage" };
  }

  return {
    sample: {
      skillName,
      gameMode,
      season: SEASON,
      characterName: compactedCharacter.character.name,
      accountName: compactedCharacter.accountName,
      characterLevel: compactedCharacter.character.level,
      qualification: {
        targetSkill,
        synergySkills,
        synergyBaseLevelTotal,
        maxedSynergyCount,
        targetProfileAverage,
        bestProfileAverage,
        targetToBestProfileRatio: Number(
          targetToBestProfileRatio.toFixed(4)
        ),
        reasons: [
          `target base level ${targetSkill.baseLevel}`,
          `target effective level ${targetSkill.effectiveLevel}`,
          `synergy base total ${synergyBaseLevelTotal}`,
          `target profile ratio ${targetToBestProfileRatio.toFixed(4)}`,
        ],
      },
      expected: summarizeDamageRegressionProfile(
        target.skillOption,
        target.profile
      ),
      character: compactedCharacter,
    },
  };
}

export function addRequiredMageVariantSamples(
  samples: QualifiedSample[]
): void {
  const sourceSample = samples.find(
    (sample) => sample.skillName === "Raise Skeletal Mage"
  );
  if (!sourceSample) {
    return;
  }

  const existingVariants = new Set(
    samples
      .filter((sample) => sample.skillName === "Raise Skeletal Mage")
      .map(
        (sample) =>
          sample.expected.skillOption.summonVariant ||
          sample.expected.profile.summonVariant
      )
      .filter(Boolean)
  );
  const character = structuredClone(sourceSample.character) as CharacterData;
  enrichArmoryPayload(character);
  const calculation = calculateDamage(character);

  REQUIRED_MAGE_VARIANTS.forEach((variant) => {
    if (existingVariants.has(variant)) {
      return;
    }

    const target = getBestNoManualAuraProfileForSkillOptionId(
      calculation,
      `Raise Skeletal Mage::${variant}`
    );
    if (!target) {
      throw new Error(
        `No Raise Skeletal Mage ${variant} profile for ${sourceSample.characterName}`
      );
    }

    const targetProfileAverage = getDamageProfileScore(target.profile);
    const targetToBestProfileRatio =
      sourceSample.qualification.bestProfileAverage > 0
        ? targetProfileAverage /
          sourceSample.qualification.bestProfileAverage
        : 0;
    if (targetToBestProfileRatio < MIN_TARGET_TO_BEST_PROFILE_RATIO) {
      throw new Error(
        `Raise Skeletal Mage ${variant} profile ratio ${targetToBestProfileRatio.toFixed(
          4
        )} is below ${MIN_TARGET_TO_BEST_PROFILE_RATIO}`
      );
    }

    samples.push({
      ...sourceSample,
      qualification: {
        ...sourceSample.qualification,
        targetProfileAverage,
        targetToBestProfileRatio: Number(
          targetToBestProfileRatio.toFixed(4)
        ),
        reasons: [
          `target variant ${variant}`,
          ...sourceSample.qualification.reasons.filter(
            (reason) => !reason.startsWith("target profile ratio ")
          ),
          `target profile ratio ${targetToBestProfileRatio.toFixed(4)}`,
        ],
      },
      expected: summarizeDamageRegressionProfile(
        target.skillOption,
        target.profile
      ),
    });
  });
}

async function main(): Promise<void> {
  const skillsTable = parseGameTable("Skills.txt", "skill");
  const samples: QualifiedSample[] = [];
  const skippedSkills: SkippedSkill[] = [];
  let skillsConsidered = 0;

  for (const gameMode of GAME_MODES) {
    const usage = await getSkillUsage(gameMode);
    const skillNames = usage
      .filter((skill) => skill.numOccurrences >= MIN_SAMPLES_PER_SKILL)
      .filter((skill) => isLikelyModeledDamageSkill(skillsTable, skill.name))
      .map((skill) => skill.name)
      .slice(0, MAX_SKILLS > 0 ? MAX_SKILLS : undefined);

    for (const skillName of skillNames) {
      skillsConsidered += 1;
      const candidates = await getCandidateCharacters(skillName, gameMode);
      const reasonCounts: Record<string, number> = {};
      const qualified: QualifiedSample[] = [];
      let evaluatedCandidates = 0;

      for (const character of candidates.characters) {
        if (
          qualified.length >= TARGET_SAMPLES_PER_SKILL ||
          evaluatedCandidates >= MAX_EVALUATED_CANDIDATES_PER_SKILL
        ) {
          break;
        }

        evaluatedCandidates += 1;
        try {
          const result = qualifyCharacter(
            character,
            skillName,
            gameMode,
            skillsTable
          );
          if (result.sample) {
            qualified.push(result.sample);
          } else if (result.reason) {
            addSkip(reasonCounts, result.reason);
          }
        } catch (error) {
          addSkip(
            reasonCounts,
            error instanceof Error ? error.message : String(error)
          );
        }

        if (
          evaluatedCandidates >= 3 &&
          reasonCounts["not-modeled-damage-skill"] === evaluatedCandidates
        ) {
          break;
        }
      }

      qualified.sort((left, right) => {
        const leftScore = [
          left.qualification.targetSkill.baseLevel,
          left.qualification.synergyBaseLevelTotal,
          left.qualification.targetToBestProfileRatio,
          left.qualification.targetProfileAverage,
          left.characterLevel,
        ];
        const rightScore = [
          right.qualification.targetSkill.baseLevel,
          right.qualification.synergyBaseLevelTotal,
          right.qualification.targetToBestProfileRatio,
          right.qualification.targetProfileAverage,
          right.characterLevel,
        ];

        for (let index = 0; index < leftScore.length; index += 1) {
          if (leftScore[index] !== rightScore[index]) {
            return rightScore[index] - leftScore[index];
          }
        }

        return left.characterName.localeCompare(right.characterName);
      });

      if (qualified.length >= MIN_SAMPLES_PER_SKILL) {
        samples.push(...qualified.slice(0, TARGET_SAMPLES_PER_SKILL));
      } else {
        skippedSkills.push({
          skillName,
          gameMode,
          season: SEASON,
          totalCandidates: candidates.total,
          evaluatedCandidates,
          reasonCounts,
        });
      }

      console.log(
        `${gameMode} ${skillName}: ${qualified.length} qualified from ${evaluatedCandidates}/${candidates.total} candidates`
      );
    }
  }

  addRequiredMageVariantSamples(samples);

  const snapshot: DamageRegressionSnapshot = {
    schemaVersion: 1,
    generatedAt: new Date().toISOString(),
    source: {
      apiBaseUrl: API_BASE_URL,
      season: SEASON,
      gameModes: GAME_MODES,
    },
    criteria: {
      targetSamplesPerSkill: TARGET_SAMPLES_PER_SKILL,
      minSamplesPerSkill: MIN_SAMPLES_PER_SKILL,
      candidatePageSize: CANDIDATE_PAGE_SIZE,
      minCharacterLevel: MIN_CHARACTER_LEVEL,
      minTargetBaseLevel: MIN_TARGET_BASE_LEVEL,
      minTargetEffectiveLevel: MIN_TARGET_EFFECTIVE_LEVEL,
      minTargetToBestProfileRatio: MIN_TARGET_TO_BEST_PROFILE_RATIO,
      minSynergyBaseLevelTotal: MIN_SYNERGY_BASE_LEVEL_TOTAL,
      minMaxedSynergyCount: MIN_MAXED_SYNERGY_COUNT,
      maxEvaluatedCandidatesPerSkill: MAX_EVALUATED_CANDIDATES_PER_SKILL,
    },
    coverage: {
      skillsConsidered,
      skillsWithSamples: new Set(
        samples.map((sample) => `${sample.gameMode}:${sample.skillName}`)
      ).size,
      totalSamples: samples.length,
    },
    samples,
    skippedSkills,
  };

  fs.mkdirSync(path.dirname(OUTPUT_PATH), { recursive: true });
  fs.writeFileSync(OUTPUT_PATH, `${JSON.stringify(snapshot, null, 2)}\n`);

  console.log(
    `Wrote ${samples.length} damage regression samples for ${snapshot.coverage.skillsWithSamples}/${skillsConsidered} skill-mode pairs to ${OUTPUT_PATH}`
  );
}

if (require.main === module) {
  void main().catch((error: unknown) => {
    console.error(error);
    process.exit(1);
  });
}
```

## `api/src/scripts/refresh-damage-regression-snapshot.ts`

SHA-256: `85a29199cd27bf0e50eb65c5688e2fd143bf43d956c717643beded24d6d78525`

```typescript
import fs from "fs";
import path from "path";
import { CharacterData } from "../types";
import { enrichArmoryPayload } from "../utils/armory-payload";
import { calculateDamage } from "../utils/damage-calculator";
import {
  getBestNoManualAuraProfileForSkillOptionId,
  summarizeDamageRegressionProfile,
} from "../utils/damage-regression-snapshot";

interface StoredSample {
  skillName: string;
  characterName: string;
  character: CharacterData;
  expected: {
    skillOption: { id: string };
  };
}

interface StoredSnapshot {
  samples: StoredSample[];
}

const snapshotPath = path.resolve(
  process.cwd(),
  "src",
  "fixtures",
  "damage-regression-snapshot.json"
);

function main() {
  const snapshot = JSON.parse(
    fs.readFileSync(snapshotPath, "utf8")
  ) as StoredSnapshot;

  snapshot.samples.forEach((sample) => {
    const character = structuredClone(sample.character);
    enrichArmoryPayload(character);
    const calculation = calculateDamage(character);
    const target = getBestNoManualAuraProfileForSkillOptionId(
      calculation,
      sample.expected.skillOption.id
    );
    if (!target) {
      throw new Error(
        `No profile for ${sample.skillName} (${sample.characterName}) option ${sample.expected.skillOption.id}`
      );
    }

    sample.expected = summarizeDamageRegressionProfile(
      target.skillOption,
      target.profile
    );
  });

  fs.writeFileSync(snapshotPath, `${JSON.stringify(snapshot, null, 2)}\n`);
  console.log(`Refreshed ${snapshot.samples.length} samples in ${snapshotPath}`);
}

main();
```

## `api/package.json`

SHA-256: `223e1611e0180f28449f2da411f0ba696a054356a98a81bfc31f0353b5452145`

```json
{
  "name": "pd2-tools-api",
  "version": "1.0.0",
  "description": "pd2.tools API",
  "main": "dist/index.js",
  "scripts": {
    "test": "tsc --noEmit && jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "ts-node src/index.ts",
    "economy": "node dist/jobs/economy.js",
    "jobs": "node dist/jobs.js",
    "damage:snapshot": "ts-node src/scripts/generate-damage-regression-snapshot.ts",
    "damage:snapshot:refresh": "ts-node src/scripts/refresh-damage-regression-snapshot.ts",
    "damage:audit": "ts-node src/scripts/audit-damage-outliers.ts",
    "damage:stress": "ts-node src/scripts/stress-damage-calculator.ts",
    "damage:qa": "tsc --noEmit && jest --runInBand src/utils/damage-calculator.test.ts --no-forceExit && npm run damage:audit",
    "typecheck": "tsc --noEmit",
    "lint": "eslint ."
  },
  "author": "coleestrin",
  "license": "MIT",
  "dependencies": {
    "@2toad/profanity": "^3.2.0",
    "@google/genai": "^0.14.1",
    "compression": "1.7.5",
    "cors": "2.8.5",
    "date-fns": "^4.1.0",
    "dotenv": "^16.4.7",
    "express": "4.21.1",
    "express-rate-limit": "7.4.1",
    "groq-sdk": "^0.37.0",
    "helmet": "8.0.0",
    "morgan": "^1.10.1",
    "node-cache": "^5.1.2",
    "node-color-log": "^12.0.1",
    "node-cron": "^4.2.1",
    "node-fetch": "2.7.0",
    "pg": "^8.16.0",
    "redis": "^4.7.0",
    "socket.io-client": "2.5.0"
  },
  "devDependencies": {
    "@eslint/js": "^9.39.1",
    "@types/compression": "1.7.5",
    "@types/cors": "^2.8.17",
    "@types/eslint__js": "^8.42.3",
    "@types/express": "5.0.0",
    "@types/jest": "^29.5.14",
    "@types/morgan": "^1.9.10",
    "@types/node": "22.9.3",
    "@types/node-cron": "^3.0.11",
    "@types/node-fetch": "^2.6.13",
    "@types/pg": "^8.15.4",
    "@types/socket.io-client": "1.4.36",
    "@types/supertest": "^6.0.3",
    "eslint": "^9.39.1",
    "jest": "^29.7.0",
    "supertest": "^7.1.0",
    "ts-jest": "^29.3.2",
    "ts-node": "^10.9.2",
    "typescript": "5.7.2",
    "typescript-eslint": "^8.48.0"
  }
}
```
