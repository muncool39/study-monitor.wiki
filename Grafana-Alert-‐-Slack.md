# Grafana 에서 Slack 으로 알림 보내기

## 1. slack api 생성 및 webhook 활성화

1-1. from scratch 선택

1-2. scopes 에서 write 권한 부여

1-3. workspace 에 install

1-4. Incoming Webhook 활성화

- Webhook URL 추후 사용

## 2. 생성한 app 을 채널에 추가

- `@` 로 언급 후 엔터

## 3. grafa 알림 설정

3-1. Contact point 설정

3-2. 기본 알림을 이메일에서 슬랙으로 변경

3-3. Alert rules 추가
- 애플리케이션이 종료/시작되면 알림이 오도록 설정
- Input A 주의
- 폴더 없으면 생성

## 4. 동작 확인