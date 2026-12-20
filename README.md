# UnrealVR51First

Unreal Engine 5.1 기반 VR 템플릿 테스트 프로젝트(`VR51Test`). Blueprint와 에셋으로 구성되어 있다.

Last updated: 2026-12-20

## 용도 및 구성

이 저장소는 Unreal Engine 5.1 VR 템플릿을 바탕으로 한 테스트 프로젝트로, 아래 리소스를 포함한다.

- **VR 템플릿 (`Content/VRTemplate`)**: `VRTemplateMap` 맵, `VRGameMode`, `VRPawn`, 물체 잡기(`GrabComponent`, `Grabbable_SmallCube`), 텔레포트(`VRTeleportVisualizer`), 무기(`Pistol`, `Projectile`), 메뉴(`Menu`, `WidgetMenu`), 입력 액션(`IMC_*`, `IA_*`), 햅틱, VFX, 머티리얼
- **VR 스펙테이터 (`Content/VRSpectator`)**: `VRSpectator` Blueprint, `EVRSpectatorMode`, FOV/이동/시점/페이드용 입력 액션
- **XR 마네킹 (`Content/Characters/MannequinsXR`)**: 손 모델과 손가락 애니메이션(Grasp, Point, ThumbUp, IndexCurl 등)
- **HS 콘텐츠 (`Content/HS_Content`)**: `BP_Bong`, Megascans `Rusty_Drive_Shaft` 에셋
- **기타 에셋**: `Content/FPWeapon`(1인칭 무기 에셋), `Content/LevelPrototyping`(프로토타이핑 메시/재질), `Content/MSPresets`(Megascans 머티리얼 프리셋)
- **프로젝트 설정 (`Config`)**: 시작 맵은 `/Game/VRTemplate/Maps/VRTemplateMap`, 기본 게임 모드는 `VRGameMode_C`, `bStartInVR=True`, SteamVR 컨트롤러 바인딩 프로필(`Config/SteamVRBindings/*.json`)
- **플랫폼 리소스**: Android 아이콘/스플래시 이미지(`Build/Android/res/drawable-*`), HoloLens 타깃 설정(`Platforms/HoloLens/Config/HoloLensEngine.ini`)

## 활성화된 플러그인

`VR51Test.uproject`에 명시된 플러그인은 다음과 같다.

| 플러그인 | 지원 타깃 플랫폼 |
|---|---|
| `ResonanceAudio` | (별도 제한 없음) |
| `OpenXR` | Win64, Linux, Android, HoloLens |
| `OculusVR` | Win64, Android |
| `SteamVR` | Win64, Linux |

`.uproject`의 `TargetPlatforms`에는 Android, IOS, Linux, Mac, PS4, PS5, Windows, WindowsNoEditor, Switch, XboxOne, XSX, HoloLens가 나열되어 있다.

## 실행 방법

- 프로젝트 파일은 `VR51Test.uproject`이며 `EngineAssociation`이 `5.1`로 지정되어 있다. Unreal Engine 5.1에서 이 파일을 열어 사용한다.
- 저장소에는 C++ `Source/` 디렉터리와 별도 빌드/실행 스크립트가 없다. 콘텐츠와 Blueprint, 에디터 설정으로만 구성되어 있다.

## 저장소 구조

```text
UnrealVR51First/
├── VR51Test.uproject          # UE 5.1 프로젝트 파일, 활성 플러그인 정의
├── Build/Android/res/         # Android 아이콘 및 스플래시(drawable-*)
├── Config/                    # Default*Engine/Game/Input/Editor.ini, SteamVRBindings
├── Content/
│   ├── VRTemplate/            # VR 템플릿 맵, Blueprint, 입력, VFX, 머티리얼
│   ├── VRSpectator/           # VR 스펙테이터 Blueprint 및 입력
│   ├── Characters/MannequinsXR/  # XR 손 모델/애니메이션/머티리얼/텍스처
│   ├── HS_Content/            # BP_Bong, Megascans 에셋
│   ├── FPWeapon/              # 1인칭 무기 에셋
│   ├── LevelPrototyping/      # 프로토타이핑 메시/머티리얼
│   └── MSPresets/             # Megascans 머티리얼 프리셋
├── Platforms/HoloLens/Config/ # HoloLensEngine.ini
└── .gitignore                 # UnrealEngine + VisualStudio gitignore 템플릿
```

## 요구사항 및 주의사항

- Unreal Engine 5.1이 필요하다(`VR51Test.uproject`의 `EngineAssociation: "5.1"`).
- `Config/steamvr_ue_editor_app.json`에 작성자 로컬 경로(`C:/Users/SiuSiu/...`)가 포함되어 있으므로 다른 환경에서는 SteamVR 바인딩 경로가 맞지 않을 수 있다.
- `.gitignore`는 UnrealEngine/VisualStudio 템플릿 기준이며, `Binaries`, `Intermediate`, `Saved`, `DerivedDataCache` 등을 제외한다.
- 저장소에 라이선스 파일은 포함되어 있지 않다.
