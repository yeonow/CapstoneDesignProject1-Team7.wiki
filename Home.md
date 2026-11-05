# 🚀 프로젝트명

> **비면허 대역의 신호 탐지 기반 실종자 탐색 기술 개발 및 연구**

---

## 📌 Project Overview

본 프로젝트는 산악 지역 및 재난 현장 등 구조 인력의 접근이 어려운 환경에서 비면허 대역 무선 신호를 활용하여 실종자를 효율적으로 탐색하는 기술을 연구하는 종합설계 프로젝트입니다.

실종자가 Wi-Fi 등의 무선 신호 송출 기기를 소지하고 있다고 가정하고, 수신 신호 강도 지표인 **RSSI(Received Signal Strength Indicator)**를 탐색 단서로 활용합니다.

RSSI는 거리, 전파 손실, 잡음 등에 따라 불규칙하게 변화하므로, 단순한 신호 강도 비교만으로는 효율적인 탐색이 어렵습니다.

이를 해결하기 위해 **Q-Learning 기반 강화학습 알고리즘**을 적용하여 RSSI 변화에 따른 이동 정책을 학습하고, 다양한 실험 조건에서 탐색 성능을 분석합니다.

현재는 실제 드론이나 무선 측정 장비가 아닌 **2차원 격자 기반 시뮬레이션 환경**에서 알고리즘을 구현하고 검증하고 있습니다.

### 🎯 프로젝트 목표

- RSSI 기반 실종자 탐색 알고리즘 개발
- 무선 신호의 경로 손실 및 잡음을 반영한 시뮬레이션 구축
- Q-Learning을 이용한 탐색 이동 정책 학습
- Random Search와의 성능 비교
- 최대 이동 횟수와 RSSI 잡음 수준에 따른 탐색 성능 분석

### ⚙️ 주요 기능

#### 1. RSSI 기반 탐색 환경 시뮬레이션
- 20 × 20 크기의 2차원 격자 환경 구성
- 거리 기반 경로 손실 모델 적용
- Gaussian Shadow Fading을 이용한 RSSI 잡음 구현
- 탐색 대상(Target) 위치 설정 및 관리
- 학습용·평가용 Target 위치 분리
- 에이전트 이동 및 탐색 성공 여부 판정

#### 2. Q-Learning 기반 탐색 알고리즘
- 상·하·좌·우 및 대각선을 포함한 8방향 이동
- RSSI 수준, RSSI 변화 추세, 이전 행동을 활용한 상태 정의
- RSSI 변화와 이동 비용을 반영한 보상 설계
- ε-greedy 정책을 이용한 탐험 및 행동 선택
- Q-Table 갱신을 통한 이동 정책 학습

#### 3. 탐색 알고리즘 성능 평가
- Q-Learning과 Random Search의 탐색 성공률 비교
- 최대 이동 횟수(200 / 300 / 400 Step)에 따른 성능 분석
- RSSI 잡음 표준편차(2 / 4 / 6 / 8 / 10 dB)에 따른 성능 분석
- 서로 다른 난수 시드를 이용한 30회 독립 실행
- 평균 탐색 성공률 및 표준편차 산출
- 실험 결과 CSV 저장 및 그래프 시각화

---

## 📊 Experiment Results

### 실험 환경

| 항목 | 설정 |
|---|---|
| 탐색 환경 | 20 × 20 Grid |
| 시작 위치 | (0, 0) |
| 이동 방향 | 8방향 |
| 탐색 대상 | Random Target (학습·평가 위치 분리) |
| 학습 횟수 | 1,000 Episode / Run |
| 평가 횟수 | 100 Episode / Run |
| 독립 실행 | 30 Run |
| 최대 이동 횟수 | 200 / 300 / 400 Step |
| RSSI 잡음 표준편차 | 2 / 4 / 6 / 8 / 10 dB |

### 주요 실험 결과

#### 1. 최대 이동 횟수에 따른 성공률

| Maximum Steps | Q-Learning | Random Search |
|---|---|---|
| 200 | 52.0% | 17.9% |
| 300 | 56.2% | 26.8% |
| 400 | 61.3% | 34.5% |

- RSSI 잡음 표준편차: 2 dB
- 최대 이동 횟수가 증가하는 조건에서 탐색 성공률이 전반적으로 증가함

#### 2. Q-Learning과 Random Search 비교

최대 400 Step, RSSI 잡음 표준편차 2 dB 조건에서:

- **Q-Learning 평균 성공률: 61.3%**
- **Random Search 평균 성공률: 34.5%**
- **성공률 차이: 26.8%p**

본 시뮬레이션 조건에서 Q-Learning이 Random Search보다 높은 평균 탐색 성공률을 보였습니다.

#### 3. RSSI 잡음 수준에 따른 성공률

| Noise Standard Deviation | Q-Learning |
|---|---|
| 2 dB | 61.3% |
| 4 dB | 39.4% |
| 6 dB | 28.7% |
| 8 dB | 23.2% |
| 10 dB | 23.3% |

- 최대 이동 횟수: 400 Step
- 각 잡음 조건에서 Q-Learning을 별도로 학습
- 잡음 수준이 높아질수록 평균 탐색 성공률이 전반적으로 감소함

> **참고:** 위 결과는 장애물이 없는 2차원 시뮬레이션 환경에서 측정한 값이며, 실제 재난 현장에서의 탐색 성능을 직접 검증한 결과는 아닙니다.

---

## 👥 Team

| 이름 | 역할 | 담당 |
|---|---|---|
| 최연우 | 팀장 | Q-Learning 구현 |
| 이은지 | 팀원 | Simulation 환경 구현 |
| 조은비 | 팀원 | RSSI 전처리 및 State/Reward 구현 |
| 홍주아 | 팀원 | 통합 및 실험 실행 환경 구축 |

---

## 📂 Wiki

### 🏗️ 설계
- [Project Overview](Project-Overview)
- [System Architecture](System-Architecture)

### 🔧 개발
- [Hardware](Hardware)
- [Application](Application)
- [Backend & Communication](Backend-and-Communication)

### 📝 기록
- [Development Log](Development-Log)
- [Meeting](Meeting)

### 📚 기타
- [References](References)