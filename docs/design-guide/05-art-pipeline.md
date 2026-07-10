# 05 — 아트 · 애니 최소 규약 · 양산 자동화

## 1. 이 장르에서의 아트 목표

- **방향별 24클립 완벽**이 아님  
- **동일 슬롯 구조로 캐릭 N명** 양산  
- 전투는 자동 → 연출은 짧고 읽히면 됨  

---

## 2. 캐릭 1명 최소 애니 세트

| 슬롯 | 필수 | 설명 |
|------|------|------|
| `idle` | 권장 | 정적 1프레임 루프도 OK |
| `attack` | **필수** | 평타 1사이클 |
| `skill` | 선택 | 없으면 `attack` 재사용 |
| `hit` | **필수** | 피격 1~3프레임 |
| `die` | **필수** | 사망 후 마지막 프레임 홀드 |
| `move` | 선택 | 고정 레인 전투면 생략 가능 |

**방향:** 1방향 (정면 또는 3/4) + 필요 시 `flipX`만.

---

## 3. 이미지/영상 규약 (Grok Imagine 등)

### 공통 프롬프트 고정 문구

```text
full body character, game sprite sheet style, solid flat magenta background #FF00FF,
consistent design, no camera move, no extra characters, clear silhouette
```

### 권장 산출물 (캐릭 1명)

| 순서 | 산출 | 용도 |
|------|------|------|
| 1 | 턴어라운드 or 대표 스탠딩 1~3 | 정체성·초상화 |
| 2 | attack 6프레임 시트 or 영상 | 평타 |
| 3 | hit+die 시트 or 영상 | 피격/사망 |
| 4 | (선택) skill 시트 | 스킬 전용 모션 |

### 파일 네이밍

```text
char_{id}_idle.png
char_{id}_attack.png      # 시트 또는 프레임 폴더
char_{id}_hit.png
char_{id}_die.png
char_{id}_portrait.png
```

---

## 4. Unity 임포트 슬롯

```text
Prefabs/Chars/Char_{id}
  - SpriteRenderer / Animator
  - UnitView.cs  (Play(attack|skill|hit|die|idle))

Anim/Chars/{id}/
  - idle.anim
  - attack.anim
  - skill.anim   (optional)
  - hit.anim
  - die.anim
  - Char_{id}.controller
```

`CharacterCard.art.animSet` → 위 컨트롤러 참조.

---

## 5. 자동화 파이프 (직접 제작 + 도구)

```text
[A] 프롬프트 템플릿 + 캐릭 설정 표 (CSV)
      name, rarity, role, tags, palette, weapon
        ↓
[B] Imagine / 외부 툴 일괄 생성 (수동 실행 가능)
        ↓
[C] 마젠타 크로마 · 리사이즈 · 슬라이스 스크립트
        ↓
[D] Unity Editor 임포터:
      - 폴더 감시 또는 버튼
      - AnimationClip 생성
      - Card SO 스텁 생성
        ↓
[E] 디자이너/개발자: 스탯·스킬 ID·풀 가중치만 기입
```

### CSV 컬럼 예

```text
id,name,rarity,role,element,tags,skill0,skill1,pool
char_1001,Aria,3,DPS,Fire,"Front;Slash;Fire",sk_basic_slash,sk_flame_slash,pool_standard
```

### Editor 임포터 책임

1. `id` 폴더 존재 확인  
2. 스프라이트 PPU·피벗(발밑) 통일  
3. 클립 루프 설정 (idle loop, die no-loop)  
4. SO 생성 시 기본 스탯 밴드(rarity별)  

---

## 6. 품질 바 (양산용)

| 항목 | Pass |
|------|------|
| 배경 | 마젠타 or 완전 투명 |
| 피벗 | 발 위치 통일 |
| 해상도 | 캐릭 키 높이 동일 밴드 (예: 256~512) |
| attack | 타점 프레임 식별 가능 |
| die | 마지막 프레임 바닥에 안정 |
| 시인성 | 축소 UI 아이콘에서도 실루엣 구분 |

**Fail 시:** 재생성 또는 해당 슬롯만 플레이스홀더.

---

## 7. 플레이스홀더 전략

- 데이터 15~20장 먼저 등록  
- 아트 없는 카드 = 실루엣 더미 색상  
- 아트 완성 시 prefab/animSet 경로만 교체  

**컨텐츠 언락은 데이터, 아트는 점진 교체.**

---

## 8. 3D 전환과의 관계

- 현 설계(양산 가챠)에서는 **2D 최소 슬롯이 기본**  
- 이미지→3D는 **별 트랙 실험**으로만 (본 문서 파이프와 분리)  
- 3D 도입 시에도 슬롯 이름(`attack`/`hit`/`die`)은 유지 가능  

---

## 9. 체크리스트 (캐릭 추가 1명)

- [ ] CSV/마스터 id 발급  
- [ ] 최소 스프라이트: attack, hit, die (+ portrait)  
- [ ] 컨트롤러·프리팹  
- [ ] CharacterCard 등록  
- [ ] 스킬 id 연결  
- [ ] 가챠 풀 weight  
- [ ] 전투 1회 스폰 테스트  
- [ ] 시너지 태그 오타 검사  

---

## 10. 노가다 시간 예상 (참고)

| 작업 | 캐릭 1명 (숙련 후) |
|------|-------------------|
| 프롬프트·생성·선별 | 20~60분 |
| 슬라이스·임포트 | 10~20분 |
| 데이터 기입·테스트 | 10분 |
| **합계** | **약 1~1.5시간/명** (자동화 후 단축) |

MVP 15명 ≈ 아트 집중 며칠~1주 (병행 시).  
완벽 4방향 RO 시트 대비 **훨씬 짧음.**
