# 전투 시스템 문서 (Luminous Dragonfly)

이 문서는 이 프로젝트의 전투(Combat) 시스템이 **어떤 입력에서 시작해 어떤 파이프라인을 타고 피해/상태이상/쿨다운/표시(UI)까지 처리되는지**를, 현재 코드 구조를 기준으로 정리합니다.

---

### 1) 핵심 설계 요약

- **기본 Dragonfly 전투를 “취소”하고 커스텀 전투 파이프라인으로 대체**
  - 플레이어의 기본 피격 처리(`HandleHurt`)를 취소하여, 데미지/넉백/상태이상 처리를 프로젝트 로직이 전담합니다.
  - 관련: `luminous/combat/handler.go`

- **입력/행동 이벤트 → 아이템/스킬 발동 → `hurt.AttackTarget`로 피해 적용**
  - 공격/스윙/아이템 사용 등은 이벤트 버스를 통해 전달되고, 아이템(무기/유물/포션 등)이 인터페이스를 구현한 경우 해당 훅이 호출됩니다.
  - 관련: `luminous/items/mapping.go`, `luminous/events/*`, `luminous/combat/hurt/attack.go`

- **스탯은 `stat.PlayerStat` / `stat.EntityStat`가 소유하고, “버프(Buf)” 합산으로 결과값 계산**
  - 최종 공격력/방어력/치명타/쿨감 등은 `Buf`를 합산한 `result`(StatData)에서 읽습니다.
  - 관련: `luminous/combat/stat/player.go` (및 `luminous/combat/stat/*`)

---

### 2) 엔트리 포인트: 플레이어 핸들러(입력/행동 수집)

플레이어의 행동은 `CombatPlayerHandler`가 받아서 프로젝트 이벤트로 전달합니다.

- **기본 피격 무력화**
  - `HandleHurt`에서 `ctx.Cancel()`로 기본 피해 처리를 막습니다.
  - 파일: `luminous/combat/handler.go`

- **스윙/공격 등의 이벤트 발생**
  - 공중 펀치(스윙): `HandlePunchAir` → `events.CallPlayerSwing(...)`
  - 엔티티 공격: `HandleAttackEntity` → `events.CallPlayerAttack(...)`
  - 틱: `HandleTick` → `events.CallPlayerTick(...)` (+ 슬롯 변경 감지)
  - 아이템 사용: `HandleItemUse` → `events.CallPlayerUseItem(...)`
  - 아이템 차지 해제: `HandleItemRelease` → `events.CallReleaseItem(...)`
  - 파일: `luminous/combat/handler.go`

이 이벤트 호출들은 “전투 시스템 전체”의 시작점입니다.

---

### 3) 이벤트 버스 구조 (`luminous/events`)

`luminous/events` 패키지는 간단한 형태의 이벤트 등록/호출을 제공합니다.

- 예: 공격 이벤트
  - 등록: `events.OnPlayerAttack(func(p, ctx, target) { ... })`
  - 호출: `events.CallPlayerAttack(p, ctx, target)`
  - 파일: `luminous/events/onPlayerAttack.go`

유사한 패턴으로 스윙/틱/슬롯 변경/사망/쿨다운 종료 등 많은 이벤트가 구성됩니다.

---

### 4) 아이템(무기/유물 등) 발동 매핑: `items.Mapping()`

전투 입력 이벤트가 실제 “아이템 능력” 호출로 연결되는 곳이 `luminous/items/mapping.go`입니다.

- **스윙(OnPlayerSwing)**:
  - 메인핸드/오프핸드의 아이템이 `SkillItem`이면,
  - `RightClickable`이면 `OnRight(...)`를,
  - `Swingable`이면 `OnSwing(...)`를 호출할 수 있습니다.

- **엔티티 공격(OnPlayerAttack)**:
  - 아이템이 `Hitable`이면 `OnHit(p, target, mainhand)` 호출로 타겟이 전달됩니다.

- **슬롯 변경(OnSlotChange)**:
  - 무기/보조 아이템이 바뀌면 Detatch/Attatch, 석판/인챈트 Apply/UnApply, 공격력 재계산 등 “장비 적용” 로직이 실행됩니다.
  - 이 부분이 전투 스탯(특히 `WeaponDamage`, `AttackDamage`)을 확정하는 핵심 경로입니다.

관련 파일:
- `luminous/items/mapping.go`
- 인터페이스 정의: `luminous/items/skill.go`

---

### 5) 스탯 시스템: `stat.PlayerStat` (버프 합산 + 결과 스탯)

`PlayerStat`은 전투에 필요한 많은 상태/스탯을 보유합니다.

- **무기 공격력**
  - 슬롯 변경 시 `Damagable.Damage()`를 기반으로 `WeaponDamage`를 채우고,
  - `CalcAttackDamage()`에서 `weaponDamage + base.AttackDamage`를 기반으로 `Buf`를 합산해 최종 `AttackDamage`를 계산합니다.
  - 파일: `luminous/combat/stat/player.go`

- **버프(Buf)**
  - `AddBuf/RemoveBuf`로 스탯을 동적으로 증감합니다.
  - `Calc(key, reset)`가 해당 키에 대한 add/remove/increase/decrease를 합산해 결과를 반영합니다.
  - 파일: `luminous/combat/stat/player.go`

- **전투 상태값**
  - `Inskill`, `SkillType`(콤보/스킬 단계), `Guard`, `Resistance/Stiffness`, `AtkCool`, `Cools`(아이템 쿨) 등.
  - 파일: `luminous/combat/stat/player.go`

---

### 6) 쿨다운 시스템: `luminous/items/cooldown`

쿨다운은 크게 2가지로 나뉩니다.

- **공격 쿨(연타 제한)**
  - `StartAtk(p, dur)`가 `AtkSpeed`를 반영해 실제 공격 쿨을 설정하고,
  - `IsInAtk(p)`로 현재 공격 쿨 중인지 확인합니다.

- **아이템 스킬 쿨(무기/유물/포션 등)**
  - `Start(p, dur, item)`이 무기/유물 쿨감(`WeaponCool`, `RelicsCool`)을 반영해 쿨을 저장합니다.
  - `Manage(p)`가 매 틱 인벤토리 UI(스택 카운트 등)와 연동해 쿨다운 표시/종료 처리를 수행합니다.

관련 파일:
- `luminous/items/cooldown/cooldown.go`

---

### 7) 피해 적용 파이프라인: `hurt.AttackTarget(...)`

실제 데미지 계산/적용은 대부분 `luminous/combat/hurt/attack.go`의 `AttackTarget`로 들어갑니다.

주요 단계(개념):

- **피해 이벤트 전/중/후 훅**
  - `events.CallAttackTarget(...)`
  - `events.CallAttackForSystem(...)`
  - `events.CallAttackFinal(...)`
  - 이를 통해 무기/인챈트/상태이상 등이 “전역 규칙”으로 데미지/치명/증감 등을 조작합니다.

- **치명타/치피, 속성, 방어력, 상태이상, 넉백/경직, UI 표시**
  - 공격자/피격자의 스탯을 조회하고, 속성 상성/감소 등을 반영한 뒤 HP를 직접 감소시키고,
  - 인디케이터/사운드/파티클 등을 발생시킵니다.

관련 파일:
- `luminous/combat/hurt/attack.go`
- `luminous/combat/hurt/*`
- 데이터 구조: `luminous/combat/hurt/hurtData/*`

---

### 8) 상태이상 시스템(예: 빙결/부상/구속/공중)

상태이상은 대체로 다음 형태로 작동합니다.

- 틱 이벤트에서 지속 효과를 수행(이동 제한, 주기 피해, 가드/스탯 변경 등)
- 공격 파이프라인 훅에서 피해 증감/무효화 등의 룰을 적용

관련 파일(예시):
- `luminous/combat/status_effect/action.go`

---

### 9) 장비/무기 성장 데이터와의 연결: `luminous/bag`

전투에서 “아이템 레벨/티어/석판/인챈트” 같은 성장 요소는 `bag.BagItem`에 저장됩니다.

- `item.Stack`에는 `itemId`가 들어가고, 그 `itemId`로 `BagItem`을 찾습니다.
- `BagItem.Evolve`가 티어(진화 단계)로 사용됩니다.
- 석판(`Pane`)과 인챈트는 슬롯 변경 시 Apply/UnApply 형태로 스탯에 반영됩니다.

관련 파일:
- `luminous/bag/bagitem.go`
- `luminous/bag/tier.go`
- 장착/해제: `luminous/bag/equip.go`

---

### 10) 확장 포인트(새 무기/스킬을 추가할 때)

새 무기는 보통 다음을 구현합니다.

- **아이템 기본 정보**
  - `EncodeItem()`, `Name()`, `Texture()` 등 `world.CustomItem` 구현

- **전투 인터페이스**
  - `SkillItem` + `Damagable` + 필요 시 `RightClickable/LeftClickable/Swingable/Hitable/Tickable` 등

- **전역 훅 등록(선택)**
  - `Register()`를 구현하고 `events.OnAttackTarget` 등 전역 이벤트에 훅을 걸어 “특수 규칙”을 추가
  - 아이템 등록 시 `items.Register()`가 `Registable.Register()`를 호출합니다.
  - 관련: `luminous/items/item.go`

---

### 11) 성능/안정성 주의점(실전 운영 관점)

#### 11.1 `w.Exec` / `ExecWorld`의 구조와 주의점

- **구조 요약**
  - `World.Exec(f)`는 `f(*world.Tx)`를 **월드 전용 트랜잭션 큐에 넣고**, 내부 워커(`handleTransactions`)가 순차 실행합니다.
  - 월드 틱 루프도 `w.Exec(t.tick)`을 사용하기 때문에, **큐가 막히면 틱도 함께 막힙니다.**
  - `f`가 끝나는 시점에 `Tx.close()`가 호출되어, 이후 해당 `Tx`를 사용하면 패닉이 발생합니다.
  - 엔티티 핸들(`*world.EntityHandle`)의 `ExecWorld` 역시 내부적으로 같은 큐를 사용합니다.

- **지연/블로킹을 `Exec` 내부에 넣으면 생기는 문제**
  - `time.Sleep`, 무거운 파일 I/O, 느린 DB 호출 등을 `Exec` 콜백 안에서 실행하면 **그 시간 동안 전체 월드 큐가 멈추고**, 틱/다른 트랜잭션도 함께 지연됩니다.
  - 특히 루프 안에서 여러 번 `w.Exec`를 호출하거나, `Exec` 안에서 다시 `ExecWorld`를 깊게 중첩시키면 TPS 저하·렉의 원인이 됩니다.

- **`Tx` 유효성 관점**
  - `Exec` 콜백이 리턴되면 `Tx`는 `close()` 되어 이후 사용이 금지됩니다.
  - 따라서 `Tx`나 `world.Entity`를 고루틴에 넘겨서 **콜백 이후까지 계속 사용하면 안 되며**, 필요할 때마다 새로 `H().ExecWorld(...)`로 월드에 진입해야 합니다.

- **권장 패턴**
  - **월드/엔티티 상태를 읽고 즉시 쓸 때**만 `Exec / ExecWorld` 안에서 처리합니다.
  - **긴 작업(연출, I/O, 연속 타이밍 제어 등)**은
    1. `ExecWorld` 안에서 **필요한 최소 데이터(좌표, UUID, HP 등)** 만 복사해 나오고,
    2. 밖에서 `time.Sleep`·계산·외부 I/O를 수행한 뒤,
    3. 다시 필요한 시점에 `H().ExecWorld`로 짧게 월드에 들어와 결과를 반영하는 식으로 나눕니다.
  - 투사체/레이 트레이스처럼 반복되는 작업은
    - 가능한 한 **한 번의 트랜잭션에서 여러 스텝을 처리**하거나,
    - 샘플링 간격을 늘리고, 월드 상태 변경이 꼭 필요할 때만 `Exec`를 호출하는 식으로 최적화합니다.

#### 11.2 `time.Sleep` 사용 패턴

- **좋은 사용 위치**
  - `go func(){ ... time.Sleep ... }()`처럼 **월드 트랜잭션 바깥**에서 클라이언트 연출(애니메이션 간격, 사운드/파티클 타이밍, UI 딜레이)을 조절하는 용도로 사용합니다.
  - 이 경우 월드 틱이나 다른 플레이어의 트랜잭션을 블로킹하지 않습니다.

- **피해야 할 사용 위치**
  - `World.Exec` / `ExecWorld` 콜백 안에서 `time.Sleep`을 호출하면, **그 시간 동안 전체 월드 트랜잭션 큐가 멈추고** 틱이 밀립니다.
  - 슬롯 변경/공격 이벤트 같은 고빈도 경로에서 `time.Sleep`을 쓰면, 동접이 많을 때 고루틴 수가 매우 늘어나고 지연이 누적될 수 있습니다.

- **실전 가이드**
  - “월드 상태를 잠깐 바꾸고, 잠시 후에 또 바꾸고 싶다”는 요구가 있을 때는
    - 첫 번째 변경: `ExecWorld` 안에서 수행
    - 이후 타이밍 제어: 고루틴 + `time.AfterFunc` / `time.Sleep`
    - 후속 변경: 해당 시점에 다시 `ExecWorld`로 진입
  - 하나의 트랜잭션 안에 “수초 단위의 시간 흐름”을 넣지 말고, **이벤트들의 연속**으로 쪼개는 것이 Dragonfly 구조에 잘 맞는 방식입니다.

---

### 12) 관련 파일 빠른 링크(코드 위치)

- 플레이어 전투 핸들러: `luminous/combat/handler.go`
- 입력→아이템 매핑: `luminous/items/mapping.go`
- 아이템 전투 인터페이스: `luminous/items/skill.go`
- 스탯(플레이어): `luminous/combat/stat/player.go`
- 쿨다운: `luminous/items/cooldown/cooldown.go`
- 피해 계산/적용: `luminous/combat/hurt/attack.go`
- 이벤트 버스: `luminous/events/*`

