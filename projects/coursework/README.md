# 전공 수업 프로젝트

## 전기회로기초설계 · 2025년 2학기

### 1. 저항 네 개로 10 V 신호를 2~4 V로 낮추기

**과제**　진폭 10 V의 정현파를 입력했을 때 저항 R3 양단의 전압은 2~4 V, R3에서 소모되는 평균전력은 1~100 mW가 되도록 저항값을 정하는 실험입니다.

**설계와 측정**　직렬 저항 두 개는 각각 1 kΩ, 병렬 저항 두 개는 각각 2 kΩ으로 정했습니다. 전압 분배식과 PSpice에서 예상한 R3 전압은 입력의 1/3인 3.333 V였습니다. 같은 회로를 브레드보드에 구성하고 R3 단자에 프로브를 직접 연결해 파형을 측정했습니다.

**결과**　100 kHz에서 R3 전압의 진폭은 **약 3.33 V**였습니다. 측정 전압을 실효값으로 환산해 계산한 평균전력은 **약 2.78 mW**로, 전압과 전력 모두 요구 범위에 들었습니다.

| 회로도 | 오실로스코프 측정 파형 |
| --- | --- |
| [![PSpice 회로도](../circuit-design-lab/images/divider-schematic.png)](../circuit-design-lab/images/divider-schematic.png) | [![입력 전압과 R3 양단 전압](../circuit-design-lab/images/divider-waveform.png)](../circuit-design-lab/images/divider-waveform.png) |

### 2. 트랜지스터로 10 mV 신호를 100배 이상 키우기

**과제**　2N5551 트랜지스터로 50 kHz의 작은 신호를 증폭하는 회로를 만드는 실험입니다. 입력이 10 mV일 때 출력이 1 V 이상이어야 했습니다.

**설계와 수정**　처음에는 컬렉터 저항을 100 Ω으로 정했지만 전압이득이 약 40배에 그쳤습니다. 컬렉터 전류의 변화가 더 큰 출력 전압으로 나타나도록 저항을 470 Ω으로 바꾸고, 트랜지스터가 증폭 영역에서 동작하는지 확인한 뒤 다시 측정했습니다.

**결과**　입력 **10 mV**에서 출력 **1.161 V**를 측정했습니다. 두 전압의 비는 **116.1배**로 목표인 100배를 넘었습니다. 아래 파형은 채널마다 세로 눈금이 다릅니다. 입력은 한 칸에 10 mV, 출력은 한 칸에 1 V입니다.

| 회로도 | 오실로스코프 측정 파형 |
| --- | --- |
| [![2N5551 증폭기 회로도](../circuit-design-lab/images/amplifier-schematic.png)](../circuit-design-lab/images/amplifier-schematic.png) | [![입력 10 mV와 출력 1.161 V 파형](../circuit-design-lab/images/amplifier-waveform.png)](../circuit-design-lab/images/amplifier-waveform.png) |

[브레드보드 구성과 측정값 보기](../circuit-design-lab/README.md)

[포트폴리오 메인으로](../../README.md)
