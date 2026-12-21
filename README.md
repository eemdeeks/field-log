# FieldLog

> 사진 한 장으로 현수막 위치·시간을 기록하는 현장조사 지원 iOS 앱

> 🚧 **개발 진행 중 (출시 전)**
> 핵심 기능(사진 메타데이터 추출 → 로컬 저장 → 지도 핀 → 주소 변환)은 구현했고, 지금은 Lo-fi 테스트로 "사진에서 뽑은 정보를 사용자에게 어디까지, 어떻게 보여줄지"를 정하는 단계입니다.

| 지도: 사진 위치에 썸네일 핀 | 저장된 기록 목록 |
|:---:|:---:|
| <img src="docs/images/map-pin.png" width="220" alt="사진 위치에 썸네일 핀이 표시된 지도 화면"> | <img src="docs/images/record-list.png" width="220" alt="저장된 기록 목록. 주소, 위경도, 촬영 시간이 표시됨"> |

<sub>현재 개발 중인 화면입니다.</sub>

## 왜 만들었나

선거 기간에 공정선거관리 지원단으로 현장을 돌며 현수막을 기록했습니다. 기록이 구조화되어 있지 않아 위치 정보가 흩어지고, 이미 확인한 현수막인지 중복 여부를 가리기 어려웠습니다.

현장 인력은 50대 이상이 많습니다. 위치와 시간을 손으로 적는 대신, **사진만 고르면 위치·시간이 자동으로 기록되고 지도에 표시되는 것**을 목표로 했습니다.

| 항목 | 내용 |
|---|---|
| 주 사용자 | 현장조사 인력 (50대 이상) |
| 해결할 문제 | 수기 기록, 흩어진 위치 정보, 중복 확인의 어려움 |
| 핵심 가치 | 입력을 최소화한 자동 기록 |

## MVP 범위를 어떻게 정했나

처음 아이디어는 "지도 위에 현수막 정보를 직접 기록하자"였습니다. 페르소나를 정리하면서 50대 사용자에게는 입력 자체가 부담이라고 판단해, "사진만 고르면 자동으로 기록되게 하자"로 방향을 바꿨습니다.

| MVP에 넣은 것 | MVP에서 뺀 것 (이유) |
|---|---|
| 사진에서 위치·시간 추출 | 로그인·회원 관리 (혼자 써도 가치가 검증되는지 먼저 확인) |
| 지도에 썸네일 핀 표시 | 서버·동기화 (로컬 저장으로 충분히 검증 가능) |
| 좌표 → 한글 주소 변환 | |
| 기기 내 로컬 저장 | |

## 현재 상태

| 기능 | 상태 |
|---|---|
| 현재 위치 표시, 위치 권한 요청 | ✅ 완료 |
| 사진 선택 → EXIF 위치·시간 추출 (ImageIO) | ✅ 완료 |
| 기록 로컬 저장 (SwiftData), 저장된 기록 목록 | ✅ 완료 |
| 지도에 썸네일 핀 표시 | ✅ 완료 |
| 좌표 → 한글 주소 변환 (iOS 26 대응 포함) | ✅ 완료 |
| Lo-fi 사용성 테스트 (페이퍼 프로토타입, 2명) | ✅ 진행 |
| 보여줄 정보의 범위·형태 결정 → 기록 화면 UI | 🔄 고민 중 |
| 중복 기록 확인 | ⏳ 예정 |
| TestFlight 배포 / 현장 사용 | ⏳ 예정 |

## 지금 고민하고 있는 것

사진에서 뽑을 수 있는 정보는 위치(좌표·주소), 촬영 시간, 카메라 정보 등 생각보다 많습니다. 기술적으로 다 보여줄 수 있다고 해서 다 보여주는 게 맞는지는 아직 판단하지 못했습니다.

- 현장 인력에게 필요한 건 "어디에, 언제" 정도면 충분한가, 아니면 더 자세한 정보까지 확인하고 싶어 하는가
- 50대 사용자에게는 정보를 많이 보여줄수록 오히려 핵심이 묻히지 않는가
- 어떤 형태로 보여줘야 하는가 (지도 핀 위에 바로 / 목록 / 상세 화면)

예를 들어 지금 기록 목록(위 오른쪽 화면)은 장소명이 포함된 전체 주소, 위도·경도, 촬영 시간을 모두 보여줍니다. 개발자인 저에게는 검증에 유용하지만, 현장에서 현수막 위치를 확인하는 사람에게 위경도 숫자가 필요한지는 확신이 없습니다.

이 질문에 답하려고 Lo-fi 테스트를 진행했습니다.

- **대상**: 실제 현장 업무를 함께했던 50대 여성 1명, 20대 여성 1명
- **방식**: 노트에 화면을 직접 그린 페이퍼 프로토타입. 사용법은 설명하지 않고, 사용자가 누르는 곳에 따라 어떤 반응이 나오고 어떤 화면으로 이어지는지만 보여주며 관찰

이 질문에 답이 나와야 기록 화면 UI를 확정할 수 있다고 보고, 구현을 먼저 늘리기보다 이 판단을 먼저 하기로 했습니다.

## 기술 선택: EXIF PoC ([PR #14](https://github.com/eemdeeks/field-log/pull/14))

위치·시간 추출이 앱의 핵심이라, 본 개발 전에 PoC로 방법부터 검증했습니다. `PhotosPicker`로 받은 이미지에는 메타데이터가 남아 있지 않아 두 가지 방법을 비교했습니다.

| 방식 | 결과 |
|---|---|
| `itemIdentifier` → `PHAsset` 조회 | 사진 접근 권한이 없거나 일부만 허용된 상태에서 EXIF를 읽지 못함 |
| `Data` → `ImageIO`로 GPS 딕셔너리 읽기 | 사진 권한 상태와 관계없이 동작 |

권한 허용 / 거부 / 일부 허용을 시뮬레이터에서 하나씩 확인한 뒤 **ImageIO 방식**을 선택했습니다. 권한 요청 화면이 없어야 50대 사용자가 막히는 지점이 줄어든다고 판단했습니다.

## 아키텍처

Domain을 중심에 두고 양쪽으로 의존성이 안쪽을 향하는 Clean Architecture(Butterfly 구조)입니다.

```
UI → Presentation → Domain ← Data ← Storage (SwiftData)
                           ← Media (ImageIO) / Geocoding (CLGeocoder, MapKit)
```

- **Domain**: Entity, UseCase, Repository·Service protocol. 프레임워크 import 없는 순수 Swift
- **Data**: Repository 구현체와 DataSource protocol
- **Storage / Media / Geocoding**: 프레임워크 의존 구현체. 실제 연결은 App 진입점에서만 DI로 주입

**계층 깊이는 기능마다 다르게 했습니다.** "합칠 DataSource가 둘 이상 생길 여지가 있는가?"를 기준으로,

- 상태가 있는 저장소(기록 CRUD)는 Repository → DataSource까지 5계층
- 상태 없는 변환(EXIF 추출, 썸네일 생성, 주소 변환)은 Domain protocol → 구현체 3계층. 이름도 `...Repository` 대신 `...Extracting`, `...Generating`, `...Service`로 지어 저장소가 아님을 드러냈습니다

이 구조 덕분에 `CLGeocoder`가 iOS 26에서 deprecated될 때 Domain 코드는 그대로 두고, OS 버전에 따라 `CLGeocoder` / MapKit 구현체를 고르는 DI 한 곳만 바꿨습니다.

## AI와 일하는 방식

Claude Code에게 구현 초안을 맡기고, 설계 판단과 검증은 제가 맡는 구조로 개발했습니다.

- **[CLAUDE.md](CLAUDE.md)**: 레이어별 의존성 규칙, 계층 깊이 기준, SwiftData 원칙, 커밋 규칙을 문서화했습니다. AI가 규칙을 어긴 코드를 만들 때마다 코드만 고치지 않고 규칙을 보강했습니다 (3회 개정)
- **[architect 에이전트](.claude/agents/architect.md)** (Opus): 설계 검토와 코드 리뷰 담당. 코드를 직접 쓰지 않고, 옵션과 장단점만 나열하게 해서 최종 선택은 제가 합니다. 구현은 기본 세션(Sonnet)이 맡습니다
- **Swift 스킬 4종**: SwiftUI, SwiftData, Swift Concurrency, Swift Testing
- **기능 단위 흐름**: architect 설계 → 구현 → ① Xcode 빌드 → ② AI가 쓴 코드 직접 리뷰 → ③ 시뮬레이터에서 동작 확인 → 커밋·PR

AI가 풀지 못한 문제는 직접 해결했습니다. 예를 들어 SwiftData 저장 오류는 Claude와 architect 모두 원인을 찾지 못했는데, 직접 디버깅해 `ModelContainer`가 App init이 끝날 때 해제되던 것이 원인임을 찾았습니다 ([b4c6cfc](https://github.com/eemdeeks/field-log/commit/b4c6cfc)).

## 테스트

Swift Testing으로 UseCase, Repository, ImageIO 추출기, ViewModel에 단위 테스트 30개를 작성했습니다. Fake repository/service를 주입해 프레임워크 없이 Domain 로직을 검증합니다.

## 기술 스택

- Swift 6, SwiftUI, SwiftData, MapKit, CoreLocation, ImageIO, PhotosUI
- 최소 지원: iOS 17 (iOS 26 Liquid Glass 대응)
- 외부 라이브러리 없이 Apple 프레임워크만 사용

## 다음 단계

1. 사용자에게 보여줄 정보의 범위와 형태를 정하고 기록 화면 UI 확정
2. 같은 현수막을 두 번 기록하지 않도록 중복 확인 기능
3. TestFlight로 현장 인력에게 배포하고, 기록 1건에 걸리는 시간·중복 기록 수를 측정

## 프로젝트 구조

```
FieldLog/
├── Domain/        Entity, UseCase, Repository·Service protocol
├── Data/          Repository 구현체, DataSource protocol
├── Storage/       SwiftData DataSource, Model, Mapper
├── Media/         ImageIO 메타데이터 추출, 썸네일 생성
├── Geocoding/     CLGeocoder / MapKit 주소 변환
└── Presentation/  Map, AddRecord (View + ViewModel)
PoC-EXIF/          EXIF 추출 방식 비교 PoC
```
