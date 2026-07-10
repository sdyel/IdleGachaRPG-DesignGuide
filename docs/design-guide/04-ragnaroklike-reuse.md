# 04 — 기존 RagnarokLike 코드: 살릴 것 / 버릴 것

## 1. 전제

기존 저장소 `URPRagProjectSingle` 은:

- **1인 수동 조작** RO-like
- 그리드 이동, 4방향 스프라이트 애니
- 클릭 전투, 스킬 타겟팅
- 인벤·퀘스트·잡 레벨 등

신규 제품은:

- **사령탑 + 가챠 + 3인 자동 사냥 + 파티 강화**

→ **같은 장르가 아님.**  
부품은 재사용, **플레이 루프·입력·애니 규약은 새로 고정.**

---

## 2. 재사용 등급

| 등급 | 의미 |
|------|------|
| **A — 직접 재사용** | 거의 그대로 또는 얇은 래퍼 |
| **B — 개념/코드 부분 추출** | 클래스 쪼개서 이식 |
| **C — 참고만** | 아이디어만, 재구현 권장 |
| **D — 폐기/비활성** | 신규 루프와 충돌 |

---

## 3. 살릴 것 (A / B)

### A — 직접 재사용 후보

| 영역 | 경로/심볼 | 메모 |
|------|-----------|------|
| 매니저 싱글톤 패턴 | `Manager<T>` in `Managers.cs` | 패턴 유지, 인스턴스 종류 교체 |
| UI 유틸 | HP/SP 바, 플로팅 텍스트 훅 | 사령탑·전투 HUD에 전용 |
| 인벤 구조 개념 | `Inventory<T>`, 아이템 타입 | **단순화** 후 재화·재료 위주 |
| 아이템 정의 스타일 | Equips/Potions/Scriptables | 가챠 카드·재료 SO로 변형 |
| 스킬 쿨·버프 타이머 발상 | `SkillManager` | 자동 전투용으로 축소 이식 |
| 이펙트 풀 | `EffectController`, VFX 리소스 | 스킬 연출 |
| 리소스 로드 | `ResourceManager` | Addressables 전환 여지 |
| URP 프로젝트 설정 | `URPRagProjectSingle` | 새 씬 추가 방식으로 확장 가능 |
| DOTween | 이동·UI | 유지 |

### B — 부분 추출

| 영역 | 추출할 것 | 버릴 것 |
|------|-----------|---------|
| `Stats` / 데미지 | HP, ATK, 사망 이벤트 | 수동 스탯 포인트 UI 의존 |
| `SkillInfo` | 쿨, 계수, 타입 | 커서 타겟팅, 시전 인디케이터 |
| 몬스터 | HP, 드롭 테이블 개념 | 복잡한 추적 패스파인딩 필수화 |
| 드롭 | `DropManaging` 개념 | 필드 드롭 픽업 조작 |
| 다이얼로그/퀘스트 | 나중 스토리용 보류 | MVP 제외 |
| 키맵 | — | 사령탑에선 거의 불필요 |

---

## 4. 버릴 것 / 잠글 것 (D / C)

| 영역 | 이유 |
|------|------|
| `Player` 클릭 이동·마우스 바인딩 | 유저 비조작 |
| `PlayerStateMachine` 4방향 `stateName+N/E/S/W` | 애니 규약 변경 |
| 카메라 회전 → 방향 재계산 | 고정 연출 카메라 권장 |
| 그리드 A* **필수 의존** | 자동 전투는 단순 거리/레인으로 충분 |
| Base/Job 이중 레벨·스킬트리 UI | 파티 강화로 대체 |
| 장비 아픽스 고복잡도 | 카드 스탯+태그로 대체(초기) |
| Socket.IO 멀티 `ServerJS` | 싱글+리더보드만; 서버는 추후 |
| 로비 NewGame 중심 플로우 | 사령탑 홈으로 교체 |

**C — 참고만**

- 잡 전직 구조 → 카드 `role` 한 줄로 충분  
- 퀘스트 → 일일 미션 정도로 후일 재설계  

---

## 5. 권장 프로젝트 구조 (신규 폴더)

기존 코드를 한 번에 삭제하지 말고 **병렬 네임스페이스/폴더** 권장.

```text
Assets/
  _LegacyRO/          # 기존 수동 RO 실험 (읽기 전용에 가깝게)
  Game/               # 신규 방치 수집
    Core/             # Party, Battle, Save
    Data/             # Cards, Skills, Fields SO
    Combat/           # AutoAI, Damage
    Meta/             # Gacha, Upgrades, Leaderboard
    UI/               # Lobby, Collection, Party, BattleHUD
    Art/              # 캐릭 템플릿
```

또는 **새 Unity 프로젝트** + 필요 스크립트만 복사.  
레거시 의존이 깊으면 **새 프로젝트**가 더 빠를 수 있음.

---

## 6. 시스템 매핑표

| 신규 시스템 | 기존 대응 | 조치 |
|-------------|-----------|------|
| CharacterCard | Player 잡/스킬 소유 | **신규 데이터** |
| Party 3 | 없음 | **신규** |
| Auto combat | Player/Monster AI | Monster 일부 + **신규 AI** |
| Gacha | 없음 | **신규** |
| Party upgrade | Status point / job | **대체** |
| Synergy tags | 없음 | **신규** |
| Field select | 맵 씬 | 단순 테이블 + 씬/존 |
| Inventory | Inventory UI | 축소 이식 |
| Leaderboard | 없음 | **신규** |
| Multi party view | 없음 | **신규** |
| Offline rewards | 없음 | **신규** |

---

## 7. 마이그레이션 원칙

1. **플레이 가능 경로를 레거시 입력에 의존하지 말 것**  
2. 신규 씬만 빌드 세팅 기본으로  
3. 레거시 씬은 Samples로 격리  
4. 공용은 `Game.Core`로만 승격  
5. “일단 기존 Player에 가챠 붙이기” **금지** (복잡도 폭발)

---

## 8. ServerJS

| 현재 | 향후 |
|------|------|
| Socket 위치 동기화 실험 | 싱글 MVP 불필요 |
| | 리더보드 API 최소 서버는 별도 경량 (Firebase/PlayFab/자작 REST) |

`ServerJS`는 문서/실험으로 유지, 제품 크리티컬 패스에서 제외.

---

## 9. 체크리스트 (착수 시)

- [ ] 신규 로비 씬을 시작 씬으로  
- [ ] 레거시 Player 입력 비활성  
- [ ] Card/Party/Battle 데이터 1세트 더미  
- [ ] Auto combat V1 틱 동작  
- [ ] 세이브에 OwnedCard 저장  
- [ ] 이 문서 기준으로 스코프 리뷰 (주 1회)
