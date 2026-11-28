# Smart PushTo

스마트폰을 망원경 경통에 달아 **디지털 셋팅 서클(DSC) / 푸시투 엔코더**처럼 쓰게 해 주는 Android 앱입니다. 폰의 방향 센서로 망원경이 가리키는 방위각과 고도각을 재고, 그 값을 천체 관측 앱으로 보냅니다.

이 저장소에는 설치 파일(APK)만 있습니다.

## 화면

| 낮 모드 | 야간 모드 |
|:---:|:---:|
| <img src="screenshots/day.png" width="300" alt="낮 모드 화면"> | <img src="screenshots/night.png" width="300" alt="빨간색 야간 모드 화면"> |

## 내려받기

[Releases](../../releases/latest)에서 `app-release.apk`를 내려받아 설치합니다. Android 8.0 이상에서 동작합니다.

## 주요 기능

- 방위(Az)·고도(Alt) 실시간 측정, 엔코더 분해능 7200 steps/바퀴(0.05° 단위)
- 방위 모드 세 가지: Hybrid(기본), Compass, Gyro
- Wi-Fi(휴대폰 핫스팟, 4030 포트)와 Bluetooth 연결
- Basic Encoder(Tangent/BBox 계열) 프로토콜
- 빨간색 야간 모드
- 광고 없음, 개인정보 수집 없음

## 사용 방법

1. 폰을 경통 위에 단단히 고정합니다. 폰의 위쪽이 망원경이 보는 방향을 향하게 합니다.
2. 앱에서 연결 방식(Wi-Fi 또는 Bluetooth)을 고릅니다. Wi-Fi는 앱의 안내대로 휴대폰 핫스팟을 켭니다.
3. 천체 관측 앱의 망원경 설정에서 엔코더(Basic Encoder) 방식을 고르고, 앱에 표시된 IP 주소와 포트 4030으로 연결합니다. 엔코더 분해능은 7200으로 합니다.
4. 천체 관측 앱에서 별 1~2개로 정렬(align)한 뒤 사용합니다.

## 알아 두세요

- 정확도는 폰 센서의 품질과 주변 금속·자석의 영향을 받습니다.
- 앱이 화면에 떠 있는 동안에만 값이 갱신됩니다.
- 이 APK로 설치한 앱은 나중에 Google Play 버전과 서명이 달라서 Play에서 바로 업데이트되지 않을 수 있습니다. 그때는 앱을 지우고 Play에서 다시 설치하세요.
- 예전 테스트 버전(패키지 `com.example.hoppingsafari`)이 깔려 있으면 4030 포트가 겹치니 먼저 지우세요.

SkySafari는 Simulation Curriculum Corp.의 상표입니다. 이 앱은 SkySafari 및 Simulation Curriculum과 관련이 없습니다.
