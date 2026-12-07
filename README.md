<div align="center"><h1>🛵 DDIP (띱)</h1><h3>주문 · 배달 · 매장 관리를 하나로 묶은 위치 기반 배달 플랫폼</h3><p>내 주소를 기준으로 지금 배달 받을 수 있는 가게를 찾고,<br/>주문부터 배달 완료 알림까지 한 흐름으로 이어지는 배달 서비스입니다.</p><p><b>국비 정규 프로젝트 2차 · 5인 팀 · 2026.11.24 ~ 2026.12.28 (진행 중)</b></p></div>
<hr/>
<h2>📖 1. 프로젝트 소개</h2>
<h3>프로젝트 이름</h3><p><b>DDIP (띱)</b> — 위치 기반 배달 플랫폼</p>
<h3>한 줄 설명</h3><p><b>"고객 · 사장님 · 배달을 각각의 서버로 나누고, 주문 이벤트로 연결한 배달 플랫폼"</b></p>
<h3>개발 목적 / 배경</h3>
<ul><li>🍽 배달 앱은 누구나 써 본 서비스라 도메인 학습 시간을 줄이고 <b>서버 설계 자체에 집중</b>할 수 있는 주제</li><li>🔄 <b>주소 → 배달 가능한 가게 → 주문 → 배달 → 알림</b>처럼 한 요청이 여러 서버를 거쳐 가는 흐름을 직접 설계</li><li>🧩 고객 · 업주 · 배달 · 매장 관리를 <b>Gradle 멀티 모듈(서버) 단위로 분리</b>하고 서버끼리는 주문 이벤트로 통신</li><li>📈 Prometheus · Grafana · k6로 <b>기능 개선 전후(Before / After)를 수치로 확인</b>하며 개발</li></ul>
<hr/>
<h2>👥 2. 팀원 / 역할</h2>
<table><tr><th>팀원</th><th>담당 영역</th><th>주요 역할</th></tr><tr><td>신승민</td><td>👑 팀장</td><td>(담당 역할 기입)</td></tr><tr><td><b>김지환</b></td><td><b>🛒 고객 A</b></td><td>• 배달 주소 · 카카오 주소 검색 · 지도 위치 선택<br/>• 가게 목록 · 상세 · 메뉴판 · 홈 카테고리<br/>• 리뷰 조회 · 작성 · 수정 · 삭제<br/>• 알림센터 · FCM 푸시 알림</td></tr><tr><td>조현우</td><td>🛍 고객 B</td><td>(담당 역할 기입)</td></tr><tr><td>김두현</td><td>🏪 업주</td><td>(담당 역할 기입)</td></tr><tr><td>정형진</td><td>(담당 영역)</td><td>(담당 역할 기입)</td></tr></table>
<hr/>
<h2>🛠 3. 기술 스택</h2>
<h3>🖥 Backend</h3><p><img src="https://img.shields.io/badge/Java_17-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java_17"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring_Boot"/> <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring_Security"/> <img src="https://img.shields.io/badge/JPA%2FHibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white" alt="JPA%2FHibernate"/> <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/> <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle"/></p>
<h3>🗄 Database · Infra</h3><p><img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/> <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway"/> <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker_Compose"/></p>
<h3>📱 Client</h3><p><img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/> <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/></p>
<h3>📊 Monitoring · Test</h3><p><img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/> <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white" alt="k6"/></p>
<h3>🌐 외부 API</h3>
<table><tr><th>API</th><th>제공처</th><th>용도</th></tr><tr><td><b>로컬 API (주소 · 장소 검색, 좌표 변환)</b></td><td>카카오</td><td>배달 주소 검색, 주소 ↔ 좌표 변환</td></tr><tr><td><b>카카오맵</b></td><td>카카오</td><td>지도에서 배달 위치 확인 · 조정</td></tr><tr><td><b>Cloud Messaging (FCM)</b></td><td>Firebase</td><td>주문 상태 푸시 알림</td></tr><tr><td><b>결제위젯</b></td><td>토스페이먼츠</td><td>주문 결제</td></tr></table>
<hr/>
<h2>✨ 4. 주요 기능 (내 담당 · 고객 A)</h2>
<h3>📍 배달 주소</h3>
<ul><li>카카오 <b>주소 검색 + 장소 검색</b> 결과를 합치고 중복 제거 → 건물명 · 일부 단어만 입력해도 후보 표시</li><li><b>현재 위치로 찾기</b> (폰 GPS 좌표 → 주소 변환)</li><li>지도 가운데 핀을 고정하고 <b>지도를 끌어서 배달 위치 조정</b></li><li>좌표 없는 저장 요청은 서버가 좌표를 채워 <b>거리 계산이 깨지지 않게 보장</b></li><li>마지막 주소 1개는 삭제 불가, 기본 주소 삭제 시 다른 주소를 자동 기본 지정</li><li>카카오 API 키는 앱이 아닌 <b>서버 환경 변수에만</b> 보관</li></ul>
<h3>🏪 가게 목록 · 상세 · 메뉴판</h3>
<p>내 기본 주소 기준으로 <b>지금 배달 가능한 가게만</b> 보여주는 4단계 처리</p>
<table><tr><th>단계</th><th>처리</th><th>설명</th></tr><tr><td>1</td><td>후보 조회</td><td>가장 큰 배달 반경으로 사각형 범위를 잡아 DB에서 후보만 조회</td></tr><tr><td>2</td><td>반경 필터</td><td>후보마다 실제 거리를 계산해 <b>가게별 배달 반경 안</b>인 곳만 남김</td></tr><tr><td>3</td><td>정렬 · 페이지</td><td><b>영업 중 → 가까운 순</b> 정렬 후 20개씩 페이지 처리</td></tr><tr><td>4</td><td>평점 채우기</td><td>페이지에 나온 가게들의 평점 · 리뷰 수를 <b>쿼리 1번</b>으로 조회</td></tr></table>
<ul><li>후보 범위가 5km로 고정돼 배달 반경이 큰 가게가 빠지던 <b>버그 수정</b></li><li>홈 카테고리 14개, 메뉴판은 숨김 · 삭제 메뉴 제외 + 대표 메뉴 우선</li></ul>
<h3>⭐ 리뷰</h3>
<ul><li><b>배달 완료된 내 주문에만, 주문 1건당 리뷰 1개</b> (DB 유니크 제약으로 이중 보장)</li><li>리뷰 목록 · 평균 별점 · 개수 조회, 내 리뷰 수정 · 삭제</li></ul>
<h3>🔔 알림센터 · 푸시</h3>
<ul><li>주문 <b>접수 · 조리 완료 · 배달 출발 · 도착</b> 시 알림 저장 + FCM 푸시 발송</li><li>알림 목록 · 읽음 처리</li></ul>
<h3>🔐 공통 보안 규칙</h3>
<ul><li>사용자 id는 요청 값이 아닌 <b>JWT에서 꺼낸 로그인 사용자(LoginUser)만</b> 사용</li><li>조회는 항상 <b>"번호 + 내 id"</b> 조건 → 남의 주소 · 리뷰 · 알림은 404</li><li>응답은 <code>{{ success, data, error }}</code> 형태로 통일, 예외는 전역 핸들러에서 같은 형식으로 변환</li></ul>
<blockquote>🚧 진행 예정 — Geohash 기반 배달 가능 가게 탐색 · 정렬, 가게 목록 캐시, 초성 · 오타 보정 검색</blockquote>
<hr/>
<h2>🏗 5. 서비스 아키텍처</h2>
<p align="center"><img src="docs/images/ddip-architecture.png" width="100%" alt="DDIP Architecture"/></p>
<h3>🔹 아키텍처 구성</h3>
<table><tr><th>계층</th><th>구성 요소</th><th>역할</th></tr><tr><td><b>Client</b></td><td>Flutter · React</td><td>고객 앱(주문 · 주소 · 리뷰), 업주 웹(가게 · 메뉴 · 주문 관리)</td></tr><tr><td><b>Server</b></td><td>Spring Boot · JPA · Spring Security(JWT)</td><td>고객 / 업주 / 배달 / 매장 서버를 Gradle 멀티 모듈로 분리, REST API 제공</td></tr><tr><td><b>서버 간 통신</b></td><td>주문 이벤트 · /internal/**</td><td>주문 상태가 바뀌면 다른 서버로 이벤트 전달 (공유 키로 내부 호출만 허용)</td></tr><tr><td><b>Data</b></td><td>MySQL · Flyway · Redis</td><td>서비스 데이터 저장, 스키마 버전 관리, Refresh 토큰 · 캐시</td></tr><tr><td><b>External</b></td><td>카카오 · Firebase · 토스페이먼츠</td><td>주소 검색 · 좌표 변환, 주문 상태 푸시, 결제</td></tr><tr><td><b>Monitoring</b></td><td>Docker Compose · Prometheus · Grafana · k6</td><td>로컬 인프라, 서버 지표 수집 · 그래프, 부하 테스트</td></tr></table>
<h3>🔹 데이터 흐름</h3>
<pre>고객 앱 → (HTTPS + JWT 쿠키) → customer-server → MySQL · Redis<br/>                                     ↓<br/>                        ┌────────────┼────────────┐<br/>                        ↓            ↓            ↓<br/>                  카카오 로컬 API   주문 이벤트    Firebase FCM<br/>                  (주소 → 좌표)        ↓         (상태 푸시 → 고객 앱)<br/>                                owner-server<br/>                                     ↓<br/>                               delivery-server</pre>
<hr/>
<h2>🎬 6. 시연 영상</h2>
<p>🚧 프로젝트 완료 후 추가 예정</p>
<hr/>
<h2>🔗 7. 참고 링크</h2>
<table><tr><th>구분</th><th>링크</th></tr><tr><td>🍃 백엔드 원본 저장소 (팀)</td><td><a href="https://github.com/main2-delivery/backend">바로가기</a></td></tr><tr><td>📱 고객 앱 저장소</td><td>(링크 기입)</td></tr><tr><td>📘 API 응답 · 에러 규칙</td><td><a href="docs/api-response.md">바로가기</a></td></tr><tr><td>🔐 인증 · 권한 규칙</td><td><a href="docs/auth.md">바로가기</a></td></tr><tr><td>🔄 서버 간 주문 이벤트</td><td><a href="docs/internal-events.md">바로가기</a></td></tr></table>
<details><summary><b>⚙️ 로컬 실행 방법 (개발용)</b></summary><pre>docker compose up -d                 # MySQL, Redis, Prometheus, Grafana<br/>./gradlew :customer-server:bootRun   # 고객 서버 8081<br/>./gradlew :owner-server:bootRun      # 업주 서버 8082</pre><p>카카오 주소 변환에는 <code>.env</code>의 <code>KAKAO_REST_API_KEY</code>가 필요합니다. (없어도 서버는 실행되고 변환만 실패)</p></details>
<br/><div align="center"><b>🛵 DDIP — 띱, 하고 도착하는 배달 🛵</b></div>
