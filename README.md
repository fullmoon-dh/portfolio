# Du Hyeon Moon | Network Engineer · AX/DX · SRE

> 수십만 대 규모 통신 인프라(OLT/ONU, MSPP/DWDM, 스위치)를 10년간 운용하며,
> 반복 업무를 자동화 도구로 바꿔 전국 지역팀이 쓰게 만든 엔지니어입니다.

## 🔧 Case Studies

사내 운영 환경에서 직접 설계·개발·운영한 프로젝트입니다. (사내 정보는 일반화하여 기술)

| 프로젝트 | 한 줄 요약 | 기술 스택 |
| --- | --- | --- |
| [장비 점검관리 사이트](case-studies/01-inspection-management2.md) | 운영이 종료된 외주 장비관리 시스템을 3개월 만에 사내 개발로 대체해, 전국 운용팀이 수만 식 장비를 한 시스템에서 관리하고 외주 운영비를 없앰 |  **Backend** Node.js 20 · Express 4 · express-session · bcryptjs<br>**DB** PostgreSQL (점검 이력 DB, `pg`) · 원천 DB 읽기 전용 조회<br>**Frontend** Vanilla JS 단일 페이지 · Bootstrap 5 · SVG 차트(직접 구현) · SheetJS(엑셀 내보내기)<br>**Infra** GitLab · 사내 PaaS(선언형 배포 설정) · Kubernetes · Secret Manager |
| [선번장 통합 검색 · 웹 편집 시스템](case-studies/02-line-number-sheet.md) | 팀마다 양식이 다른 선번장 엑셀 파일 수십 개를 하나로 색인해서, 운용팀이 서비스관리번호·국소명만 입력하면 회선 위치를 바로 찾고 웹에서 원본 엑셀까지 고칠 수 있게 했다. | Python, Flask, PostgreSQL, openpyxl, gunicorn, Kubernetes(사내 PaaS) |
| [HubFinder — Post 위치 · 관할지역 지도](case-studies/03-hubfinder.md) | 엑셀 파일 5종과 회선 DB에 흩어져 있던 전국 Post(현장 운용 거점)의 위치·관할 시군구·회선·장비·인원 정보를 지도 한 화면에 모았다. 운용팀은 이제 Post 하나의 규모와 순위를 클릭 한 번으로 확인한다. | **Backend** Node.js 20 · Express 4 · pg(PostgreSQL) · csv-parse · iconv-lite <br>**Frontend** 카카오맵 JavaScript SDK · wellknown(WKT 파싱) · Vanilla JS Data 카카오 로컬 API 지오코딩(Python, 사전 실행) <br>**Infra** GitLab · 사내 PaaS(선언형 배포 설정) · Kubernetes |
| [사내 빅데이터 분석 플랫폼 활용 교육](case-studies/04-data-platform-training.md) | 엑셀 수작업에 의존하던 팀별 운용 현황 · 실적 관리를 사내 빅데이터 분석 플랫폼으로 옮기도록, 팀장부터 전 구성원까지 기초부터 스크립트 활용까지 단계별 실습 교육을 설계 · 운영해 각 팀이 직접 데이터를 뽑아 업무에 바로 반영하게 만들었다. | 사내 빅데이터 분석 플랫폼(Elasticsearch 기반) · 피벗 / Join · GIS 시각화 · Painless 스크립트 |
| [CI/CD 실습 교육 · 강의 자료 공유 보드](case-studies/05-CICD-practice-training.md) | 코드를 다뤄 본 적 없는 운용 구성원이 Git 커밋부터 사내 PaaS 자동 배포, DB 연동, AI 프롬프트로 웹앱 만들기까지 직접 해 보는 단계별 실습 교육을 설계 · 강의하고, 실습 코드를 나눠 주는 자료 보드를 서버 없이 GitHub Pages로 만들어 활용했다. | **교육 내용** Git · Jupyter Notebook · Python Flask · PostgreSQL · 사내 PaaS · Kubernetes<br>**자료 사이트** GitHub Pages · Vanilla JS · GitHub Contents API |

## 🧪 Side Projects

공개 데이터·가상 환경에서 재현한 프로젝트입니다.

| 프로젝트 | 설명 | 상태 |
| --- | --- | --- |
| [Agent K — 메신저 AI 자동답장 에이전트](side-projects/agent-k.md) | 카카오톡·인스타그램 DM 답장을 LLM 에이전트로 자동화하되, 사람처럼 몰아서 읽고, 적당히 기다렸다가, 앞 대화 흐름에 맞게 답하도록 설계했다. 정답 데이터가 없는 답장 품질은 상대의 반응 속도를 점수로 바꿔 측정할 수 있게 만들었다. | 완성 |

## 🛠 Skills

`Python` `Elasticsearch` `PostgreSQL` `Kubernetes` `Streamlit` `BGP/MPLS` `MCP` `LangGraph`

## 🏆 Awards

| 시기 | 내용 | 공로 |
| --- | --- | --- |
| 2026.12 | Special Award (대표이사 수여) | [관리 운영 대장 표준화로 B2B 업무 일원화](case-studies/02-line-number-sheet.md)<br>개인정보 보호 및 인증체계 강화<br>[NW장비 예방점검 환경 구축으로 연간 운영비 절감](case-studies/01-inspection-management2.md) |

## 🎓 Training

AI·데이터 관련 사내 교육 이수 내역입니다.

| 기간 | 과정명 | 주요 내용 | 형태 | 상태 |
| --- | --- | --- | --- | --- |
| 2026.12 | Gemini Enterprise 실무 활용 (4시간) | 생성형 AI 사용 시 보안 유의사항<br>Gemini Enterprise 핵심 기능 (Notebook, Deep Research)<br>Agent 개념 이해 및 실무용 Agent 직접 제작 | 오프라인 | 수료 |
| 2026.05 ~ 2026.12 | AI Academy — 사고 설계형 프롬프트 역량 프로그램 (4과목) | 검색이 아니라 사고 과정을 설계하는 프롬프트 작성법<br>실무 글쓰기 · 설득형 프롬프트와 마케팅 기법 · AI 디자인 | 온라인 | 수강 중 |
| 2026.06 | Smart Work Program — AI 활용 실무 | 생성형 AI 업무 활용 시 지켜야 할 보안 원칙<br>AI 기반 데이터 분석 도구 사례 실습<br>데이터 분석·리포트 생성 자동화 | 오프라인 | 수료 |
| 2025.09 | AI 활용 데이터 분석과 업무 자동화 (Python) | 온라인 기초 과정 후 2박 3일 합숙 심화 과정<br>ChatGPT로 Python 코드 작성·수정 실습<br>합숙 후 개인별 특화 과제 수행 | 오프라인 | 수료 |
| 2024.10 | AI 쓰고 빠른 퇴근하기 Project | 프롬프트 엔지니어링 개념과 방법론<br>생성형 AI 툴 실습 (ChatGPT, Claude, CLOVA X, Napkin AI)<br>ChatGPT로 VBA 매크로를 만들어 반복 업무 자동화 | 오프라인 | 수료 |

## 📫 Contact

- LinkedIn: [https://www.linkedin.com/in/du-hyeon-moon](Https://www.linkedin.com/in/du-hyeon-moon-638b6a40b?utm_source=share_via&utm_content=profile&utm_medium=member_ios)
- Email: enkie0116@gmail.com
