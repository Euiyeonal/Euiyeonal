# RL & Bayesian Op-Amp Sizing Optimizer

**강화학습(Fitted Q)과 베이지안 확률추론(Bayesian Ridge Posterior)을 결합해 목표 사양을 만족하는 CMOS Op-Amp 소자 치수를 자동 탐색하고, 실제 Cadence Spectre 시뮬레이션·ViVA 4K 파형·Virtuoso 5K 회로도로 검증하는 데스크톱 아날로그 EDA 자동화 애플리케이션입니다.**

[▶ 1080p 시연 영상 재생 (브라우저 플레이어)](https://euiyeonal.github.io/Euiyeonal/projects/rl-bayesian-opamp-optimizer/demo.html) &nbsp;·&nbsp; [⬇ 1080p MP4 다운로드 (5.4 MB)](https://github.com/Euiyeonal/Euiyeonal/raw/main/projects/rl-bayesian-opamp-optimizer/media/opamp_demo_github.mp4) &nbsp;·&nbsp; [← 프로필로 돌아가기](../../README.md)

---

## 1. 시연 영상

아래 미리보기를 클릭하면 **1080p 30fps 브라우저 플레이어(구간별 챕터 이동 · 일시정지 · 전체화면 지원)**에서 고화질로 바로 시청할 수 있습니다.

[![RL & Bayesian Op-Amp Sizing Optimizer Demo Preview](media/opamp_demo_preview.webp)](https://euiyeonal.github.io/Euiyeonal/projects/rl-bayesian-opamp-optimizer/demo.html)

| 구간 | 타임스탬프 | 주요 확인 내용 |
| :--- | :---: | :--- |
| **01 설계 조건** | `0:02` | 목표 사양(`Gain ≥ 60 dB`, `BW ≥ 10 kHz`, `PM ≥ 60°`), 4종 토폴로지(`P2 · N2 · FC · TC`), PVT 시험 조건 설정 |
| **02 Spectre 최적화** | `0:11` | Fitted Q + Bayesian 정책으로 4종 토폴로지의 후보 분포를 탐색하고 상위 후보를 STB·Transient 정밀 검증 |
| **03 결과 비교 · 보고서** | `0:21` | 목표 대비 여유(Pass/Margin), 19개 Spectre 실측 지표, MOSFET 치수(`W / L / m`) 보고서 및 구조 간 비교 |
| **04 ViVA 4K 파형** | `0:31` | 원본 Cadence ViVA 4K(`3538×1903`) 파형에서 `-3 dB` Gain, `0 dB` UGF, Phase Margin, Step, Slew Rate 마커 확대 검증 |
| **05 Virtuoso 5K 회로도** | `0:49` | 원본 Cadence Virtuoso 5K(`4921×2541`) 회로도를 확대·이동하며 최적화된 `W / L / m` 치수와 연결 확인 |

<details>
<summary>9컷 전체 스토리보드 정지 화면 보기</summary>

![Demo Storyboard](media/storyboard.png)

</details>

---

## 2. 시스템 개요 및 동작 과정

아날로그 Op-Amp 사이징은 이득(Gain), 대역폭(BW/UGF), 위상 여유(PM), 슬루율(Slew Rate), 잡음(Noise), 전력(Power), 입출력 범위(ICMR/OCMR), 포화 영역 유지 조건 등이 강하게 결합된 비선형 다목적 제약 문제입니다.

본 프로그램은 **과거 성공 치수나 고정된 경험적 시드를 주입하지 않는 Cold-Start 독립 학습 원칙**을 따릅니다. 매 실행마다 선택된 회로 구조별로 새로운 탐색 경로에서 직접 Spectre 시뮬레이션을 수행해 전이를 학습하고, 최종 합격 여부는 근사 모델이 아닌 **독립된 Full Spectre 정밀 해석(DC · AC · STB · Transient · Noise · CMRR · PSRR)** 결과만으로 판정합니다.

```mermaid
flowchart LR
    A["1. 설계 조건 입력\n(19개 스펙 · 4종 구조 · PVT)"] --> B["2. 배치 AC 선별\n(구조당 640점 · Spectre APS)"]
    B --> C["3. 강화학습 + 확률추론\n(Local-Support Fitted Q\n+ Bayesian Ridge Posterior)"]
    C --> D["4. 정책 Rollout 평가\n(학습 정책 vs 무작위 대조군)"]
    D --> E["5. 정밀 Full Spectre 검증\n(DC · AC · STB · Tran\nNoise · CMRR · PSRR)"]
    E --> F["6. 백그라운드 원본 캡처\n(4K ViVA 파형 6종\n+ 5K Virtuoso 회로도)"]
```

### 2단계 고속 검증 및 파이프라인 구조
1. **Stage 1 — 배치 AC 선별 (`train` → `rollout`)**: 단일 코너의 주파수·이득·위상·전력·면적 사양이 활성화된 경우, 최대 640개 후보를 하나의 다중 셀 Spectre 넷리스트로 묶어 고속 선별합니다. 이때 DC에서는 버퍼 저역통과 서보로 단위 피드백 동작점을 잡고, AC에서는 출력을 분리해 개루프 응답을 추출합니다.
2. **Stage 2 — 독립 정밀 검증 (`STB / Transient`)**: 선별된 최상위 후보는 11개 전용 테스트 픽스처(루프 안정성 `stb`, 스텝 응답 `tran`, 10 V/V 폐루프 `ac`, DC 선형성 `track`, `icmr/ocmrp/ocmrn` 서보, `cmrr/psrr` `reject`, 입력 환산 잡음 `inNoise`)를 포함한 전체 Spectre 시뮬레이션과 6가지 동작 검사(`polarity`, `bias`, `supply`, `dc_saturation`, `loop`, `step`)를 모두 통과해야 합니다.
3. **선행 파이프라인 캡처**: 구조별 정밀 검증이 완료되는 즉시 다음 구조의 Spectre 탐색이 진행되는 동안 백그라운드에서 **원본 Cadence ViVA 4K 파형 6장**과 **원본 Cadence Virtuoso 5K 회로도**를 자동 생성·해시 검증(`SHA-256`)해 결과 화면 전환 시 대기 시간을 최소화했습니다.

---

## 3. 핵심 알고리즘 원리

### 3.1 설계 공간과 제약 점수화
각 토폴로지는 기준 소자 치수 대비 지수 배율과 신호 채널 길이($L_{\text{signal}}$), 보상 저항·커패시터($R_z, C_c$)를 포함하는 **8차원 이산 설계 공간**으로 표현됩니다.

모든 활성 사양 $k$는 목표값 대비 정규화된 **부호 있는 여유(signed margin)** $m_k$로 변환됩니다($m_k \ge 0$이면 충족, $m_k < 0$이면 미달). 필수 사양 집합 $H$와 선호 사양 집합 $S$에 대해 종합 제약 위반량 $D$와 선호 유틸리티 $U$를 다음과 같이 정의합니다.

$$d_k = \max(0, -m_k), \qquad D = \max_{k \in H} d_k + 0.25 \cdot \frac{1}{|H|}\sum_{k \in H} d_k$$

$$U = \frac{\sum_{k \in S} w_k \left(\frac{1}{2} + \frac{1}{2}\tanh m_k\right)}{\sum_{k \in S} w_k}$$

- $D = 0$이고 모든 MOSFET 포화·바이어스·루프 안정성 검사를 통과한 경우에만 **`목표 충족(eligible)`** 으로 판정합니다.
- 모든 필수 사양을 만족한 뒤에는 선호 유틸리티 $U$와 최소 마진 $M = \min_{k \in H} m_k$ 순으로 순위를 결정합니다.

### 3.2 강화학습 모델 — Local-Support Finite-Horizon Fitted Q
탐색 경로(구조당 160개 독립 궤적 × 3스텝 = 640개 상태)로부터 상태 전이 $(s, a, r, s')$를 수집해 **유한 지평선($H=3$) Fitted Q Iteration**을 수행합니다.

- **상태 표현 $s$**: 정규화된 8차원 소자 치수 벡터, 각 사양의 압축 마진 $\tanh(m_k)$, 현재 경로의 최고 잠재치 $\text{best}$, 활성 사양 마스크.
- **2단계 잠재함수(Potential) 및 보상 설계**:
  - **Feasibility 단계 ($D > 0$)**: $\Phi(s) = -\ln(1 + D)$로 두고, 최고 기록 갱신 보상과 더불어 부분 회복 및 퇴보에서도 학습할 수 있는 진행 보상(progress shaping)을 결합합니다.
    $$r = (\text{best}' - \text{best}) - c + \alpha_{\text{prog}}\big[(\Phi' - \Phi) - (\text{best}' - \text{best})\big]$$
  - **Preference 단계 ($D = 0$)**: $\Phi(s) = U$로 전환해 필수 사양을 유지하면서 전력·면적·이득 등 선호 목표를 개선합니다.
- **국소 지지(Local-Support) 비모수 Bellman 회귀**:
  - 신경망 외삽으로 인한 잘못된 과신(overestimation)을 막기 위해, 질의 상태 $s$로부터 유클리드 거리 $d \le 2.5$ 이내에 **서로 다른 독립 경로가 최소 2개 이상 존재할 때만** 행동 가치를 예측합니다.
  - 상위 10개 최근접 이웃에 역거리 제곱 가중치 $w_i = \frac{1}{0.04 + d_i^2}$를 부여해 가중 평균 $\mu_Q$와 표준편차 $\sigma_Q$를 계산하고, 리스크 보수 하한(LCB)으로 Bellman 타깃을 갱신합니다($\gamma = 0.4,\ \beta = 0.7$).
    $$\hat{Q}(s, a) = \mu_Q - \beta\,\sigma_Q$$

### 3.3 확률추론 모델 — Bayesian Ridge Posterior & 불확실성 기반 재순위화
강화학습이 국소 전이 경로에서 "어느 방향의 치수 변경이 유리한가"를 학습한다면, 확률추론 모델은 전체 측정 데이터를 바탕으로 각 후보 지점의 **사양별 마진 분포와 예측 불확실성**을 정량화합니다.

- **스케일 압축 회귀**: GHz 단위 지표와 kHz 단위 지표가 손실을 지배하지 않도록 측정 마진에 $Y = \operatorname{arcsinh}(M)$ 변환을 적용하고, 선형·이차 특징 행렬 $\Phi(X)$ 위에서 정규화된 Bayesian Ridge 사후 분포를 닫힌 형태로 계산합니다.
  $$\Sigma = (\Phi^\top \Phi + \Lambda)^{-1}, \qquad \hat{W} = \Sigma \Phi^\top Y$$
- **부모 앵커링 및 보수적 손실 예측**:
  - 후보 자식 상태 $x'$의 예측값에 실제 측정된 부모 상태 $x_p$의 잔차를 $0.8$ 비율로 앵커링하여 국소 정확도를 높입니다.
  - 사후 예측 분산 $\sigma_{\text{post}}(x') = \sqrt{\phi(x')^\top \Sigma \phi(x')}$에 잔차 표준편차 $\hat{s}$를 곱해 리스크 계수만큼 차감한 뒤 $\sinh(\cdot)$ 역변환으로 보수적 예상 제약 손실 $L(x')$을 산출합니다.

### 3.4 강화학습 + 확률추론 결합 의사결정
각 부모 상태에서 미방문 후보 행동 $a$에 대해 Fitted Q의 정규화 이점(advantage)과 Bayesian Posterior의 정규화 예상 손실을 결합해 최종 행동 우선순위 $\text{Merit}(a)$를 계산합니다.

$$\text{Merit}(a) = \frac{\hat{Q}(a) - \bar{Q}}{0.08 + \operatorname{ptp}(\hat{Q})} - 1.25 \cdot \frac{L(a) - \bar{L}}{0.08 + \operatorname{ptp}(L)}$$

> **일반 탐색 모드(`TPE + Fitted Q`)**에서는 위 결합 정책에 더해 Optuna 다변량 **TPE(Tree-structured Parzen Estimator)**와 정체 시 재시작 전략을 함께 운용할 수 있습니다.

---

## 4. 지원 회로 구조 및 측정 지표

### 지원 Op-Amp 토폴로지 (4종)
| 코드 | 구조명 | 특징 |
| :---: | :--- | :--- |
| **`P2`** | PMOS Input 2-Stage Miller Op-Amp | PMOS 차동 입력단 + 공통 소스 출력단 + $R_z$-$C_c$ Nulling Miller 보상 |
| **`N2`** | NMOS Input 2-Stage Miller Op-Amp | NMOS 차동 입력단 + 공통 소스 출력단 + $R_z$-$C_c$ Nulling Miller 보상 |
| **`FC`** | Folded Cascode Op-Amp | PMOS 입력 + Folded Cascode 단일 고이득단 (넓은 입력 공통모드·높은 출력 임피던스) |
| **`TC`** | Telescopic Cascode Op-Amp | NMOS 입력 + Telescopic Cascode 단일단 (저전력·고속 주파수 특성) |

### 지원 사양 지표 (19종)
| 분류 | 지원 지표 |
| :--- | :--- |
| **Gain & Stability** | Open-Loop Gain (`dB`), Unity-Gain Frequency (`MHz`), Cutoff Frequency (`kHz`), Phase Margin (`°`), Gain Margin (`dB`) |
| **Transient** | Slew Rate + (`V/µs`), Slew Rate − (`V/µs`), Settling Time (`ns`), Overshoot (`%`) |
| **Power & Range** | Quiescent Power (`mW`), Quiescent Current (`µA`), MOS Area (`µm²`), Input Offset `Vos` (`mV`), `ICMR` (`V`), `OCMR` (`V`) |
| **Noise & Rejection** | Input-Referred Noise (`µV rms`), `CMRR` (`dB`), `PSRR+` (`dB`), `PSRR−` (`dB`) |

---

## 5. 프로그램 사용 방법

1. **설계 조건 설정 (`설계 조건` 탭)**
   - 19개 사양 중 필요한 항목에 `최소`, `최대`, `범위`, `구간 포함`, `선호(가중치 1~5)` 또는 `무관`을 지정합니다.
   - 탐색할 회로 구조(`P2 · N2 · FC · TC`)와 시험 환경(`Process`, `Temperature`, `VDD`, `CL`, `VCM`, `RL` 등 다중 PVT 쉼표 입력 지원)을 설정합니다.
   - 우측 상단에서 **`Spectre`**(실제 Cadence 시뮬레이션) 또는 **`Synthetic`**(로컬 합성 알고리즘 시험)을 선택하고, `Ctrl+S` / `Ctrl+O`로 설정 JSON을 저장·불러오기 할 수 있습니다.
2. **실시간 탐색 모니터링 (`학습 진행` 탭)**
   - **탐색 시작**을 누르면 확인 창을 거쳐 구조별 후보 분포가 실시간으로 표시됩니다.
   - 마우스 휠 확대·축소, 드래그 이동, `f` 키 전체 맞춤을 지원하며, 각 점을 클릭해 개별 후보의 사양별 통과/미달 여유와 동작 검사 실패 원인을 즉시 확인할 수 있습니다.
   - 탐색 중 **중지 요청**으로 일시 중지·재개가 가능합니다.
3. **결과 분석 및 원본 검증 (`결과 분석` 탭)**
   - **목표 비교**: 목표값·실측값·여유(Margin) 및 동작 검사 결과를 한눈에 비교합니다.
   - **결과 보고서**: 구조별 학습 통계, 전체 MOSFET 치수(`W / L / m`) 표, 코너별 측정표를 확인하고 `CSV · TXT · HTML`로 내보낼 수 있습니다.
   - **ViVA 파형 / 회로도**: 해시 검증된 Cadence ViVA 4K 파형 6종과 Virtuoso 5K 회로도를 무손실 확대(`휠 · 100% · F11 전체화면`) 및 원본 `PNG` 저장으로 검토할 수 있습니다.
   - **PVT · Monte Carlo**: 선정 후보에 대해 20코너 PVT 및 30표본 mismatch Monte Carlo 추가 검증을 수행할 수 있습니다.

---

## 6. 실측 검증 결과 예시 (시연 영상 기록)

- **목표 사양**: `Open-Loop Gain ≥ 60 dB`, `Cutoff Frequency ≥ 10 kHz`, `Phase Margin ≥ 60°`
- **시험 조건**: `TT · 25 °C · VDD 3.3 V · CL 5 pF · VCM 1.2 V` · Spectre 12회 기동 (구조당 `train 640점 + rollout + 정밀 STB/Transient`)

| 후보 ID | 구조 | 판정 | Open-Loop Gain | Cutoff BW | Phase Margin | UGF | Slew Rate (+ / −) | Power |
| :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`P2-0000`** | PMOS 2-Stage | **목표 충족** | `72.76 dB` | `17.99 kHz` | `72.82°` | `65.25 MHz` | `32.14 / 62.59 V/µs` | `1.233 mW` |
| **`N2-0000`** | NMOS 2-Stage | **목표 충족** | `73.60 dB` | `13.22 kHz` | `64.75°` | `46.52 MHz` | `50.63 / 24.69 V/µs` | `1.077 mW` |
| **`FC-0000`** | Folded Cascode | **목표 충족** | `61.99 dB` | `13.08 kHz` | `88.42°` | `16.49 MHz` | `11.20 / 11.16 V/µs` | `0.901 mW` |

> **보안 및 라이선스 안내**: 대학 라이선스 및 보안 정책 준수를 위해 학교 Cadence 서버 연결 스크립트, 상용 PDK 모델 파일, 계정 정보 및 원시 시뮬레이션 로그는 공개 저장소에 포함하지 않았습니다.
