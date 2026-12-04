### 안녕하세요, 프론트엔드 개발자 조하은입니다

화면이 느리거나 이상하게 동작하면, 저는 먼저 증상부터 좁혀 봅니다.<br>
느리다면 어디서 시간이 드는지 재 보고, 고친 동작은 다시 깨지지 않게 테스트로 묶어 둡니다.

[블로그](https://moriarchive.dev) · [알고리즘 풀이](https://github.com/hani0903/algorithm-study)

[![solved.ac 프로필](http://mazassumnida.wtf/api/v2/generate_badge?boj=whgkdms0000)](https://solved.ac/whgkdms0000)

### 이렇게 일합니다

**1. 추측하기 전에 먼저 잽니다**<br>
그래빗 메인 화면이 느릴 때 이미지 탓이라고 넘겨짚지 않고 LCP를 쟀습니다. 시간의 78%가 JS를 기다리는 데 쓰이고 있었는데요. 같은 빌드도 와이파이에 따라 1.2초까지 흔들려서, API 응답을 녹화해 다시 틀어 주는 측정 환경부터 만들었습니다.

**2. 재현되지 않는 문제는 범위부터 좁힙니다**<br>
모여 앱이 심사 기기에서만 로그인 뒤 멈췄습니다. 원인을 "응답이 오지 않는 경우"로 좁혀 무제한이던 대기 시간에 15초 상한을 두었고, 백엔드와 함께 테스트 도메인을 고정 도메인으로 바꿨습니다. 다음 심사에서 iOS와 Android 모두 출시했습니다.

**3. 바꾸기 전에 지금 동작을 테스트로 묶습니다**<br>
그래빗 화면을 새 구조(FSD)로 옮길 때, 기존 화면의 분기·문구·API 요청 순서를 먼저 기록했습니다. 화면 8개를 AC 89개로 고정한 뒤에 옮겨서, 바뀐 동작이 의도한 것인지 실수인지 구분할 수 있었습니다.

### 프로젝트

| 프로젝트 | 맡은 일 | 결과 |
| --- | --- | --- |
| [그래빗](https://gravit-cs.vercel.app)<br>CS 학습 서비스<br>11인 팀 · FE 2인 | 첫 화면 로딩을 측정해 쓰지 않는 코드를 떼어 냈습니다<br>기존 화면의 동작을 AC와 테스트로 고정한 뒤 FSD 구조로 옮겼습니다<br>팀이 AI 도구를 같은 규칙으로 쓰도록 개발 하네스를 만들었습니다 | 첫 로딩 JS 841 → 507 KiB (−40%)<br>화면 8개를 AC 89개로 검증 |
| [모여](https://www.moyeo.app)<br>일정·위치 조율 서비스<br>5인 팀 · FE 2인 | 앱을 다시 켜도 로그인이 유지되도록 WebView 세션 복원을 만들었습니다<br>Android에서만 앱 메시지가 오지 않던 원인을 찾아 고쳤습니다 | iOS·Android 출시<br>가입 72명 |

### 기술

| 분류 | 기술 |
| --- | --- |
| 화면 개발 | <img src="https://skillicons.dev/icons?i=react,nextjs,ts" alt="React, Next.js, TypeScript" height="40" /> |
| 상태 관리 | <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square" alt="Zustand" /> <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Query" /> |
| API 연동 | <img src="https://img.shields.io/badge/Orval-6B4FBB?style=flat-square" alt="Orval" /> <img src="https://img.shields.io/badge/OpenAPI_Generator-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white" alt="OpenAPI Generator" /> |
| 스타일링·UI | <img src="https://skillicons.dev/icons?i=tailwind,emotion" alt="Tailwind CSS, Emotion" height="40" /> <img src="https://img.shields.io/badge/shadcn/ui-000000?style=flat-square&logo=shadcnui&logoColor=white" alt="shadcn/ui" /> |
| 테스트·문서화 | <img src="https://skillicons.dev/icons?i=vitest" alt="Vitest" height="40" /> <img src="https://img.shields.io/badge/React_Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white" alt="React Testing Library" /> <img src="https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white" alt="Storybook" /> |
| 웹·앱 연동 | <img src="https://skillicons.dev/icons?i=react" alt="React Native" height="40" /> <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" /> <img src="https://img.shields.io/badge/WebView_브리지-5A5A70?style=flat-square" alt="WebView 브리지" /> |
| 빌드·협업 | <img src="https://skillicons.dev/icons?i=pnpm,vite,git,figma" alt="pnpm, Vite, Git, Figma" height="40" /> <img src="https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white" alt="Turborepo" /> |
| AI 개발 도구 | <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" /> <img src="https://img.shields.io/badge/Codex-412991?style=flat-square" alt="Codex" /> |

### 최근 블로그 글

<!-- BLOG-POST-LIST:START -->
- [[Browser] 브라우저가 HTML을 화면에 그리는 과정](https://www.moriarchive.dev/blog/browser-rendering-pipeline)
- [[React] 재조정&lpar;Reconciliation&rpar;이란?](https://www.moriarchive.dev/blog/react-reconciliation)
- [[React] 렌더 단계와 커밋 단계란?](https://www.moriarchive.dev/blog/react-render-and-commit)
- [[React] 가상 돔&lpar;Virtual DOM&rpar;이란?](https://www.moriarchive.dev/blog/react-virtual-dom)
- [백준 1149 — RGB거리: 마지막 집의 색상별 최솟값](https://www.moriarchive.dev/blog/boj-1149-rgb-street)
<!-- BLOG-POST-LIST:END -->

### 활동·학력·자격

- IT 연합 동아리 CMC 19기 Web 파트 (2026.05 ~ 2026.08)
- 피그마·AI UI 디자인 KDC 수료 (2026.04 ~ 2026.05)
- 인천대학교 임베디드시스템공학과 (2021.01 ~ 2025.08)
- 정보처리기사 (2025.06)
