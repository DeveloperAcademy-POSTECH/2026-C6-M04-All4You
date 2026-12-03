<div align="center">

![FIRELINE — 현장의 기록을 하나의 도면으로](https://raw.githubusercontent.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You/ed0bb76253fc119835cd6a32ec81fe245f3f8ca9/docs/images/readme-cover.png)

### 현장의 기록을, 하나의 도면으로.

화재조사 현장의 **공간 · 사진 · 메모**를 연결하는 iPad 앱

![Platform](https://img.shields.io/badge/iPadOS-26.5%2B-111111?style=flat-square&logo=apple&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-5-FF6200?style=flat-square&logo=swift&logoColor=white)
![UI](https://img.shields.io/badge/UI-SwiftUI-FF6200?style=flat-square)
![Team](https://img.shields.io/badge/Team-All4You-111111?style=flat-square)

[소개](#소개) · [주요 기능](#주요-기능) · [기술 구성](#기술-구성) · [시작하기](#시작하기) · [팀](#팀)

</div>

<br>

## 소개

**FIRELINE**은 화재조사 과정에서 수집하는 기록을 현장 공간과 함께 정리합니다. 현장을 스캔하거나, 직접 그리거나, 기존 도면을 가져와 조사를 시작하고, 도면 위에 사진과 메모를 연결해 당시의 맥락을 남길 수 있습니다.

사건 등록부터 도면 작성, 현장 기록, 도면 이미지 저장까지. 하나의 iPad에서 조사 흐름을 이어갑니다.

![FIRELINE 제품 소개 — 디지털 도면으로 현장을 재구성하고 조사 정보를 연결](https://raw.githubusercontent.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You/ed0bb76253fc119835cd6a32ec81fe245f3f8ca9/docs/images/product-overview.png)

<br>

## 주요 기능

### 01. 손그림 평면도를 2D·3D 도면으로

![손그림 평면도를 가져와 2D·3D 도면으로 변환하고 편집하는 화면](https://raw.githubusercontent.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You/ed0bb76253fc119835cd6a32ec81fe245f3f8ca9/docs/images/feature-floorplan.png)

기존 스케치나 도면 이미지를 불러오거나, 손가락·Apple Pencil로 직접 그려 디지털 도면을 준비합니다. 벽과 꼭짓점을 조정하고 문·창문, 공간·가구 라벨을 배치할 수 있습니다.

| 직접 그리기 | 외부 도면 가져오기 |
| :--- | :--- |
| PencilKit 기반의 펜·지우개와 실행 취소를 지원합니다. | 카메라·사진 보관함·파일에서 도면 이미지를 불러옵니다. |
| 손가락이나 Apple Pencil로 현장 구조를 그립니다. | 문서 영역을 인식하고 원근을 보정해 변환을 준비합니다. |

> 직접 그린 스케치와 외부 도면의 변환에는 별도 도면 변환 API와 네트워크 연결이 필요합니다.

<br>

### 02. 화재 현장에서 바로 공간 스캔

![RoomPlan으로 화재 현장의 공간 구조를 스캔하는 화면](https://raw.githubusercontent.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You/ed0bb76253fc119835cd6a32ec81fe245f3f8ca9/docs/images/feature-roomplan.png)

RoomPlan으로 현장 구조를 스캔해 도면으로 정리하고, 결과를 2D·3D로 확인합니다. 스캔 기능은 LiDAR를 지원하고 RoomPlan을 사용할 수 있는 iPad 실기기에서 이용할 수 있습니다.

<br>

### 03. 사진을 촬영 위치·방향과 함께 확인

![공간별 현장 사진과 도면 위 촬영 위치·방향을 함께 확인하는 화면](https://raw.githubusercontent.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You/ed0bb76253fc119835cd6a32ec81fe245f3f8ca9/docs/images/feature-photo-location.png)

현장 사진을 도면의 위치와 연결하고 촬영 방향을 확인합니다. 장소별 앨범과 북마크로 필요한 사진을 모아 보며, 사진이 담고 있는 공간적 맥락을 함께 살펴볼 수 있습니다.

<br>

### 04. 발화지점과 판단 근거를 현장 정보에 연결

![도면 위 발화지점과 사진을 연결해 조사 메모를 작성하는 화면](https://raw.githubusercontent.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You/ed0bb76253fc119835cd6a32ec81fe245f3f8ca9/docs/images/feature-investigation-memo.png)

발화지점, 전기 설비, 피해자 위치를 스탬프로 표시하고 세부 정보를 남깁니다. 위치 기반 메모에 사진과 발화지점을 연결해, 원인에 대한 가설과 판단 근거를 정리합니다.

<br>

### 사건별로 쌓이는 조사 기록

- **사건 관리** — 사건명·주소·발생 일시를 등록하고, 조사 상태와 폴더로 정리합니다.
- **조사 차수 관리** — 같은 사건의 조사 차수를 구분해 기록을 확인합니다.
- **도면 이미지 저장** — 2D·3D 도면의 사진 핀, 촬영 방향, 라벨, 스탬프 표시를 선택해 사진 보관함에 저장합니다.

<br>

## 사용 흐름

| 단계 | 하는 일 |
| :--- | :--- |
| **01 · 사건 등록** | 사건명과 현장 주소, 발생 일시를 입력합니다. |
| **02 · 도면 준비** | 공간 스캔·직접 그리기·외부 도면 가져오기 중 방법을 선택합니다. |
| **03 · 현장 기록** | 도면을 편집하고 사진, 메모, 조사 스탬프를 연결합니다. |
| **04 · 기록 정리** | 조사 차수별 자료를 확인하고 필요한 도면을 이미지로 저장합니다. |

<br>

## 기술 구성

| 영역 | 사용 기술 | 역할 |
| :--- | :--- | :--- |
| 화면 | SwiftUI · UIKit | iPad 화면 구성과 카메라·제스처 연동 |
| 공간 스캔 | RoomPlan · ARKit | 공간 구조 수집과 스캔 추적 |
| 3D 도면 | SceneKit | 공간과 조사 정보를 3D로 표현 |
| 직접 그리기 | PencilKit | 손가락·Apple Pencil 기반 도면 스케치 |
| 이미지 보정 | Vision · Core Image | 문서 인식과 원근 보정 |
| 데이터 저장 | SwiftData · FileManager | 사건 데이터와 도면·사진 파일 보관 |
| 위치·주소 | Core Location · MapKit | 현재 위치와 주소 검색 |
| 도면 변환 | URLSession | 이미지 업로드와 PNG·좌표 JSON 수신 |

<details>
<summary><strong>프로젝트 구조 보기</strong></summary>

```text
All4You/
├── CaseRegistration/       # 사건 등록·목록·주소 검색
├── CaseWork/               # 사건 작업 화면·앨범·사진 위치
├── CasePhoto/              # 사진 촬영·가져오기·마크업
├── FloorPlanPreparation/   # 도면 작성 방법 선택
├── RoomPlan/               # 공간 스캔과 스캔 서비스
├── ScanPreview/            # 스캔 결과 미리보기
├── FloorPlanDrawing/       # 직접 그리기
├── FloorPlanImport/        # 외부 도면 인식·보정·변환 API
├── FloorPlanEdit/          # 2D·3D 도면 편집
├── FloorPlanMemo/          # 도면 위치 기반 메모
├── FloorPlanExport/        # 도면 이미지 저장
├── FloorPlanAlbum/         # 도면 앨범
├── Models/                 # 데이터 모델·도면 구조·저장소
├── Global/                 # 공통 UI·도구·디자인 시스템
├── Services/               # 권한 관리
├── Showcase/               # 기능 안내 UI
└── Assets.xcassets/        # 브랜드·색상·앱 아이콘
```

</details>

<br>

## 시작하기

### 개발 환경

| 항목 | 요구 사항 |
| :--- | :--- |
| 실행 대상 | iPadOS **26.5 이상** · iPad 전용 |
| 개발 도구 | iPadOS 26.5 이상 SDK를 지원하는 Xcode |
| Swift 언어 모드 | **5** (`SWIFT_VERSION = 5.0`) |
| 공간 스캔 | LiDAR를 지원하고 RoomPlan을 사용할 수 있는 iPad 실기기 |

### 실행

```bash
git clone --branch develop https://github.com/DeveloperAcademy-POSTECH/2026-C6-M04-All4You.git
cd 2026-C6-M04-All4You
open All4You.xcodeproj
```

1. Xcode에서 **All4You** 스킴을 선택합니다.
2. 실기기로 실행할 경우 **Signing & Capabilities → Team**을 설정합니다.
3. iPad 실행 대상을 선택하고 실행합니다 (`⌘R`). 공간 스캔은 지원 실기기에서 확인합니다.
4. 사용할 기능에 따라 카메라·사진 보관함·위치 접근을 허용합니다.

### 도면 변환 API 설정

변환 서버 코드는 이 저장소에 포함되어 있지 않습니다. 클라이언트에는 기본 서버 주소가 설정되어 있으며, 개발용 서버는 다음과 같이 지정할 수 있습니다.

**Debug 빌드**에서는 **Product → Scheme → Edit Scheme → Run → Arguments → Environment Variables**에 아래 값을 추가합니다.

```text
FLOORPLAN_API_URL = https://your-floorplan-api.example.com
```

**Release 빌드**에서는 Info.plist의 `FloorPlanAPIURL` 키로 서버 주소를 지정합니다. URL을 따로 지정하지 않으면 코드의 기본 주소를 사용합니다.

<details>
<summary><strong>변환 API 계약 보기</strong></summary>

| 항목 | 형식 |
| :--- | :--- |
| 요청 | `POST /v1/floor-plans` |
| 본문 | `multipart/form-data`의 `image` 필드에 JPEG 첨부 |
| 업로드 크기 | JPEG 변환 후 **10 MiB 이하** |
| 성공 응답 | HTTP `200`, `png_base64`와 `plan` 필드 |
| 응답 데이터 | 도면 PNG의 Base64 문자열과 좌표 JSON 객체 |

자세한 요청 처리는 [FloorPlanConversion.swift](All4You/FloorPlanImport/FloorPlanConversion.swift)에서 확인할 수 있습니다.

</details>

<br>

## 팀

<div align="center">

### All4You

**Apple Developer Academy @ POSTECH · 2026 Challenge 6 · 오전 4팀**

| Tech | Design |
| :---: | :---: |
| 가니 · 시도 · 실라 · 큐 | 바라 · 키위 |
| Ganni · Sido · Scylla · Cue | Bara · Kiwi |

</div>

<br>

---

<div align="center">

**FIRELINE**<br>
현장의 기록을, 하나의 도면으로.

</div>
