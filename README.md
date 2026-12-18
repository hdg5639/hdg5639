# 한동균 | Java 백엔드 개발자

제가 짠 코드로 가상 머신을 만들 수 있을지 궁금해서 시작했습니다.  
개인 서버에 [**감자박스**](https://github.com/hdg5639/GJ-Cloud)를 만들고, 그 안에 가상 머신 두 대를 띄워 [**감자OJ**](https://github.com/hdg5639/GamjaOJ)를 운영했습니다.

**정보처리기사** 2026.12.18 최종합격  /  **SQLD** 2025.12 취득  
[개발 블로그](https://cod-ing.tistory.com/)  /  [hdg5639@naver.com](mailto:hdg5639@naver.com)

## 개인 프로젝트

### [GamjaBox](https://github.com/hdg5639/GJ-Cloud) | 개인 서버에 만든 클라우드

Proxmox에서 VM을 만들 때마다 반복하던 접속 주소 발급과 접근 권한 설정을 자동화했습니다. Git 저장소를 연결하면 앱을 빌드하고, 배포 후 상태 검사에 실패하면 이전 버전으로 되돌립니다.

- **VM 생성**  템플릿 복제 후 IP 할당과 SSH 접속 가능 여부를 확인하고 Cloudflare Tunnel과 Access를 설정합니다.
- **배포 이력 조회**  전체 이벤트를 읽던 쿼리를 배포별 최신 한 건만 가져오도록 바꿨습니다. 동일한 합성 데이터에서 PostgreSQL 실행 시간이 **228ms에서 1.08ms**로 줄었습니다.

[시스템 구성도](https://github.com/hdg5639/GJ-Cloud/blob/main/docs/images/architecture/request-data.svg) / [배포 이력 조회 코드](https://github.com/hdg5639/GJ-Cloud/blob/main/Backend/Ops/src/main/java/gj/cloud/ops/domain/deployment/repository/DeploymentEventRepository.java)

### [GamjaOJ](https://github.com/hdg5639/GamjaOJ) | 온라인 채점과 알고리즘 학습

한쪽 VM에는 웹, API, DB를 두고 다른 쪽 VM에서는 제출한 코드를 채점했습니다. 풀이 기록과 진단 결과를 바탕으로 다음에 연습할 문제를 추천합니다.

- **채점 환경**  Java 8, C++17, Python 3.12 코드를 Docker에서 격리 실행합니다. 메모리를 측정하지 못한 경우는 사용량 0과 구분합니다.
- **채점 검증**  진단 문제 **64개**에 대해 언어별 정답 프로그램 128개로 고정 테스트 **1,848회**를 실행했습니다.

[채점 코드](https://github.com/hdg5639/GamjaOJ/blob/main/runner/judge.py) / [메모리 측정 테스트](https://github.com/hdg5639/GamjaOJ/blob/main/tests/test_memory_peak.py)

## 팀 프로젝트

| 프로젝트 | 담당한 일 |
| --- | --- |
| [새로고침](https://github.com/codinggadingga/Reload_F5) | 생활폐기물 수거 플랫폼의 회원, 수거, 채팅 서버 개발과 EC2 배포 |
| [멋쟁이사자처럼 출결 관리](https://github.com/dongsubnambuk/likelion_att) | 운영진으로 직접 사용한 출결 서비스의 DB 설계, API 개발과 배포 |
| [Eventory](https://github.com/Likelion-13th-EGSBI/Likelion-13th-EGSBI-BE) | 공공데이터 가공, 행사 검색, 사용자 활동 이력 기반 추천 |

## 기술

- **백엔드**  Java, Spring Boot, Spring Security, JPA
- **데이터**  PostgreSQL, MySQL, Redis
- **인프라**  Proxmox, Docker, Cloudflare, GitHub Actions, Jenkins, Nginx
- **기타**  Next.js, React, Python

## 활동

- **2026.07 ~ 현재** 삼성 청년 SW AI 아카데미(SSAFY)
- **2025.01 ~ 2025.12** 멋쟁이사자처럼 대학 13기 백엔드 운영진
- **2025.04 ~ 2025.05** 코드클럽 찾아가는 SW교육기부단 코딩가딩가팀
- **2024.01 ~ 2024.12** 멋쟁이사자처럼 대학 12기 아기사자

<details>
<summary><strong>수상 7건과 논문 2편 보기</strong></summary>

### 수상

- **2025 지역혁신 인재양성 연합 페스티벌** — AI / DX 산출물 부문 우수상
- **2025 코드 인사이트 챌린지** — PT 부문 우수상
- **2025 캡스톤디자인 작품발표회** — 우수상
- **AIDEA(AI+IDEA) 공모전** — 사랑상
- **한국정보기술학회 2025 하계종합학술대회 대학생논문경진대회** — 은상
- **2024 4차 산업혁명 인재양성 공유 협업 페스티벌** — ICT 솔루션(코딩) 부문 우수상
- **한국정보기술학회 2024 추계종합학술대회** — 우수논문상

### 논문

- **N-그램 및 임베딩 기반 표절 탐지 성능 비교** — 2024 한국정보기술학회 / [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12025335)
- **대학 챗봇 활용의 인식 및 효율성 평가** — 2024 한국정보기술학회 / [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12025346)

</details>
