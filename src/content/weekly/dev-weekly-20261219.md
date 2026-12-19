---
title: dev-weekly 2026-12-19
date: "2026-12-19T19:14:00+09:00"
description: "Bun 기반 툴링과 테스트 분배를 통한 CI 성능 개선, AI 시대 WebAssembly의 역할, Cloudflare의 Git 저장소 4천만 개 운영 경험과 Astro, Rolldown, React Native 릴리스를 살펴봅니다."
tags: ["ci", "bun", "performance", "wasm", "ai", "cloudflare", "git", "typescript"]
---

# Javascript

### [How we made our CI 3x faster](https://glass.ramp.com/news/how-we-made-our-ci-3x-faster)

- oxfmt, oxlint, TS, Vitest를 Bun으로 툴링 통합.
- 테스트 파일 개수가 아니라 실행 시간 기준으로 샤드 분배. PR에서는 변경된 코드의 의존성만 테스트 실행.
- 목적은 검증의 신뢰성을 유지하면서 CI 성능 개선.

# WASM

### [Recalculating How We Use WebAssembly](https://sarah.dev/blog/recalculating-how-we-use-webassembly/)

- AI 시대가 되면서 WASM의 가치 재평가 필요. 브라우저 성능 최적화 도구가 아니라 이식성과 격리를 보장하는 도구.
- AI가 WASM 도입 비용 낮춤. 컨테이너보다 웜업이 빠르고 0.5ms 콜드 스타트 가능. AI 에이전트의 등장으로 안전하고 가벼운 코드 실행 환경에 대한 수요에도 적절.

# ETC

### [What we learned from scaling Git to 40 million repos in 3 months](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/#rewriting-our-git-engine-from-zig-to-typescript)

- 3개월만에 깃 저장소 4천만개 운영하면서 얻은 아키텍처 설계 경험 소개글. 개발자들의 협업을 위한 서비스가 아니라 AI 에이전트와 개발 플랫폼을 위한 인프라.
- Cloudflare Artifacts 는 AI 에이전트 작업마다 독립적인 저장소 생성. 저장소마다 Durable Object와 SQLite를 할당해 격리하고 사용하지 않을때는 컴퓨팅 비용 발생안함.
- Zig에서 TS로 전환 - 128MB 메모리 제한 때문에 Zig와 WASM을 선택했지만 실제로 중요한건 데이터를 메모리에 쌓지 않는 스트리밍 설계(데이터 처리 구조).

### Release

- [astro v7.5.0](https://astro.build/blog/astro-750/)
- [rolldown v1.5.0](https://github.com/rolldown/rolldown/releases/tag/v1.5.0)
    - 1.4.0 대비 13~20% 성능 향상, 메모리 사용량 최대 12% 감소.
- [ReactNative 0.89](https://reactnative.dev/blog/2026/12/09/react-native-0.89)
