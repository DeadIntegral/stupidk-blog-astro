---
title: dev-weekly 2026-12-12
date: "2026-12-12T19:54:00+09:00"
description: "ESLint의 Rust 전환 논의, AI가 바꾸는 오픈소스 기여와 개발자의 정체성, npm의 ESM 지원 확대, TypeScript 기반 터미널 앱 도구와 Chrome의 양자컴퓨팅 대비 보안 정책을 살펴봅니다."
tags: ["eslint", "rust", "ai", "npm", "esm", "typescript", "chrome", "security"]
---

# Javacript

### [Why not rewrite ESLint in Rust?](https://github.com/eslint/eslint/discussions/21626)

- ESLint를 Rust로 변환하게 될 경우 생기는 변화들
    - 자원봉사자로 유지보수중. 가장 활발하게 활동하는 팀원도 주 10시간.
    - 에코 시스템이 JS중심. 변경하면 기존 기여자를 잃을 수 있고 호환성도 재구축 필요.
    - ESLint가 뛰어난 이유 중 하나는 ESLInt 자체의 코드베이스를 검사하는데 ESLint를 사용하는 것. Rust로 전환하면 자연스럽게 발생하는 추가 테스트 루프를 잃게될 것.
    - 프로젝트의 정체성이슈와 성능.
- 왜 Rust로 바꾸지 않느냐는건 왜 빠르지 않냐는 것. 언어 변경이 최선의 해결책 아님. 지금 상태에서도 성능 개선 가능.

### [Why we're closing pull requests on Video.js](https://videojs.org/blog/closing-external-pull-requests)

- 인공지능으로 코드를 작성하는것은 저렴해짐. 하지만 코드가 무엇을 해야 하는지 아는것은 다름. 어차피 봇이 코드를 작성한 거라면 우리가 만든봇을 선호할 것. 직접 프롬프트를 지정하면 결과물이 의도와 더 정확히 일치할것이라는 확신 생김.

# Nodejs

### [NPM ESM vs CJS](https://github.com/wooorm/npm-esm-vs-cjs)

- 퍼블릭 npm 레지스트리에서 ESM, CJS 점유율에 대한 데이터
- 26년 6월 38%에서 26년 12월 47.6% 지원으로 크게 증가

### [TUI: Terminal apps written in Typescript](https://tui-sdk.dev/)

- 앱을 약 2MB 크기의 네이티브 바이너리로 컴파일. 시작시간은 2ms 메모리는 4MB.
- 사람 뿐 아니라 에이전트들이 사용하는 도구.
- 레이아웃, 셰이더, 모션, 게임, 캔버스 차트 등 다양한 그래픽 지원

# AI

### [AI made me quit my developer career](https://isellsoap.net/articles/ai-made-me-quit-my-developer-career/)

- AI가 일자리를 빼앗아서 떠나는게 아니라, 개발하는 과정의 즐거움과 직업의 정체성이 달라져서 은퇴 결심
- 결과만 존재하고 배우지 못하게 됨. 인공지능이 한 일은 이 직업이 얼마나 특별했는지를 냉혹하게 보여준 것.

# ETC

### [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)

- 구글인 미래의 양자컴퓨터가 HTTPS의 공개키 암호화를 무력화할 위협에 대비해 크롬의 인증서 신뢰 정책 변경.
- 27년 3월부터 CA의 `ECDSA P-256` 키를 신뢰안함. 장기적으로는 MTC(머클트리인증서)를 지원할 예정. 다른 메이저 브라우저도 MTC 지원 발표.

### Release

- [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)
- [hono v5.0.0](https://github.com/honojs/hono/releases/tag/v5.0.0) - 패키지 크기 절반. only ESM
- [nextjs 16.5](https://nextjs.org/blog/next-16-5)
    - 터보팩 빌드 속도 향상. 콜드 컴파일 4.2배, 메모리 사용량은 38%감소 디스크 캐시 크기 14% 감소.
    - go proxy, go route handler 등 실험적인 네이티브 기능 지원.
- [storybook 11](https://storybook.js.org/blog/storybook-11/) - 에이전트 경험 최적화
- [motion 15](https://x.com/motiondotdev/status/2129943347221717321)
- [rolldown v.1.4.0](https://github.com/rolldown/rolldown/releases/tag/v1.4.0)
- [ArkType 3.0](https://arktype.io/docs/blog/3.0)
