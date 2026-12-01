# 2026 METAmobility 자율주행 자동차 경진대회

**자이카 카메라·초음파 인식 및 실차 시험 · 장려상**

| 구분 | 대회 정보 |
| --- | --- |
| 일시·장소 | 2026년 11월 5~6일 · 전북 부안 모항해나루가족호텔 |
| 주최 | 과학기술정보통신부, 정보통신기획평가원(IITP), 전북대학교, 국립군산대학교 |
| 공동 주관 | 전북대학교·국립군산대학교·국립순천대학교·전남대학교·조선대학교 SW중심대학사업단 |
| 수상 | 전북대학교 드라이브쓰루 팀 · 장려상(호남권 소프트웨어중심대학협의회장상) |

[공식 대회 안내](https://sojoong.kr/notice/notice-board/?mod=document&uid=1048) · [현장 포스터](assets/event.jpg) · [상장](assets/award-certificate.pdf)

자이카에 카메라와 초음파 센서를 사용해 기본 주행 3회와 AI 주행 2회로 구성된 트랙을 준비했습니다. 현장에서는 주행 파일을 유지하고 인식 모듈을 수정하며 신호등 출발, 차선 추종, 라바콘 통과, AR 표지 인식을 시험했습니다.

- 출발 신호는 세 원 중 오른쪽 등이 밝아지는 순간입니다. 카메라 노출과 허프 원 검출 반지름을 조정하고, 출발한 뒤에도 차량이 계속 주행하도록 신호 처리 방식을 점검했습니다.
- 첫 회차 S자 구간에서 속도가 빠르면 AR 표지를 놓쳤습니다. 팀에서 주행 시간을 줄이기 위해 속도를 높이자는 의견이 나왔고, 저는 직선에서는 속도를 유지하면서 표지를 읽는 구간에서만 감속하자고 제안했습니다. 해당 구간의 속도 명령을 12로 낮추고, 마지막 표지를 지난 뒤 급우회전에서 차선을 다시 잡는 문제를 추적했습니다.
- AI 주행에서는 노란 횡단보도 주변의 장애물을 기준으로 오른쪽 회피, 직진, 차선 복귀 순서를 설계했습니다. 현장 시험에서 드러난 차선 이탈과 장애물 회피 후 차선 재인식이 주요 개선 과제였습니다.

## 현장 개발 · 조명 환경에 맞춘 신호등 인식 개선

**천장 조명과 출발 신호등을 구분하도록 카메라 노출과 인식 코드를 조정했습니다.** 밝은 실내 조명도 원형으로 검출될 수 있어, 현장에서 카메라 노출과 허프 원 검출 반지름을 조정하며 신호등의 세 원을 인식하는 조건을 점검했습니다. 오른쪽 초록 신호를 출발 신호로 판단하고, 출발 후에는 신호가 화면에서 사라져도 주행을 이어가도록 처리 방식을 개선했습니다.

실차 카메라 화면과 검출 결과를 보면서 코드를 수정하고 트랙에서 다시 시험했습니다. 아래 인식 화면에는 신호등 세 원과 `GREEN` 판정이 표시되어 있습니다.

| | |
| --- | --- |
| <a href="assets/development-setup.jpg"><img src="assets/thumbnails/development-setup-74f2a6.jpg" alt="트랙 옆 노트북과 개발 환경" width="260" height="173"></a> | <a href="assets/vehicle-code-test.jpg"><img src="assets/thumbnails/vehicle-code-test-adf070.jpg" alt="자이카를 연결하고 현장에서 인식 코드를 수정하는 환경" width="260" height="173"></a> |
| <a href="assets/traffic-light-detection.jpg"><img src="assets/thumbnails/traffic-light-detection-331c5d.jpg" alt="천장 조명이 있는 실내에서 신호등 세 원을 검출하고 GREEN을 표시한 화면" width="260" height="173"></a> |  |

## E²FESTA E²SODE 1등

**2026 공학페스티벌 E²FESTA · E²SODE · 1등 · 2026.11.20 수상자 발표**

**「자율주행대회 처음 나간 공대생 브이로그」가 E²SODE 1등으로 선정되었습니다.** 자율주행 경진대회에 처음 참가한 공대생의 경험을 현장 브이로그로 담았습니다. 자이카가 트랙을 달리는 장면과 노트북으로 코드를 수정하며 주행을 준비하는 모습을 영상으로 기록했습니다.

<a href="assets/e2sode-first-place-announcement.jpg"><img src="assets/e2sode-first-place-announcement.jpg" alt="2026 E²FESTA E²SODE 수상자 발표 · 자율주행대회 처음 나간 공대생 브이로그 1등" width="94" height="173"></a>

수상자 발표 이미지를 누르면 크게 볼 수 있습니다.

## 대회 영상 · 57초 현장 브이로그

영상에서 뽑은 대표 장면입니다. 사진을 누르면 원본 영상을 열 수 있습니다.

| | |
| --- | --- |
| <a href="https://raw.githubusercontent.com/zxvxh/zxvxh/main/projects/METAmobility_자율주행_자동차_경진대회/assets/competition-vlog.mp4"><img src="assets/thumbnails/vlog-preview-1-5f701f.jpg" alt="라바콘 사이를 주행하는 자이카 · 영상 13초" width="260" height="173"></a> | <a href="https://raw.githubusercontent.com/zxvxh/zxvxh/main/projects/METAmobility_자율주행_자동차_경진대회/assets/competition-vlog.mp4"><img src="assets/thumbnails/vlog-preview-2-57eee2.jpg" alt="노트북으로 코드를 수정하는 현장 · 영상 23초" width="260" height="173"></a> |
| <a href="https://raw.githubusercontent.com/zxvxh/zxvxh/main/projects/METAmobility_자율주행_자동차_경진대회/assets/competition-vlog.mp4"><img src="assets/thumbnails/vlog-preview-3-b2d9b3.jpg" alt="트랙 위에서 주행 중인 자이카 · 영상 43초" width="260" height="173"></a> |  |

[전체 영상 보기](https://raw.githubusercontent.com/zxvxh/zxvxh/main/projects/METAmobility_자율주행_자동차_경진대회/assets/competition-vlog.mp4) · [영상 파일 다운로드](assets/competition-vlog.mp4?raw=true)

## 수상 및 현장 사진

**장려상 · 전북대학교 드라이브쓰루 팀 · 2026년 11월 6일**

<a href="assets/award-certificate.pdf"><img src="assets/award-certificate.jpg" alt="2026 METAmobility 자율주행 자동차 경진대회 장려상 상장" width="260"></a>

[장려상 상장 PDF 보기](assets/award-certificate.pdf)

| 상장 실물 | 상장 표지 |
| --- | --- |
| <a href="assets/award-campus-open.jpg"><img src="assets/award-campus-open.jpg" alt="교내에서 촬영한 METAmobility 장려상 상장 실물" width="260"></a> | <a href="assets/award-campus-cover.jpg"><img src="assets/award-campus-cover.jpg" alt="전북대학교 SW중심대학사업단 상장 표지" width="260"></a> |

| | |
| --- | --- |
| <a href="assets/award.jpg"><img src="assets/thumbnails/award-c148c7.jpg" alt="장려상 수상 사진" width="260" height="173"></a> | <a href="assets/event.jpg"><img src="assets/thumbnails/event-93e460.jpg" alt="대회 현장 안내" width="260" height="173"></a> |

[전체 포트폴리오](../../README.md)
