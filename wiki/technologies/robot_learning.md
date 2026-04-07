---
topic: "robot_learning"
display_name: "로봇 학습 (Robot Learning)"
last_updated: "2026-04-07T00:00:00Z"
related_companies: ["physical_intelligence", "skild_ai", "nvidia_robotics", "figure_ai", "boston_dynamics", "agility_robotics"]
---

# 로봇 학습 (Robot Learning)

## 개요
로봇이 사전 프로그래밍 없이 경험·데이터로부터 스스로 행동 정책을 학습하는 기술 분야. 제조·물류·가정 등 다양한 환경에서 로봇이 범용 작업을 수행하기 위한 핵심 기반 기술이다.

## 주요 학습 패러다임

### 모방 학습 (Imitation Learning / IL)
- 인간 시연 데이터에서 행동 정책을 학습
- **장점**: 샘플 효율적, 안전한 수집 가능
- **단점**: 분포 이탈(Distribution Shift) 취약
- 방법: Behavioral Cloning, DAGGER, ACT

### 강화 학습 (Reinforcement Learning / RL)
- 보상 신호를 통해 시행착오로 정책 최적화
- **장점**: 슈퍼휴먼 성능 가능
- **단점**: 샘플 비효율, 보상 설계 어려움
- 방법: PPO, SAC, TD-MPC

### 시뮬레이션 기반 학습
- [[sim_to_real]] 참조
- [[nvidia_robotics]] Isaac Lab, MuJoCo, Genesis 활용

### 대규모 사전학습 (Foundation Model)
- [[foundation_model_for_robotics]] 참조
- 인터넷 비디오 + 로봇 데이터 혼합 학습

## 데이터 수집 방법

| 방법 | 설명 | 사용 기업 |
|---|---|---|
| 텔레오퍼레이션 | 인간이 원격 조작하며 시연 수집 | [[physical_intelligence]], [[figure_ai]] |
| 시뮬레이션 | 가상 환경에서 대규모 합성 데이터 | [[nvidia_robotics]], [[boston_dynamics]] |
| 현장 배치 데이터 | 실제 배치 로봇의 운영 데이터 | [[agility_robotics]], [[tesla_optimus]] |
| 인터넷 비디오 | 인간 행동 비디오에서 사전학습 | Google DeepMind |

## 기술 과제
- **데이터 병목**: 고품질 로봇 조작 데이터 수집 비용이 극히 높음
- **일반화**: 특정 환경·객체에서 학습한 정책이 새 환경에서 실패
- **안전성**: 학습 과정 및 배포 중 위험 행동 방지

## 관련 기술
- [[foundation_model_for_robotics]]
- [[sim_to_real]]
- [[humanoid_robotics]]
