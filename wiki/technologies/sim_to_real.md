---
topic: "sim_to_real"
display_name: "Sim-to-Real 전이 (Simulation to Reality)"
last_updated: "2026-04-07T00:00:00Z"
related_companies: ["nvidia_robotics", "boston_dynamics", "physical_intelligence", "skild_ai"]
---

# Sim-to-Real 전이 (Simulation to Reality)

## 개요
시뮬레이션 환경에서 학습한 로봇 정책을 실제 물리 세계에 적용하는 기술. 실세계 데이터 수집의 비용·위험·시간 한계를 극복하기 위해 가상 환경에서 대규모 학습 후 실물에 전이한다. **Reality Gap**(시뮬레이션과 현실의 물리적 차이)을 줄이는 것이 핵심 과제.

## 핵심 방법론

### 도메인 랜덤화 (Domain Randomization)
- 시뮬레이션에서 물리 파라미터(마찰, 질량, 조명 등)를 무작위 변화
- 다양한 조건에서 학습 → 실물 환경에 견고하게 적응
- [[boston_dynamics]], [[nvidia_robotics]] 적극 활용

### 도메인 적응 (Domain Adaptation)
- 시뮬레이션과 실물의 시각적·물리적 차이를 줄이는 학습 기법
- 실물 데이터 소량으로 시뮬레이션 학습 정책을 파인튜닝

### 물리 기반 시뮬레이션 고도화
- 접촉 역학, 변형 가능 물체, 유체 등 복잡한 물리 정확도 향상
- **Newton** (NVIDIA·MIT·Google 공동 개발): 오픈소스 물리 엔진
- **Genesis**: ML 연구자 커뮤니티 개발 초고속 물리 시뮬레이터

## 주요 플랫폼

| 플랫폼 | 개발사 | 특징 |
|---|---|---|
| Isaac Sim / Isaac Lab | [[nvidia_robotics]] | Omniverse 기반, GPU 가속, RL 학습 특화 |
| MuJoCo | DeepMind (오픈소스) | 연구 표준, 빠른 접촉 물리 |
| Genesis | 커뮤니티 | 초고속 (MuJoCo 대비 ~100x), Python API |
| Cosmos | [[nvidia_robotics]] | 월드 파운데이션 모델, 합성 영상 생성 |

## 한계 및 미래 방향
- **[[digital_twin]]**: 특정 실제 환경의 정밀 디지털 복사본을 만들어 Reality Gap 최소화
- **실세계 데이터 혼합**: 시뮬레이션 + 소량 실물 데이터 혼합 학습

## 관련 기술
- [[robot_learning]]
- [[digital_twin]]
- [[foundation_model_for_robotics]]
