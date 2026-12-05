---
title: dev-weekly 2026-12-05
date: "2026-12-05T21:02:00+09:00"
description: "JavaScript 기반 macOS 자동화 도구 Hammerspoon 2, Node.js 이벤트 루프 지연 측정의 한계, 생성형 AI 사용으로 쌓이는 지적 부채와 Vite·Capacitor 등 도구의 업데이트 소식을 살펴봅니다."
tags: ["devtools", "javascript", "node", "performance", "ai", "vite", "wasm", "typescript"]
---

# Javascript

### [Hammerspoon 2 is here](https://www.hammerspoon.org/)

- macOS를 컨트롤 할 수 있게 해주는 자동화 도구 Lua에서 Javascript로 전환.
- JS로 코드를 작성하면 애플리케이션, 윈도우, 단축키, 키보드, 마우스, 스크린, 파일 시스템, 오디오, 블루투스, 와이파이, 알림 등 macOS API 와 상호작용 가능.

# Nodejs

### [Node.js' Event Loop Delay monitor has been lying to you (for years)](https://jomi-se.com/posts/nodejs-event-loop-delay-monitor/)

- nodejs 의 `monitorEventLoopDelay()` 는 일정 간격으로 샘플을 찍는데 이벤트 루프가 길게 막히면 그동안 찍혔어야 할 샘플이 제거되는 문제. 현재는 빠진 샘플을 보정하지 않음.
- 2019년부터 문제제기가 되었지만 여전히 발생중인데, Nodejs 내부적으로 싸는 HdrHistorm 라이브러리에 이 문제를 보정하는 함수가 존재. `monitorEventLoopDelay()` 에서 다른 함수를 호출하던 중.

# AI

### [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/)

- 이해 없이 결과만 얻으면서 지적 부채가 발생. 기술 부채가 미래의 유지보수 비용이라면, 지적 부채는 지식과 전문성을 축적하지 않은 대가를 미래에 치르는 것.
- AI 를 사용하면 이해하지 못해도 이해한 것처럼 보이게 됨. 그리고 스스로의 이해를 과대평가 함. AI 로 성과가 높아져도 역량이 높아지는건 다름. 친숙함과 이해는 다른 것.
- 개인의 지적 부채는 조직과 사회로 전파. 사회 전체의 판단과 검증 역량이 약해질 수 있음.
- AI 사용 중단이 아니라 지적 부채 상환 필요. AI가 맞는 답을 만들었을 때 지적 부채가 더 쉽게 감춰짐.
- [https://news.hada.io/topic?id=38365](https://news.hada.io/topic?id=38365)

# ETC

### Release

- [vite 8.4](https://vite.dev/blog/announcing-vite8-4)
- [capacitor 9](https://capacitorjs.com/docs/updating/9-0) - cordova 지원 옵셔널로 변경
- [AST Explorer - WASM TS(ts7)](https://ast-explorer.dev/#eNqrVspRslLKSixLLE4uyiwoUdJRKgAKlFQWpEIEdMsTi3OBoslAUSCVD6SqY/IUFGKUIPLemXkpMUpWCsYxebVKtQD3JRkW)
- [GTKX 2.0](https://gtkx.dev/blog/gtkx-2-0)
