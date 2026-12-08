### 안녕하세요, 프론트엔드 개발자 조하은입니다

화면이 느리거나 예상과 다르게 동작하면, 증상을 살펴 원인을 좁혀 갑니다.<br>
또한 시간이 어디서 오래 걸리는지 측정하여 개선하고, 수정한 동작은 테스트로 확인합니다.

> [블로그](https://moriarchive.dev)

[![solved.ac 프로필](http://mazassumnida.wtf/api/v2/generate_badge?boj=whgkdms0000)](https://solved.ac/whgkdms0000)

### 이렇게 일합니다

**1. 성능 문제는 측정부터 합니다**<br>
그래빗 메인 화면이 느릴 때, 이미지가 원인이라고 가정하지 않고 LCP를 측정했습니다. LCP 시간의 78%가 JS 대기라는 것을 확인했습니다. 같은 빌드도 네트워크에 따라 측정값이 최대 1.2초씩 달라져, API 응답을 녹화·재생하는 환경을 만들어 전후 결과를 비교했습니다.

**2. 재현되지 않는 문제는 범위부터 좁힙니다**<br>
모여 앱이 심사 기기에서만 로그인 뒤 멈췄습니다. 오류 안내도 나오지 않는다는 점에서 "응답이 오지 않는 경우"로 범위를 좁혔습니다. 요청 대기 시간을 15초로 제한하고, 백엔드와 함께 API 주소를 테스트 도메인에서 고정 도메인으로 바꿨습니다. 이후 API가 정상적으로 호출됐으며, 다음 심사에서 발생했던 해외 로그인 문제에도 대응해 iOS와 Android 앱을 출시했습니다.

**3. 기존 동작을 확인한 뒤 구조를 바꿉니다**<br>
그래빗 화면을 FSD 구조로 옮길 때, 기존 화면의 분기·문구·API 요청 순서를 먼저 기록했습니다. 화면 8개의 동작을 검증 기준(AC) 89개로 정리하고 테스트를 작성한 뒤 이전했습니다. 동작이 달라졌을 때 의도한 변경인지 오류인지 구분할 수 있었습니다.

### 프로젝트

| 프로젝트 | 맡은 일 | 결과 |
| --- | --- | --- |
| [그래빗](https://gravit-cs.vercel.app)<br>CS 학습 서비스<br>11인 팀 · FE 2인 | <ul><li>첫 화면에서 쓰지 않는 코드를 별도로 불러오도록 분리했습니다</li><li>기존 동작을 테스트로 확인하며 화면을 FSD 구조로 옮겼습니다</li><li>Claude Code와 Codex가 같은 규칙과 검사를 따르도록 개발 하네스를 구성했습니다</li><li>iOS 개발자가 없어 WebView 기반 앱 구현부터 심사 대응·출시까지 맡았습니다</li></ul> | 첫 로딩 JS 841 → 507 KiB (−40%)<br>화면 8개를 검증 기준(AC) 89개로 검증<br>iOS 앱 출시 |
| [모여](https://www.moyeo.app)<br>일정·위치 조율 서비스<br>5인 팀 · FE 2인 | <ul><li>Android WebView에서만 메시지를 받지 못하던 원인을 찾아 수정했습니다</li></ul> | iOS·Android 출시<br>가입 106명 |

### 기술

| 분류 | 기술 |
| --- | --- |
| 화면 개발 | <img src="https://go-skill-icons.vercel.app/api/icons?i=react,nextjs,typescript&amp;theme=dark" alt="React, Next.js, TypeScript" title="React, Next.js, TypeScript" height="40" /> |
| 상태 관리 | <img src="https://go-skill-icons.vercel.app/api/icons?i=zustand,reactquery&amp;theme=dark" alt="Zustand, TanStack Query" title="Zustand, TanStack Query" height="40" /> |
| API 연동 | Orval · OpenAPI Generator |
| 스타일링·UI | <img src="https://go-skill-icons.vercel.app/api/icons?i=tailwindcss,emotion,shadcn&amp;theme=dark" alt="Tailwind CSS, Emotion, shadcn/ui" title="Tailwind CSS, Emotion, shadcn/ui" height="40" /> |
| 테스트·문서화 | <img src="https://go-skill-icons.vercel.app/api/icons?i=vitest,testinglibrary,storybook&amp;theme=dark" alt="Vitest, React Testing Library, Storybook" title="Vitest, React Testing Library, Storybook" height="40" /> |
| 웹·앱 연동 | <img src="https://go-skill-icons.vercel.app/api/icons?i=reactnative,expo&amp;theme=dark" alt="React Native, Expo" title="React Native, Expo" height="40" /><br>WebView 브리지 |
| 빌드·협업 | <img src="https://go-skill-icons.vercel.app/api/icons?i=pnpm,vite,git,figma,turborepo&amp;theme=dark" alt="pnpm, Vite, Git, Figma, Turborepo" title="pnpm, Vite, Git, Figma, Turborepo" height="40" /> |
| AI 개발 도구 | <img src="https://go-skill-icons.vercel.app/api/icons?i=claudecode,codex&amp;theme=dark" alt="Claude Code, Codex" title="Claude Code, Codex" height="40" /> |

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
