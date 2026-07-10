# 02 — 캐릭 카드 데이터 스키마 · 시너지 · 가챠

## 1. 설계 요약

- 캐릭터 = **카드 1장**
- 스킬트리 없음
- 스킬은 카드당 **1~2개** (평타 별도 또는 스킬0=평타)
- 성장 핵심은 **파티 강화 + 계정 재화**
- 카드 개별은 가벼운 레벨/돌파 정도만 (선택)

---

## 2. CharacterCard (캐릭 정의 — 마스터 데이터)

런타임 인스턴스와 분리. ScriptableObject 또는 JSON.

```json
{
  "id": "char_1001",
  "nameKey": "name.knight_aria",
  "rarity": 3,
  "role": "DPS",
  "element": "Fire",
  "tags": ["Front", "Slash", "Fire"],
  "baseStats": {
    "hp": 1200,
    "atk": 100,
    "def": 40,
    "aspd": 1.0,
    "crit": 0.05
  },
  "statGrowthPerLevel": {
    "hp": 80,
    "atk": 8,
    "def": 3
  },
  "basicAttack": {
    "skillId": "sk_basic_slash",
    "coefficient": 1.0
  },
  "skills": [
    { "skillId": "sk_flame_slash", "unlockLevel": 1 },
    { "skillId": "sk_guard_break", "unlockLevel": 1 }
  ],
  "art": {
    "portrait": "Art/Chars/1001/portrait",
    "prefab": "Prefabs/Chars/Char_1001",
    "animSet": "Anim/Chars/1001"
  },
  "gacha": {
    "poolIds": ["pool_standard"],
    "weightGroup": "R3"
  },
  "flavorKey": "flavor.knight_aria"
}
```

### 필드 설명

| 필드 | 설명 |
|------|------|
| `id` | 고유 키 (불변) |
| `rarity` | 1~5 등. 가챠 가중·베이스 스탯 밴드 |
| `role` | `Tank` / `DPS` / `Support` (AI 우선순위용) |
| `element` | 속성. 필드 보정·시너지 |
| `tags` | 시너지·필터용 문자열 집합 |
| `baseStats` | 1레벨 기준 |
| `skills` | 자동 시전 후보 (1~2) |
| `art` | 프리팹·애니 세트 경로 |

### Enum 권장

```text
Rarity: N, R, SR, SSR, UR  또는 1..5
Role: Tank, DPS, Support
Element: None, Fire, Water, Wind, Light, Dark  (초기 3~4개만 사용)
```

---

## 3. OwnedCard (보유 인스턴스 — 세이브)

```json
{
  "instanceId": "uuid",
  "cardId": "char_1001",
  "level": 12,
  "exp": 340,
  "breakthrough": 0,
  "obtainedAt": "2026-07-10T00:00:00Z"
}
```

| 필드 | 설명 |
|------|------|
| `level` | 개별 레벨 (너무 깊게 가지 말 것, 캡 권장) |
| `breakthrough` | 중복 소모 돌파 (선택). 없으면 중복=재화 변환만 |

**원칙:** 개별 육성 깊이를 깊게 만들지 말 것. 파워의 본체는 파티 강화.

---

## 4. Skill 정의

```json
{
  "id": "sk_flame_slash",
  "nameKey": "skill.flame_slash",
  "type": "ActiveDamage",
  "target": "EnemySingle",
  "cooldownSec": 8,
  "spCost": 0,
  "coefficient": 1.8,
  "element": "Fire",
  "effects": [
    { "kind": "Damage", "valueFrom": "ATK", "mul": 1.8 }
  ],
  "aiPriority": 50,
  "vfxKey": "vfx_slash_fire",
  "animTrigger": "skill"
}
```

### type / target (초기 최소 세트)

| type | 설명 |
|------|------|
| `BasicAttack` | 평타 |
| `ActiveDamage` | 쿨 스킬 딜 |
| `AoEDamage` | 광역 |
| `Buff` | 아군 버프 |
| `Heal` | 힐 |
| `Debuff` | 적 디버프 |

| target | 설명 |
|--------|------|
| `EnemySingle` | 현재 타겟 |
| `EnemyAll` | 적 전체(또는 화면 내) |
| `AllyLowestHp` | 체력 최저 아군 |
| `Self` | 자신 |
| `PartyAll` | 파티 전체 |

### AI

- `aiPriority` 높을수록 쿨 완료 시 먼저 사용  
- 동일 시 리스트 앞순서  
- SP 없으면 초기 가능 (방치 단순화 시 cost=0 권장)

---

## 5. 시너지 (파티 태그)

캐릭별 트리가 아니라 **편성 조합**으로만 발동.

```json
{
  "id": "syn_fire3",
  "nameKey": "syn.fire_trio",
  "require": { "tag": "Fire", "count": 3 },
  "bonuses": [
    { "stat": "atk", "mul": 0.15 },
    { "stat": "fireDamage", "mul": 0.10 }
  ]
}
```

### MVP 시너지 예시 (3~4개)

| ID | 조건 | 효과 |
|----|------|------|
| `syn_fire2` | Fire 태그 2+ | 공격 +10% |
| `syn_front2` | Front 2+ | 방어 +10% |
| `syn_balance` | Tank1+DPS1+Support1 | 전원 HP +12% |
| `syn_slash3` | Slash 3 | 평타 계수 +0.15 |

**밸런스 규칙**

- 시너지 중첩 상한 (예: 곱연산 총합 캡)
- SSR 한 장으로 시너지 단독 완성 금지(가능하면)
- 신규 캐릭은 **기존 태그 재사용** 우선

---

## 6. 파티 · 파티 강화

### Party

```json
{
  "partyId": "party_1",
  "name": "제1원정대",
  "slots": ["instance_a", "instance_b", "instance_c"],
  "assignedFieldId": "field_forest",
  "difficulty": 1,
  "upgradeLevels": {
    "atk": 5,
    "hp": 4,
    "aspd": 2
  },
  "isActive": true
}
```

- 슬롯 고정 **3**
- 빈 슬롯 허용 여부: MVP는 **3명 필수** 권장

### PartyUpgrade (마스터)

```json
{
  "id": "up_atk",
  "nameKey": "upgrade.party_atk",
  "stat": "atk",
  "perLevel": { "mul": 0.02 },
  "cost": { "soft": [100, 150, 200], "curve": "linear" },
  "maxLevel": 50
}
```

MVP 강화 줄 예:

1. 파티 공격력  
2. 파티 최대 HP  
3. 파티 공격 속도 (또는 드롭 배율)

---

## 7. 필드 · 난이도

```json
{
  "id": "field_forest",
  "nameKey": "field.forest",
  "theme": "Forest",
  "recommendedPower": 500,
  "monsterTable": [
    { "monsterId": "mob_wolf", "weight": 70 },
    { "monsterId": "mob_boar", "weight": 30 }
  ],
  "baseRewards": {
    "softPerMinute": 20,
    "expPerKill": 10
  },
  "difficulties": [
    { "level": 1, "enemyHpMul": 1.0, "enemyAtkMul": 1.0, "rewardMul": 1.0 },
    { "level": 2, "enemyHpMul": 1.6, "enemyAtkMul": 1.3, "rewardMul": 1.5 },
    { "level": 3, "enemyHpMul": 2.4, "enemyAtkMul": 1.7, "rewardMul": 2.2 }
  ]
}
```

**맵 재활용:** 동일 `field` + `difficulty` 배율만 변경.

---

## 8. 가챠

### Pool

```json
{
  "id": "pool_standard",
  "cost": { "currency": "gem", "amount": 100 },
  "pity": { "hard": 50, "guaranteedRarity": 4 },
  "rates": [
    { "rarity": 5, "p": 0.01 },
    { "rarity": 4, "p": 0.09 },
    { "rarity": 3, "p": 0.30 },
    { "rarity": 2, "p": 0.60 }
  ]
}
```

### 중복 처리 (택1, MVP는 B 권장)

| 방식 | 내용 |
|------|------|
| A | 돌파 재료 |
| **B** | 즉시 소프트 재화/조각 |
| C | A+B 혼합 |

---

## 9. 경제 (심플)

| 재화 | 용도 |
|------|------|
| `soft` (골드) | 파티 강화, 소모 |
| `gem` (유료성/희귀) | 가챠 (싱글에선 스테이지 보상·일일) |

MVP 재화 **2종 초과 금지** 권장.

---

## 10. 리더보드 점수 (싱글)

예시 식 (조정 가능):

```text
score = floor(
    totalSoftEarned
  + totalKills * 10
  + highestFieldClear * 1000
  + sum(partyUpgradeLevels) * 50
  + collectionCount * 20
)
```

- 부정 방지: 싱글 로컬은 신뢰 제한 → 추후 서버 검증  
- MVP: 점수 표시 + 복사/스텁 제출

---

## 11. Unity 구현 메모

- 마스터: `ScriptableObject` 또는 Addressables JSON  
- 세이브: `OwnedCard[]`, `Party[]`, currencies, upgrades  
- 신규 캐릭 추가 절차:

```text
1. CharacterCard JSON/SO 추가
2. Skill 참조 확인
3. art prefab 슬롯 (플레이스홀더 OK)
4. gacha pool weight 등록
5. (선택) 시너지 태그 문서 업데이트
```

코드에 캐릭 하드코딩 금지.
