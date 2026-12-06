# 시스템 보안 자동화 | KISA 기준 OS·DB 점검

Rocky Linux와 관계형 데이터베이스의 보안 설정을 기준 항목별로 점검하고, 결과 수집부터 대시보드·엑셀 보고, 지원 항목의 조치와 이력 관리까지 연결한 팀 프로젝트입니다. [팀 원본 저장소](https://github.com/keemnayoung/kisa-security-project)

## 프로젝트 개요

여러 자산의 점검 결과를 같은 기준으로 비교할 수 있도록, OS·DB 점검 스크립트의 출력을 JSON으로 표준화했습니다. 중앙 콘솔에서 자산 등록, 개별·통합 점검, 상세 근거 조회, 예외 처리, 보고서 생성을 이어서 수행합니다. 점검 항목은 2026년 KISA 주요정보통신기반시설 기술적 취약점 분석·평가 가이드의 UNIX 및 DB 범위를 참고했습니다.

## 시스템 구성

```mermaid
flowchart LR
  U["운영자 / React·TypeScript"] --> A["FastAPI / 자산·점검·보고 API"]
  A --> M["MySQL / 자산·점검·예외·조치 이력"]
  A --> J["내부 Job API / SQLite 작업 큐"]
  J --> W["워커 / run.sh"]
  W --> C["Ubuntu 컨트롤 노드 / Ansible"]
  C -->|"인벤토리 / SSH"| T["Rocky Linux 대상 노드 / MySQL·PostgreSQL"]
  T -->|"JSON 점검 결과와 근거"| C
  C -->|"파싱·이력 저장"| M
  A --> X["엑셀 보고서"]
```

## 인프라와 운영 흐름

| 계층 | 구성 |
| --- | --- |
| 관제·관리 | React·TypeScript 화면에서 자산 및 상태를 조회하고, FastAPI가 인증·자산·점검·조치·예외·보고 요청을 처리합니다. |
| 실행 제어 | 내부 Job API가 작업을 큐에 넣고 워커가 실행합니다. Ubuntu 컨트롤 노드에서 Ansible 인벤토리를 동기화하고 대상 노드를 지정해 작업을 실행합니다. |
| 점검 대상 | 발표자료의 실습 환경은 Rocky Linux 9.7·10.1과 MySQL 8.0·PostgreSQL 16 계열입니다. 점검은 서버 설정과 DB 보안 설정을 다룹니다. |
| 중앙 저장 | MySQL에 자산, 기준 항목, 점검·조치 이력과 예외를 보관합니다. 대시보드와 엑셀 보고서는 수집된 점검 결과와 근거를 사용합니다. |
| 운영 보안 | 관리자·뷰어 역할을 구분하고, 자산 자격증명은 암호화 저장하도록 구성했습니다. 호스트 연결 정보와 자격증명은 운영 환경에서 별도 관리합니다. |

## 점검과 조치 범위

- **점검** · 자산별·통합 OS/DB 점검, JSON 결과 수집, 항목별 근거 조회
- **조치** · 지원되는 OS 항목의 선택 조치와 이력 추적. DB 조치는 엔진과 환경을 고려한 수동 가이드를 중심으로 운영합니다.
- **보고** · 전체·자산별 보안 현황, 점검 이력, 기간과 사유를 갖는 예외, 엑셀 내보내기

## 저장소 구성과 초기 확인

- [상세 아키텍처](ARCHITECTURE.md) 및 [API 명세](API_SPEC.md)
- [backend](backend) · FastAPI, DB 모델, 결과 파이프라인과 보고서
- [frontend](frontend) · React·TypeScript 대시보드
- [ansible](ansible), [scripts](scripts), [run.sh](run.sh) · 대상 인벤토리, 점검·조치 작업과 실행 진입점

실행 전 검증용 중앙 MySQL, 대상 인벤토리와 SSH 접근을 준비합니다. 이 구조는 다수 자산 운영을 전제로 설계했고, 발표자료는 시연 환경을 기준으로 작성되었습니다. 조치 승인과 롤백은 발표자료에 후속 개선 항목으로 기록되어 있습니다.

## 실행 진입점

백엔드 의존성은 [requirements.txt](requirements.txt), 프런트엔드 의존성은 [package.json](frontend/package.json)을 확인합니다. 검증용 자산의 인벤토리와 중앙 DB 연결을 설정한 뒤, [run.sh](run.sh)의 `scan` 및 `scan-db`로 각각 OS와 DB 점검을 실행합니다. 웹 화면과 내부 작업 처리 구조는 [상세 아키텍처](ARCHITECTURE.md)를 참고합니다.
