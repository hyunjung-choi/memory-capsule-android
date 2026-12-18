# 기억의 캡슐 (Memory Capsule) — Android

> 임시 README입니다. (1차 MVP 데모 기준)

**고립 가구·시니어를 위한 정서 케어 및 일상 기록 서비스**의 Android 앱입니다.<br>
어르신이 AI 캐릭터 "기억이"와 음성으로 대화하면, 대화를 분석해 감정·위험 신호를 판단하고 기억 카드로 저장합니다.<br>
보호자는 연결 코드로 어르신과 연결합니다.

## 현재 구현된 기능

### 어르신

- **시작 분기:** 로그인·가입 상태를 보고 역할 선택, 대화, 보호자 홈 중 알맞은 화면으로 보냄
- **가입:** Firebase 익명 로그인 → `POST /users/me`(senior) → 음성 전송·자막 저장·기억 카드 동의
- **AI 음성 대화**
  - 앱과 OpenAI Live가 WebRTC로 음성을 직접 주고받음. 세션 생성(SDP offer/answer)은 서버를 거침
  - AI가 대답한 뒤 자동으로 이어서 듣는 방식. 침묵 시간으로 발화 끝을 판단
  - 발화가 끝날 때마다 `/api/decision`으로 판단을 받아 캐릭터 표정(5종)을 바꿈
  - 위험 단계 R2·R3이면 안전 안내 문구와 상담 전화번호를 보여 줌
  - 작별 인사를 감지하면 AI 인사가 끝난 뒤 자동 종료. 최대 시간에 도달해도 종료
  - 종료 시 전체 자막을 `/sessions/{id}/end`로 보내고 생성·갱신된 기억 카드 수를 받음
  - 마이크 권한 거부, 연결 실패, 시작 응답 없음 등 실패 화면 처리
- **보호자 연결:** `guardian_share`·`schedule_share` 동의 → 6자리 연결 코드 발급(5분 카운트다운, 재발급) → 연결되면 완료 표시. 이미 연결된 보호자가 있으면 목록을 보여 줌

### 보호자

- **가입·로그인:** Firebase 이메일/비밀번호, 입력 검증
- **프로필 등록:** `POST /users/me`(guardian) → `guardian_terms`·`guardian_schedule_manage` 동의
- **어르신 연결:** 코드 입력 → `/pairing/resolve`로 어르신 확인 → `guardian_data_view` 동의 → 관계 선택 → `/guardian/link`
- **홈:** 연결된 어르신 목록, 연결 추가, 로그아웃

### 공통 기반

- **인증:** 모든 요청에 Firebase ID Token을 Bearer로 붙이는 `AuthInterceptor`. 401이면 `TokenAuthenticator`가 토큰을 강제 갱신해서 1회만 재시도
- **에러 처리:** `ApiCaller`가 `{ "error": { code, message } }` 응답과 네트워크 예외를 `ApiException(ApiError)`로 변환 (`HttpError` / `Timeout` / `NoConnection` / `InvalidResponse`)
- **API별 timeout:** `@ReadTimeout(seconds)` 어노테이션을 붙인 API만 read timeout을 늘림 (카드 추출이 최대 60초 걸리는 대화 종료 API 등)
- **재시도 정책:** 과금되는 세션 생성은 자동 재시도하지 않음. 판단 요청은 같은 `utterance_id`로 백오프 재시도. 대화 종료는 409 `decision_in_progress`·503일 때만 재시도
- **디자인:** 피그마 기준 색·글자 테마, 아기 새 캐릭터(표정별 이미지), 말풍선·버튼·선택 카드 등 공통 컴포넌트, 앱 아이콘

## 화면 흐름

```
Launch ─┬─ RoleSelect ─┬─ SeniorOnboarding ─ Conversation ─ SeniorPairing
        │              └─ GuardianLogin ─ GuardianSignUp ─ GuardianProfile ─ GuardianLink ─ GuardianHome
        ├─ Conversation        (가입한 어르신)
        └─ GuardianHome        (가입한 보호자)
```

## 기술 스택

| 영역           | 사용                                                          |
| -------------- | ------------------------------------------------------------- |
| **언어·UI**    | Kotlin, Jetpack Compose, Material 3                           |
| **아키텍처**   | MVVM + UDF (ViewModel이 `StateFlow<UiState>` 노출)            |
| **DI**         | Hilt                                                          |
| **내비게이션** | Navigation Compose + kotlinx-serialization 타입 세이프 라우트 |
| **네트워크**   | Retrofit, OkHttp, kotlinx-serialization                       |
| **인증**       | Firebase Auth                                                 |
| **음성**       | WebRTC (`stream-webrtc-android`), 데이터 채널 `oai-events`    |
| **테스트**     | JUnit4, MockWebServer, kotlinx-coroutines-test                |

- minSdk 24 / targetSdk 37
- `Room`·`WorkManager`는 의존성만 추가 (추후 offline-first용)

## 패키지 구조

```
com.daljoalab.memorycapsule
├─ core/
│  ├─ data/repository/   Repository 인터페이스와 구현
│  ├─ network/           Retrofit API, DTO(Network*), 인증, 에러, timeout
│  ├─ voice/             WebRTC Live 연결(LiveVoiceClient), 이벤트 파싱
│  ├─ model/             순수 Kotlin 도메인 모델
│  ├─ designsystem/      테마, 공통 컴포넌트
│  └─ di/                Hilt 모듈
├─ feature/              launch, roleselect, senioronboarding, conversation,
│                        seniorpairing, guardianauth, guardianlink, guardianhome
└─ navigation/           NavHost, Route
```

`feature`끼리는 서로 참조하지 않고, 화면 이동은 `navigation`에서만 처리

## 빌드 방법

1. Firebase 콘솔에서 `google-services.json` 다운로드
2. 프로젝트 루트의 `local.properties`에 서버 주소 입력 (환경변수도 가능)
   ```properties
   BASE_URL=https://<개발 서버 주소>/
   ```
3. Android Studio에서 실행하거나 아래 명령으로 빌드
   ```powershell
   .\gradlew assembleDebug
   ```
4. 단위 테스트:
   ```powershell
   .\gradlew testDebugUnitTest
   ```

- `local.properties`, `google-services.json`, 키스토어는 커밋하지 않음
- 앱은 OpenAI API 키를 갖지 않으며, 세션 생성·판단·카드 추출은 모두 서버에서 처리

## 진행 중인 작업

- `feature/transcript-server-time`: 자막 시간을 Live 이벤트의 서버 시각 기준으로 통일, 음성 연결 종료 이유 로그, 판단 요청 자막 앞뒤 공백 제거
- `feature/speak-safety-phrase`: 위험 단계 판단 시 안전 문구를 AI가 음성으로도 읽도록 전송
