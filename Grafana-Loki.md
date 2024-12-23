# Loki 사용해 애플리케이션 로그 모니터링 하기
## Loki 개념
- Grafana Labs에서 개발한 로그 집계 시스템
- Prometheus의 메트릭 수집 방식과 유사하게 로그 데이터를 수집하고 쿼리할 수 있도록 설계됨

## 실습

### 1. 프로젝트에 loki 의존성 추가

### 2. loki 설정 파일 추가

### 3. 도커로 실행

### 4. 오류 로그를 위한 api 추가

### 5. Grafana 에 loki 추가

### 6. 로그 확인

**6-1. 로그 필터 설정**
- Line contains -> INFO : 로그 타입 INFO 설정 (info 로그 출력하도록 설정했기 때문)
- 옆의 + Operations 클릭, Line filters/Line contains 추가 : SampleController 의 로그만 출력하도록 설정 
- INFO, SampleController 가 포함된 로그를 출력
- 해당 쿼리 설정 없으면 쌓인 로그 전부 보임, 원하는 정보만 확인할 수 있도록 필터를 만드는 것

**6-2. 확인**
- Run query 로 로그 확인
