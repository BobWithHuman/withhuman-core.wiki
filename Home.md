# WithHuman Core

WithHuman Core는 AI Agent의 Tool Calling 과정에서
사용자의 의도와 다른 행동을 탐지하고 제어하기 위한 보안 엔진입니다.

## Goals

- User Intent와 Tool Call의 정합성 검증
- Indirect Prompt Injection 대응
- Tool 실행 직전 정책 판단
- ALLOW / DENY / REVIEW 결정

## Documentation

- [Architecture](Architecture)
- [Threat Model](Threat-Model)
- [Decision Engine](Decision-Engine)
- [Evaluation](Evaluation)