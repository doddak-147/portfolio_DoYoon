# 이도윤 포트폴리오

계명대학교 컴퓨터공학과 이도윤의 공개 프로젝트와 기술 경험을 정리한 정적 웹사이트입니다.

[포트폴리오 GitHub Pages](https://doddak-147.github.io/portfolio_DoYoon/)

## 프로젝트

| 프로젝트 | 구현 및 기여 | 확인 자료 |
| --- | --- | --- |
| NetScope | Go 기반 Windows·Linux 진단, 장애·복구 근거 비교, 오프라인 측정과 여러 관측 지점 비교 | [포트폴리오 소개](https://doddak-147.github.io/portfolio_DoYoon/#netscope) · [장애·복구 영상](https://doddak-147.github.io/portfolio_DoYoon/assets/netscope-demo.mp4) · [관측 비교 영상](https://doddak-147.github.io/portfolio_DoYoon/assets/netscope-observation-demo.mp4) |
| LabShelf | 대학 실습 장비 예약·대기열·인수·반납, PostgreSQL 동시 예약 제어, 운영 상태 점검 | [공개 데모](https://service-contest-2026-api.duckdns.org/labshelf/) · [24초 시연 영상](https://service-contest-2026-api.duckdns.org/labshelf/labshelf-waitlist-demo.mp4) · [자동 검증 결과](https://github.com/doddak-147/labshelf/actions/runs/47523634222) · [저장소](https://github.com/doddak-147/labshelf) |
| BatchWatch | 수집 장애 감지와 복구 검증, Ubuntu 5분 점검, Contestly 연동과 7일 운영 리포트 | [장애·복구 데모](https://batchwatch-doyoon.dle7908.chatgpt.site/) · [운영 리포트](https://batchwatch-doyoon.dle7908.chatgpt.site/#report) · [저장소](https://github.com/doddak-147/batchwatch) |
| Contestly | 세 출처의 공모전 수집·중복 검토, 지원 준비 보드, HTTPS 운영, 백업 복원과 BatchWatch 관찰 모드 연동 | [서비스](https://service-contest-2026-api.duckdns.org/) · [검증 기록](https://github.com/doddak-147/contest-project/blob/main/docs/verification.md) · [저장소](https://github.com/doddak-147/contest-project) |
| HomeFit | 시·군·구 156곳의 가격 순위와 12개월 비교, 서울 생활맞춤 추천과 지하철 통근 필터 | [공개 데모](https://doddak-147.github.io/homefit_contest/) · [저장소](https://github.com/doddak-147/homefit_contest) |
| 리스크 렌즈 | 차입투자 현금흐름과 충격 시나리오 비교, Flutter Android 실기기 검증 | [공개 시연 영상](https://github.com/doddak-147/service_contest/blob/main/output/video/%EB%A6%AC%EC%8A%A4%ED%81%AC%EB%A0%8C%EC%A6%88_%EA%B3%B5%EA%B0%9C%EC%9A%A9_%EC%8B%9C%EC%97%B0.mp4) · [QA 기록](https://github.com/doddak-147/service_contest/blob/main/docs/QA_REVIEW.md) · [저장소](https://github.com/doddak-147/service_contest) |
| InnoByte | 팀 필기 앱에서 PDF 기반 LLM 퀴즈 연동, 풀이 및 오답 노트 구현 | [퀴즈 구현 PR](https://github.com/JUCHA-Parking/Innobyte_Front/pull/23) · [화면 개선 PR](https://github.com/JUCHA-Parking/Innobyte_Front/pull/39) · [팀 저장소](https://github.com/JUCHA-Parking/Innobyte_Front) |

## 로컬 실행

~~~bash
npm run dev
~~~

브라우저에서 [127.0.0.1:4173](http://127.0.0.1:4173)을 엽니다. 반응형 레이아웃과 라이트·다크 테마를 지원합니다.

## 빌드와 GitHub Pages

~~~bash
npm run build
~~~

루트에서 HTML·CSS·JavaScript를 편집하고, 빌드로 dist 사본을 갱신합니다. GitHub Pages는 main 브랜치의 루트(/)를 게시합니다. 저장소의 Settings → Pages에서 Deploy from a branch가 선택되어 있으며, .nojekyll을 통해 정적 파일을 그대로 제공하는 구성입니다.
