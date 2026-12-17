<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/chip-dark.svg">
  <img src="./assets/chip-light.svg" alt="Euiyeon Kim · 3D 칩의 입출력 핀과 내부 회로를 따라 흐르는 신호" width="100%">
</picture>

**김의연** · Semiconductor Science Major, Dongguk University &nbsp;·&nbsp; [회로설계 포트폴리오](https://github.com/xkzl0911-hash/circuit-design-portfolio)

## 개인 프로젝트

**[SRAM 기반 인공신경망(진행중)](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIM/8T%20SRAM%20On-Chip%20Learning.pdf)** &nbsp; [기획서 PDF](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIM/SRAM-CIM%20Accelerator%20Proposal.pdf)

8T SRAM에 갱신한 가중치를 저장하고 다음 입력에서 다시 읽는 회로를 설계했습니다. Spectre에서 104번의 갱신을 추적한 결과, 연산 출력과 레지스터·SRAM 저장값이 매번 기준 모델과 일치했습니다.

**[Optuna 기반 OP-Amp 스펙 최적화](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/projects/opamp-optimization/results/Optuna%20Op-Amp%20Optimization.pdf)** &nbsp; [Python 코드](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/projects/opamp-optimization/README.md)

Optuna로 2단 OP-Amp의 트랜지스터 폭과 보상 소자 값을 정하고 LTspice로 성능을 비교했습니다. 100회 탐색에서 가장 좋은 후보의 이득은 78.6 dB, 위상여유는 73.1°였습니다. 대역폭과 MOS 포화 여유는 목표에 미치지 못했습니다.

## 학부 과제

| 과목 | 과제명 (PDF) | 설계 내용 |
| :--- | :--- | :--- |
| System Semiconductor Design and Lab. | [CMOS Image Sensor Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/CIS/CMOS%20Image%20Sensor%20Design.pdf) | 4×4·8×8 CIS, Pipeline·Single-Slope ADC, PMIC·PLL·SRAM |
| Memory Circuit Design and Lab. | [6T and 7T SRAM Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Memory/6T%20and%207T%20SRAM%20Design.pdf) | SRAM 셀·주변회로 설계와 전력·지연·면적 비교 |
| Memory Circuit Design and Lab. | [1K DRAM Architecture](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Memory/1K%20DRAM%20Architecture.pdf) | 1024bit DRAM의 8×8·8×4 셀 배열 구성 비교 |
| Design of Analog Circuits and Lab. | [Single-Stage Amplifier Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Analog/Single-Stage%20Amplifier%20Design.pdf) | MOS 소신호 해석과 단일단 증폭기 설계 |
| Design of Analog Circuits and Lab. | [Multistage and Differential Amplifier Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Analog/Multistage%20and%20Differential%20Amplifier%20Design.pdf) | 다단 증폭기와 차동 증폭기의 바이어스·이득·입출력 범위 분석 |
| Design of Analog Circuits and Lab. | [Two-Stage Op-Amp Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Analog/Two-Stage%20Op-Amp%20Design.pdf) | 주파수 보상과 반전 증폭기·저역통과필터 응용 |
| Design of Digital Circuits and Lab. | [Advanced FSM Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Digital/Advanced%20FSM%20Design.pdf) | 현재·과거 상태를 기억하는 FSM과 Basys3 보드 구현 |
| Design of Digital Circuits and Lab. | [CMOS Logic Design Comparison](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Digital/CMOS%20Logic%20Design%20Comparison.pdf) | LBD·FCD·PLD 방식의 논리회로와 전력·지연·면적 비교 |
| Design of Digital Circuits and Lab. | [FSM Chip Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Digital/FSM%20Chip%20Design.pdf) | 입력 처리·상태 메모리·출력 회로·I/O 패드를 포함한 칩 설계 |
| Electronic Circuit Design and Lab. | [Network Transfer Function Analysis](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Electronic/Network%20Transfer%20Function%20Analysis.pdf) | KVL·KCL과 임피던스를 이용한 전달함수 유도 및 Cadence 검증 |
| Electronic Circuit Design and Lab. | [RLC Circuit Analysis](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Electronic/RLC%20Circuit%20Analysis.pdf) | 라플라스 변환·테브난·노턴 정리를 이용한 RLC 회로 해석 |
| Electronic Circuit Design and Lab. | [Op-Amp and Low-Pass Filter Design](https://github.com/xkzl0911-hash/circuit-design-portfolio/blob/main/reports/Electronic/Op-Amp%20and%20Low-Pass%20Filter%20Design.pdf) | 보드선도 분석, OP-Amp 응용 회로와 저역통과필터 설계 |
