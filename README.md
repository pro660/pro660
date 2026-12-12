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
    </td>
  </tr>
  <tr>
    <th scope="row"><img src="assets/profile/stack-backend.svg" alt="백엔드" /></th>
    <td>
      <img src="assets/profile/java.svg" alt="Java" />
      <img src="assets/profile/springboot.svg" alt="Spring Boot" />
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
`PostgreSQL` `SQL` `Docker Compose` `Java` `Spring Boot`

주문을 여러 PostgreSQL DB에 저장하고 샤드를 추가하면 필요한 주문만 옮길 수 있게 만든 프로젝트입니다.

- **샤드가 늘어났을 때 옮길 데이터의 범위** · 사용자 ID를 해시해 주문을 16개 버킷에 나눴습니다. 버킷별 담당 샤드는 메타 DB에 기록했습니다. 기존 사용자 ID와 버킷의 관계를 유지한 채 옮길 버킷만 선택할 수 있습니다.
- **재배치 중 주문을 어느 DB에서 읽고 쓸지** · 복사 중에는 해당 버킷의 쓰기를 잠시 제한하고 기존 샤드에서 읽었습니다. 양쪽 주문 데이터가 일치하는지 검증한 뒤 담당 샤드를 바꿨습니다. 두 PC에서 버킷 05를 A에서 C로 옮긴 뒤 같은 주문 번호로 조회했습니다. PostgreSQL에서도 실제 저장 위치를 확인했습니다.
- **백업으로 데이터를 되살릴 수 있는지** · 메타 DB와 샤드 3개의 백업을 한 세트로 만들었습니다. 별도 DB에 복원한 뒤 버킷 매핑, 주문 건수, 행 내용을 원본과 대조했습니다.

- **두 PC에서 성능 측정** · A·B는 제 PC에, 샤드 C는 팀원의 PC에 두고 로컬·원격 구성을 비교했습니다. 버킷을 원격 C로 옮긴 뒤 A 컨테이너의 평균 CPU는 6.71%에서 2.24%로 줄고, C는 4.32%에서 7.59%로 늘었습니다. 같은 실험에서 A에 남은 사용자의 조회 p95는 28.84ms에서 56.55ms로 증가했습니다.

**남은 과제** · 메타 DB 재연결과 백업 세트 복원을 검증했습니다. 메타 DB 장애 중에도 서비스 중단 시간을 줄이려면 대기 DB를 두고 장애 전환을 검증해야 합니다.

**부하 테스트 계획** · k6로 주문 조회 API의 동시 요청을 단계적으로 늘리면서 처리량, p95 응답 시간, 오류율을 측정할 계획입니다.

<a href="https://github.com/pro660/Shards"><img src="assets/profile/repo-link.svg" alt="Shards 저장소 열기" /></a>  
[재배치·복원 시연](https://github.com/pro660/Shards/blob/main/docs/demo.md) · [성능 측정 조건과 결과](https://github.com/pro660/Shards/blob/main/docs/performance.md)

<details>
<summary><strong>이전 활동과 프로젝트</strong></summary>

- **2026 · 멋쟁이사자처럼 대학 팀장** · 매주 화요일 실습 세션을 운영했습니다. 학생들이 브라우저에서 요청을 보내고 응답을 확인할 수 있도록 실습용 API와 DB를 구성했습니다.
- **웹 프로젝트** · [CheChe](https://github.com/pro660/KSPO) · [입을래?](https://github.com/pro660/Hackathon_FE) · [CAM-PL](https://github.com/pro660/CAM-PL-FE) · [올담](https://github.com/pro660/alldam) · [너랑나랑](https://github.com/pro660/UandMe) · [담다](https://github.com/pro660/Likelion_Minihackathon)

</details>

<details>
<summary><strong>오픈소스 기여</strong></summary>

- **v2hub-panel** · 구독 편집 후 실제 설정 수가 표시되도록 저장 API 응답 처리를 수정했습니다. [병합된 PR #2](https://github.com/nestthub/v2hub-panel/pull/2)
- **hercycle-ai** · 모바일 닫기 버튼에 44×44px 터치 영역과 스크린 리더용 이름을 추가했습니다. [병합된 PR #415](https://github.com/khushi897920-lang/hercycle-ai/pull/415)

</details>
