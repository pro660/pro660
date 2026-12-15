<div align="center">
  <img src="assets/profile/header.png" width="100%" alt="김형석 · Hyeongseok Kim · @pro660" />
  <p>
    <a href="#개인-소개"><img src="assets/profile/about-link.svg" alt="개인 소개로 이동" /></a>
    <a href="#프로젝트-소개"><img src="assets/profile/projects-link.svg" alt="프로젝트 소개로 이동" /></a>
    <a href="mailto:gw904202@gmail.com"><img src="assets/profile/email.svg" alt="김형석에게 이메일 보내기 · gw904202@gmail.com" /></a>
  </p>
</div>

## 개인 소개

**DBA를 준비하는 김형석입니다.**

데이터베이스 성능과 장애 대응, 백업·복구를 공부하고 있습니다. 실습에서는 데이터를 변경하기 전후의 결과를 SQL로 비교했습니다. 백업은 별도 환경에 복원한 뒤 필요한 데이터를 조회할 수 있는지 확인했습니다.

대학 개발 동아리에서는 실습용 API와 DB를 구성하고 매주 세션을 운영했습니다. 제가 확인한 결과와 검증 절차는 다른 사람도 따라 할 수 있도록 문서로 남깁니다.

### 기술 스택과 도구

<table>
  <tr>
    <th scope="row"><img src="assets/profile/stack-database.svg" alt="데이터베이스" /></th>
    <td>
      <img src="assets/profile/postgresql.svg" alt="PostgreSQL" />
      <img src="assets/profile/oracle.svg" alt="Oracle DB" />
      <img src="assets/profile/mysql.svg" alt="MySQL" />
      <img src="assets/profile/mariadb.svg" alt="MariaDB" />
      <br />
      <img src="assets/profile/sql.svg" alt="SQL" />
      <img src="assets/profile/backup-restore.svg" alt="Backup &amp; Restore" />
    </td>
  </tr>
  <tr>
    <th scope="row"><img src="assets/profile/stack-terminal.svg" alt="터미널 · 실습 환경" /></th>
    <td>
      <img src="assets/profile/ubuntu.svg" alt="Ubuntu Linux" />
      <img src="assets/profile/docker.svg" alt="Docker" />
      <img src="assets/profile/psql.svg" alt="psql" />
      <img src="assets/profile/docker-compose.svg" alt="Docker Compose" />
      <img src="assets/profile/powershell.svg" alt="PowerShell" />
    </td>
  </tr>
  <tr>
    <th scope="row"><img src="assets/profile/stack-backend.svg" alt="백엔드" /></th>
    <td>
      <img src="assets/profile/java.svg" alt="Java" />
      <img src="assets/profile/springboot.svg" alt="Spring Boot" />
      <img src="assets/profile/hikaricp.svg" alt="HikariCP" />
    </td>
  </tr>
  <tr>
    <th scope="row"><img src="assets/profile/stack-security.svg" alt="보안" /></th>
    <td>
      <img src="assets/profile/pwnable.svg" alt="포너블" />
      <img src="assets/profile/web-hacking.svg" alt="Web Hacking" />
    </td>
  </tr>
  <tr>
    <th scope="row"><img src="assets/profile/stack-testing.svg" alt="테스트" /></th>
    <td>
      <img src="assets/profile/k6.svg" alt="k6" />
      <img src="assets/profile/jmx.svg" alt="JMX" />
    </td>
  </tr>
  <tr>
    <th scope="row"><img src="assets/profile/stack-ai.svg" alt="AI 도구" /></th>
    <td>
      <img src="assets/profile/chatgpt.svg" alt="ChatGPT" />
      <img src="assets/profile/copilot.svg" alt="Copilot" />
    </td>
  </tr>
</table>

## 프로젝트 소개

### Shards · PostgreSQL 주문 샤딩과 재배치

<a href="https://github.com/pro660/Shards"><img src="assets/profile/shards.png" width="360" alt="Shards · PostgreSQL 분산 DB · GitHub 저장소" /></a>

**2026.10–2026.12.12 · 팀 캡스톤**  
`PostgreSQL` `SQL` `Docker Compose` `Java` `Spring Boot` `k6`

사용자 ID를 해시해 주문을 16개 버킷으로 나누고, 각 버킷을 담당하는 샤드를 메타 DB에 기록했습니다.

- **재배치** · 제 PC의 샤드 A에서 팀원 PC의 샤드 C로 5번 버킷을 옮겼습니다. 복사 중에는 해당 버킷의 쓰기만 제한하고, 두 DB의 주문이 일치하는지 확인한 뒤 담당 샤드를 바꿨습니다.
- **장애 대응** · 로컬에서 C를 중단해도 B의 주문은 정상적으로 조회됐습니다. 전체 집계 API는 부분 합계를 내보내지 않고 `503`을 반환했습니다.
- **백업·복원** · 메타 DB와 샤드 3개를 한 세트로 백업해 별도 DB에 복원했습니다. 버킷 매핑, 주문 건수, 주문 데이터의 해시가 모두 원본과 일치했습니다.
- **부하 테스트** · JMX로 연결 대기를 확인하고 커넥션 풀 크기를 조정했습니다. 주문 500만 건을 담은 샤드 C를 로컬과 원격에 각각 두고 k6로 주문 상세 조회를 비교했습니다. 두 구성 모두 **초당 500건**을 오류나 미전송 없이 처리했고, p95는 로컬 5ms, 원격 14.5ms였습니다.

<a href="https://github.com/pro660/Shards"><img src="assets/profile/repo-link.svg" alt="Shards 저장소 열기" /></a>  
[재배치·복원 시연](https://github.com/pro660/Shards/blob/main/docs/demo.md) · [성능 측정 조건과 결과](https://github.com/pro660/Shards/blob/main/docs/performance.md)

<details>
<summary><strong>이전 활동과 프로젝트</strong></summary>

- **2026 · 멋쟁이사자처럼 대학 팀장** · 매주 화요일 실습 세션을 운영했습니다. 학생들이 브라우저에서 요청을 보내고 응답을 확인할 수 있도록 실습용 API와 DB를 구성했습니다.
- **웹 프로젝트** · [입을래?](https://github.com/pro660/Hackathon_FE) · [너랑나랑](https://github.com/pro660/UandMe)

</details>

<details>
<summary><strong>오픈소스 기여</strong></summary>

- **HikariCP** · [Shards](https://github.com/pro660/Shards/blob/main/docs/performance.md)에서 메타 DB의 커넥션 풀 크기를 조정해 연결 대기를 줄인 경험을 계기로 HikariCP의 풀 생성과 종료 과정을 살펴봤습니다. 첫 연결을 만드는 도중 `close()`를 호출해도 풀이 계속 실행되는 문제를 재현하고, 뒤늦게 생성된 풀을 바로 닫도록 수정해 로컬 테스트 9건을 통과했습니다. [제출한 PR #2456](https://github.com/brettwooldridge/HikariCP/pull/2456)
- **v2hub-panel** · 구독 편집 후 실제 설정 수가 표시되도록 저장 API 응답 처리를 수정했습니다. [병합된 PR #2](https://github.com/nestthub/v2hub-panel/pull/2)
- **hercycle-ai** · 모바일 닫기 버튼에 44×44px 터치 영역과 스크린 리더용 이름을 추가했습니다. [병합된 PR #415](https://github.com/khushi897920-lang/hercycle-ai/pull/415)

</details>
