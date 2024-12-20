# Prometheus
- 오픈소스 시스템 모니터링 및 경고 도구
- 시계열 데이터베이스를 사용하여 메트릭 데이터를 수집하고, 쿼리 및 시각화를 통해 시스템 상태를 모니터링하고 경고를 설정할 수 있다.

## 실습
### 의존성 추가
```Gradle
runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
```
### properties 추가
```Bash
management.endpoint.prometheus.enabled=true
```
- prometheus 활성화
### yml 파일 추가
```Yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'spring-boot'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']

```
- **host.docker.internal**: 도커 내부 컨테이너가 호스트 네트워크 접근 가능
### Docker 실행
```Shell
docker run -d --name=prometheus -p 9090:9090 -v {yml 파일 위치}:/etc/prometheus/prometheus.yml prom/prometheus
```
<img width="800px" alt="docker로 실행" src="https://github.com/user-attachments/assets/35634be1-c4b0-4915-a0fb-4ee1b72521ca">

- 위치 pwd 명령어로 확인 가능

## 화면
### prometheus가 수집할 수 있는 데이터
- localhost:8080/actuator/prometheus
<img width="800px" alt="prometheus 매트릭" src="https://github.com/user-attachments/assets/c2576322-992c-4236-909e-e6612c5c38f1">

### prometheus 서버 (도커 실행)
- localhost:9090/
<img width="800px" alt="prometheus 서버" src="https://github.com/user-attachments/assets/61284b51-ee51-4490-b8ba-aed5ee384ba7">

### 실행 중인 스프링 application의 매트릭스 수집 중인 것을 확인
- localhost:9090/targets ( status -> target )
<img width="800px" alt="로그 수집 중" src="https://github.com/user-attachments/assets/54e86ec2-9608-43c3-98de-5b856dd8b38b">


