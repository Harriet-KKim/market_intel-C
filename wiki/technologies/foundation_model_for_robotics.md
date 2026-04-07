---
topic: "foundation_model_for_robotics"
display_name: "로봇 파운데이션 모델 (Foundation Model for Robotics)"
last_updated: "2026-04-07T00:00:00Z"
related_companies: ["physical_intelligence", "skild_ai", "nvidia_robotics", "figure_ai", "boston_dynamics"]
---

# 로봇 파운데이션 모델 (Foundation Model for Robotics)

## 개요
대규모 데이터로 사전학습된 단일 모델이 다양한 로봇 플랫폼·환경·작업에 적용되는 패러다임. LLM(대형언어모델)이 언어 분야에서 이룬 혁신을 로봇 제어·조작 분야로 전이하는 시도다. "한 번 학습, 어디서나 동작(train once, deploy anywhere)"이 목표.

## 핵심 아키텍처

### VLA (Vision-Language-Action)
- 시각(카메라) + 언어(명령) 입력 → 로봇 행동 출력
- 대표: RT-2 (Google DeepMind), π0 (Physical Intelligence), GR00T (NVIDIA)

### Diffusion Policy
- 확산 모델(Diffusion Model)로 행동 시퀀스를 생성
- 연속 행동 공간에서 다모달 분포를 표현하는 데 탁월
- [[physical_intelligence]]의 π0가 적용

### ACT (Action Chunking Transformer)
- 트랜스포머 기반 모방학습 정책
- 짧은 행동 청크를 반복 예측해 복잡한 조작 수행

## 주요 모델 현황

| 모델 | 개발사 | 특징 |
|---|---|---|
| π0 / π0.5 | [[physical_intelligence]] | Diffusion + VLA, 다양한 하드웨어 지원 |
| GR00T | [[nvidia_robotics]] | NVIDIA 플랫폼 통합, 멀티모달 |
| RT-2 / RT-X | Google DeepMind | 인터넷 사전학습 + 로봇 파인튜닝 |
| Helix | [[figure_ai]] | Figure 로봇 전용 VLA |
| Generalist Brain | [[skild_ai]] | 범용 정책 모델, 스텔스 개발 중 |

## 기술 과제
- **데이터 부족**: 고품질 로봇 조작 데이터가 언어 데이터 대비 극히 적음
- **[[sim_to_real]] 격차**: 시뮬레이션 학습이 실물에서 성능 저하
- **실시간 추론**: 엣지 디바이스([[edge_ai_inference]])에서 저지연 실행
- **안전성**: 예상 외 동작 방지, 인간 근접 환경 안전 보장

## 관련 기술
- [[robot_learning]]
- [[sim_to_real]]
- [[humanoid_robotics]]
- [[edge_ai_inference]]
