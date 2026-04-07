---
topic: "digital_twin"
display_name: "디지털 트윈 (Digital Twin)"
last_updated: "2026-04-07T00:00:00Z"
related_companies: ["nvidia_robotics", "boston_dynamics", "agility_robotics", "fanuc", "yaskawa_electric"]
---

# 디지털 트윈 (Digital Twin)

## 개요
물리적 객체·환경·시스템의 실시간 디지털 복사본. Physical AI 맥락에서는 로봇이 배치될 공장·창고·도시 환경을 정밀하게 시뮬레이션하여, 로봇 학습([[sim_to_real]])·테스트·최적화를 안전하게 수행하는 플랫폼으로 활용된다.

## Physical AI에서의 역할

### 로봇 배치 전 테스트
- 실물 공장/창고의 디지털 트윈에서 로봇 작업 시뮬레이션
- 레이아웃 변경, 로봇 경로 계획 사전 검증
- 충돌·안전 위험 예방

### 학습 데이터 생성
- [[sim_to_real]] 학습을 위한 고품질 합성 데이터 생성
- 실물 수집이 불가능한 위험/희귀 시나리오 재현

### 실시간 감시·예지보전
- 배치된 로봇·설비와 디지털 트윈 실시간 동기화
- 고장 예측, 성능 이상 조기 탐지

## 주요 플랫폼

| 플랫폼 | 제공사 | 특징 |
|---|---|---|
| **NVIDIA Omniverse** | [[nvidia_robotics]] | USD 기반, 실시간 물리, Isaac 통합 |
| **NVIDIA Cosmos** | [[nvidia_robotics]] | 월드 파운데이션 모델, 합성 영상 생성 |
| **Factory Digital Twin** | [[boston_dynamics]], [[agility_robotics]] | 고객 공장 맞춤 디지털 트윈 |
| **Siemens NX / Tecnomatix** | Siemens | 전통 제조업 표준 |

## 산업별 적용 사례
- **자동차 공장**: [[tesla_optimus]] Gigafactory, [[hyundai_robotics]] 현대차 공장
- **물류 창고**: [[agility_robotics]] Robofab, Amazon 풀필먼트 센터
- **자율주행**: [[waymo]], [[baidu_apollo]] 도로 환경 시뮬레이션

## 관련 기술
- [[sim_to_real]]
- [[robot_learning]]
- [[edge_ai_inference]]
