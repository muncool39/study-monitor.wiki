# Loki
- Grafana Labs에서 개발한 로그 집계 시스템
- Prometheus의 메트릭 수집 방식과 유사하게 로그 데이터를 수집하고 쿼리할 수 있도록 설계됨

# 실습
- Loki 사용해 애플리케이션 로그 모니터링 하기



## 프로젝트 설정
### 의존성 추가
```Gradle
implementation 'com.github.loki4j:loki-logback-appender:1.5.1'
```

### 설정 파일 추가
- `logback.xml`
- `loki-config.yml`

각 파일 참고

### 오류 로그를 위한 api 추가
```Java
@RestController
public class SampleController {

    private static final Logger logger = LoggerFactory.getLogger(SampleController.class);

    /*
    해당 URL 들어오면 권한 없다는 오류 반환하도록 설정 + 로그 남겨지도록 설정
     */
    @GetMapping("/")
    public String hello(HttpServletResponse response) throws IOException {
        logger.info("Attempted access to / endpoint resulted in 403 Forbidden");
        response.sendError(HttpServletResponse.SC_FORBIDDEN, "Access Denied");
        return null;
    }
}
```
- 모니터링 테스트를 위해 위 api를 여러번 호출해 로그를 INFO 로그를 남긴다.

## 도커로 설치 및 실행
```PowerShell
docker run --name loki -v ${loki 설정 파일 저장된 경로}:/mnt/config -p 3100:3100 grafana/loki:3.2.1 --config.file=/mnt/config/loki-config.yml
```
<img width="800px" alt="docker로 실행" src="https://github.com/user-attachments/assets/fdbb82e9-6043-4240-b8cd-533bf9e73a01">

<img width="800px" alt="실행 확인" src="https://github.com/user-attachments/assets/290354ae-a3c7-4825-ab27-27a712c7b4ab">



## Grafana 설정
**data source 추가**

<img width="800px" alt="loki 소스 추가" src="https://github.com/user-attachments/assets/05487dd6-24ed-4e06-97a1-a018d85720f1">


## 로그 확인
### 로그 필터 설정

<img width="800px" alt="로그 필터 설정" src="https://github.com/user-attachments/assets/cf62eca7-2051-4c2b-9c87-939d80769c1b">

- Line contains -> INFO : 로그 타입 INFO 설정 (info 로그 출력하도록 설정했기 때문)
- 옆의 + Operations 클릭, Line filters/Line contains 추가 : SampleController 의 로그만 출력하도록 설정 
- INFO, SampleController 가 포함된 로그를 출력
- 해당 쿼리 설정 없으면 쌓인 로그 전부 보임, 원하는 정보만 확인할 수 있도록 필터를 만드는 것

### 확인

<img width="800px" alt="로그 필터 설정" src="https://github.com/user-attachments/assets/3f28b1f5-17aa-4952-b2b7-2a9791199547">

- Run query 로 로그 확인
