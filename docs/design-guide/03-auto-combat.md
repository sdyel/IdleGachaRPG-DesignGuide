# 03 — 자동 전투 의사코드 · 파티 AI

## 1. 목표 레벨

| 버전 | 내용 | 시점 |
|------|------|------|
| **V1** | 단일 타겟, 쿨마다 스킬, 단순 접근/제자리 | **MVP** |
| V2 | Role 가중 (탱 어그로, 힐 우선) | v1.0 |
| V3 | 지형·연계·조건부 스킬 | 후순위 |

유저 재미는 AI 지능보다 **수치·가챠·시너지**에서 온다. V1로 충분.

---

## 2. 전투 컨텍스트

```text
BattleContext
  party: Unit[3]          // 아군
  enemies: List<Unit>     // 필드 몬스터
  fieldId, difficulty
  time, rewardsAccumulator
  state: Running | PartyDead | ManualStop | TimeUp
```

```text
Unit
  card / monster
  hp, maxHp, atk, def, aspd
  skills[] with cooldownRemaining
  target: Unit?
  status: Alive | Dead
  position (optional for V1)
```

---

## 3. 메인 루프 (의사코드)

```text
function BattleMainLoop(dt):
  if state != Running: return

  // 1) 스폰 / 웨이브 유지
  MaintainEnemyPopulation()

  // 2) 아군 업데이트
  for unit in party where Alive:
    TickCooldowns(unit, dt)
    UpdateAI(unit, dt)

  // 3) 적 업데이트
  for enemy in enemies where Alive:
    TickCooldowns(enemy, dt)
    UpdateEnemyAI(enemy, dt)

  // 4) 버프/도트
  TickStatusEffects(dt)

  // 5) 종료 조건
  if AllPartyDead():
    state = PartyDead
    FinalizeRewards(penalty=true)
  else if ManualStop or TimeLimit:
    FinalizeRewards()
```

---

## 4. 아군 AI V1

```text
function UpdateAI(unit, dt):
  if unit.status == Dead: return

  // 타겟 확보
  if unit.target == null or unit.target.status == Dead:
    unit.target = SelectTarget(unit)

  if unit.target == null:
    // 적 없음: 대기 (또는 스폰 대기)
    PlayAnim(unit, Idle)
    return

  // 스킬 우선
  skill = SelectReadySkill(unit)
  if skill != null and InRange(unit, unit.target, skill.range):
    CastSkill(unit, skill, unit.target)
    return

  // 평타
  if InRange(unit, unit.target, unit.basicRange):
    if unit.basicReady:
      DoBasicAttack(unit, unit.target)
    else:
      PlayAnim(unit, Idle) // 공속 대기
    return

  // 접근 (그리드/직선 단순 이동)
  MoveTowards(unit, unit.target.position, unit.moveSpeed * dt)
  PlayAnim(unit, Move)
```

### 타겟 선정

```text
function SelectTarget(unit):
  candidates = enemies where Alive
  if empty: return null

  // V1: 가장 가까운 적
  return min by Distance(unit, enemy)

  // V2 예시:
  // Tank: 아군 평균 위치에서 가장 가까운 적
  // DPS: HP 비율 낮은 적
  // Support: 타겟 불필요 시 null, 힐은 AllyLowestHp
```

### 스킬 선정

```text
function SelectReadySkill(unit):
  ready = unit.skills where cooldownRemaining <= 0 and unlocked
  // Heal 스킬: 아군 HP < 임계일 때만 후보 포함
  ready = FilterSituational(unit, ready)
  if empty: return null
  return max by aiPriority (stable sort)
```

```text
function FilterSituational(unit, skills):
  result = []
  for s in skills:
    if s.type == Heal:
      if PartyLowestHpRatio() > 0.7: continue
    if s.type == Buff:
      if unit.hasActiveBuff(s): continue
    result.add(s)
  return result
```

---

## 5. 시전 · 데미지

```text
function CastSkill(caster, skill, target):
  if not CanPayCost(caster, skill): return
  PayCost(caster, skill)
  skill.cooldownRemaining = skill.cooldownSec

  PlayAnim(caster, skill.animTrigger)  // "skill" or "attack"
  // V1: 즉시 판정 (캐스팅 시간 0)
  // 옵션: castTime 후 콜백

  ApplySkillEffects(caster, skill, ResolveTargets(skill, target))
  SpawnVfx(skill.vfxKey, target.position)

function ApplyDamage(attacker, defender, raw):
  dmg = max(1, raw * ElementMul * SynergyMul - defender.def * k)
  if RollCrit(attacker): dmg *= critMul
  defender.hp -= dmg
  PlayAnim(defender, Hit)
  FloatText(dmg)
  if defender.hp <= 0:
    OnDeath(defender)

function OnDeath(unit):
  unit.status = Dead
  PlayAnim(unit, Die)
  if unit is Enemy:
    AccrueKillRewards(unit)
    RemoveOrScheduleDespawn(unit)
  if unit is Ally:
    unit.target = null
```

---

## 6. 적 AI V1

```text
function UpdateEnemyAI(enemy, dt):
  if enemy.target == null or enemy.target.status == Dead:
    enemy.target = NearestAlive(party)
  if enemy.target == null: return

  if InRange(enemy, enemy.target, enemy.basicRange):
    if enemy.basicReady:
      DoBasicAttack(enemy, enemy.target)
  else:
    MoveTowards(enemy, enemy.target.position, enemy.moveSpeed * dt)
```

---

## 7. 시너지 · 파티 강화 적용 시점

```text
function BuildBattleUnit(ownedCard, party):
  base = MasterCard(ownedCard.cardId).baseStats
  stats = ApplyLevel(base, ownedCard.level)
  stats = ApplyPartyUpgrades(stats, party.upgradeLevels)
  stats = ApplySynergies(stats, party)  // 편성 태그 검사
  stats = ApplyFieldMods(stats, field, difficulty) // 선택
  return Unit(stats, skills...)
```

전투 중 시너지 재계산은 **불필요** (편성 고정).

---

## 8. 멀티 파티 · 사령탑

### MVP

- 활성 파티 **1개만** 실시간 전투 씬

### v1.0

```text
function GlobalTick(dt):
  for party in parties where assignedField:
    if party == focusedParty:
      RunRealtimeBattle(party, dt)  // 연출 O
    else:
      RunSummarySim(party, dt)     // 수치만, N초 단위 스킵 가능
```

**SummarySim:**  
`expectedKillsPerMinute * dt` 로 재화 적립.  
밸런스는 실시간과 오차 허용 밴드 문서화.

---

## 9. 오프라인 정산 (v1.0)

```text
function OnLogin(now):
  elapsed = min(now - lastLogout, MAX_OFFLINE_HOURS)
  for party in parties where assignedField:
    rate = EstimateFarmRate(party, field, difficulty)
    raw = rate * elapsed
    raw *= OFFLINE_EFFICIENCY  // 예: 0.7
    GrantRewards(party, raw)
  lastLogout = now
```

- 캡 시간 필수 (예: 8~12시간)  
- 치트 방지는 후순위(싱글)

---

## 10. 애니 트리거 매핑

| 이벤트 | trigger / state |
|--------|-----------------|
| 대기 | `idle` |
| 이동 | `move` (고정형 전투면 생략 가능) |
| 평타 | `attack` |
| 스킬 | `skill` (없으면 `attack` 재사용) |
| 피격 | `hit` |
| 사망 | `die` |

방향 4종 **없음**. flipX만 선택.

---

## 11. 성능 가이드

| 상황 | 권장 |
|------|------|
| 적 수 | 동시 10 이하 (MVP) |
| 파티 3 | 항상 |
| 투사체 | V1 즉시 판정, 투사체는 연출만 |
| 물리 | 그리드/거리 체크만, Rigidbody 최소화 |

---

## 12. 테스트 체크리스트

- [ ] 스킬 쿨이 돌고 자동 시전되는가  
- [ ] 전멸 시 전투 종료·정산  
- [ ] 강화 후 DPS/생존 체감  
- [ ] 시너지 on/off 시 스탯 로그  
- [ ] 30분 방치 메모리/예외  
- [ ] 빈 필드(적 0)에서 크래시 없음  
