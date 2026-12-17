<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ic-dark.svg">
  <img src="./assets/ic-light.svg" alt="Euiyeon Kim · Analog, Mixed-Signal &amp; Memory IC Design" width="100%">
</picture>

## About Me

**김의연** · 동국대학교 반도체과학전공<br>
Semiconductor Science Major, Dongguk University

CMOS 이미지 센서와 메모리 회로를 설계합니다. 요즘은 8T SRAM에 가중치를 저장하고 회로 안에서 직접 갱신하는 온칩 학습을 연구하고 있습니다.

[회로설계 포트폴리오](https://github.com/xkzl0911-hash/circuit-design-portfolio) &nbsp;·&nbsp; [개인 프로젝트](#개인-프로젝트) &nbsp;·&nbsp; [학부 과제](#학부-과제)

## 개인 프로젝트

**01 &nbsp; [SRAM 기반 인공신경망(진행중)](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIM/8T%20SRAM%20On-Chip%20Learning.pdf)** &nbsp; [설계 보고서 PDF](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIM/8T%20SRAM%20On-Chip%20Learning.pdf) · [기획서 PDF](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIM/SRAM-CIM%20Accelerator%20Proposal.pdf)

8T SRAM에서 읽은 가중치로 연산하고, 갱신한 값을 같은 메모리에 다시 저장합니다. Spectre 시뮬레이션에서 104회에 걸쳐 계산값, 레지스터 값, SRAM 저장값을 정수 기준 모델과 대조했습니다.

**02 &nbsp; [Optuna 기반 OP-Amp 스펙 최적화](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/projects/opamp-optimization/results/Optuna%20Op-Amp%20Optimization.pdf)** &nbsp; [PDF](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/projects/opamp-optimization/results/Optuna%20Op-Amp%20Optimization.pdf) · [Python 코드](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/projects/opamp-optimization/README.md)

Optuna의 TPE로 2단 OP-Amp의 MOS 폭과 보상 소자 값을 탐색했습니다. LTspice에서 이득, 위상여유, 대역폭과 소비전력을 측정해 후보를 비교했습니다.

## 학부 과제

| 과목 | 과제명 (PDF) | 설계 내용 |
| :--- | :--- | :--- |
| 시스템반도체설계 | [CMOS Image Sensor Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIS/CMOS%20Image%20Sensor%20Design.pdf) | 4×4·8×8 CIS, Pipeline·Single-Slope ADC, PMIC·PLL·SRAM |
| 메모리 | [6T and 7T SRAM Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Memory/6T%20and%207T%20SRAM%20Design.pdf) | SRAM 셀·주변회로 설계와 전력·지연·면적 비교 |
| 메모리 | [1K DRAM Architecture](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Memory/1K%20DRAM%20Architecture.pdf) | 1024bit DRAM의 8×8·8×4 셀 배열 구성 비교 |
| 아날로그회로 | [Single-Stage Amplifier Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Analog/Single-Stage%20Amplifier%20Design.pdf) | MOS 소신호 해석과 단일단 증폭기 설계 |
| 아날로그회로 | [Multistage and Differential Amplifier Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Analog/Multistage%20and%20Differential%20Amplifier%20Design.pdf) | 다단 증폭기와 차동 증폭기의 바이어스·이득·입출력 범위 분석 |
| 아날로그회로 | [Two-Stage Op-Amp Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Analog/Two-Stage%20Op-Amp%20Design.pdf) | 주파수 보상과 반전 증폭기·저역통과필터 응용 |
| 디지털회로 | [Advanced FSM Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Digital/Advanced%20FSM%20Design.pdf) | 현재·과거 상태를 기억하는 FSM과 Basys3 보드 구현 |
| 디지털회로 | [CMOS Logic Design Comparison](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Digital/CMOS%20Logic%20Design%20Comparison.pdf) | LBD·FCD·PLD 방식의 논리회로와 전력·지연·면적 비교 |
| 디지털회로 | [FSM Chip Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Digital/FSM%20Chip%20Design.pdf) | 입력 처리·상태 메모리·출력 회로·I/O 패드를 포함한 칩 설계 |
| 전자회로 | [Network Transfer Function Analysis](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Electronic/Network%20Transfer%20Function%20Analysis.pdf) | KVL·KCL과 임피던스를 이용한 전달함수 유도 및 Cadence 검증 |
| 전자회로 | [RLC Circuit Analysis](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Electronic/RLC%20Circuit%20Analysis.pdf) | 라플라스 변환·테브난·노턴 정리를 이용한 RLC 회로 해석 |
| 전자회로 | [Op-Amp and Low-Pass Filter Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Electronic/Op-Amp%20and%20Low-Pass%20Filter%20Design.pdf) | 보드선도 분석, OP-Amp 응용 회로와 저역통과필터 설계 |

## Tools & Languages

<img src="./assets/cadence-virtuoso.svg" height="28" alt="Cadence Virtuoso"> <img src="./assets/spectre.svg" height="28" alt="Spectre"> <img src="./assets/ltspice.svg" height="28" alt="LTspice"> <img src="./assets/python.svg" height="28" alt="Python"> <img src="./assets/verilog.svg" height="28" alt="Verilog">
