---
topic: "edge_ai_inference"
display_name: "엣지 AI 추론 (Edge AI Inference)"
last_updated: "2026-04-07T00:00:00Z"
related_companies: ["nvidia_robotics", "tesla_optimus", "boston_dynamics", "unitree_robotics", "waymo"]
---

# 엣지 AI 추론 (Edge AI Inference)

## 개요
클라우드가 아닌 로봇 자체(온보드) 컴퓨팅 자원에서 AI 모델을 실시간으로 실행하는 기술. 로봇은 저지연(latency)·오프라인 환경·실시간 제어가 필수이므로, 고성능 엣지 AI 칩과 경량 모델이 핵심 경쟁력이다.

## 왜 로봇에서 엣지 추론이 중요한가
- **저지연**: 물리적 행동 제어는 10~100ms 이내 응답 필요. 클라우드 왕복 불가
- **신뢰성**: 네트워크 단절 상황에서도 동작 필요
- **개인정보**: 가정·의료 환경에서 데이터 외부 전송 제한
- **비용**: 클라우드 추론 비용을 로봇 수천 대에 적용 시 경제성 문제

## 주요 하드웨어 플랫폼

| 칩/모듈 | 제조사 | 특징 |
|---|---|---|
| **Jetson Thor** | [[nvidia_robotics]] | 인간형 로봇 전용 SoC. 800 TOPS, Transformer Engine |
| **Jetson Orin** | [[nvidia_robotics]] | 현재 표준. 275 TOPS. Spot, 다수 로봇 사용 |
| **FSD Chip** | [[tesla_optimus]] | Tesla 자체 설계. Optimus 전용 |
| **Snapdragon Robotics** | Qualcomm | 모바일 AI 칩 로봇 전용. 저전력 강점 |
| **Intel RealSense** | Intel | 깊이 인식 + 저전력 AI 추론 |

## 모델 경량화 기술
- **양자화 (Quantization)**: FP32 → INT8/INT4로 모델 압축
- **지식 증류 (Knowledge Distillation)**: 대형 모델 → 소형 모델 전이
- **Neural Architecture Search**: 엣지 환경에 최적화된 아키텍처 자동 탐색
- **TensorRT / ONNX**: NVIDIA 추론 최적화 런타임

## 자율주행에서의 엣지 AI
- [[waymo]]: 자체 설계 TPU 기반 온보드 추론
- [[tesla_optimus]]: FSD 칩 — 카메라 기반 실시간 인식·계획
- [[baidu_apollo]]: Horizon Robotics 칩 파트너십

## 관련 기술
- [[foundation_model_for_robotics]]
- [[robot_learning]]
- [[digital_twin]]
