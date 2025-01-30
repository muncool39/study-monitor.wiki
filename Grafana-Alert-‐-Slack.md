# Grafana 에서 Slack 으로 알림 보내기

## 1. slack api 생성 및 webhook 활성화

1-1. from scratch 선택

1-2. scopes 에서 write 권한 부여

1-3. workspace 에 install

1-4. Incoming Webhook 활성화

- Webhook URL 추후 사용

1-5 생성한 app 을 채널에 추가

- `@` 로 언급 후 엔터

## 2. grafa 알림 설정

2-1. Contact point 설정

2-2. 기본 알림을 이메일에서 슬랙으로 변경

2-3. Alert rules 추가
- 애플리케이션이 종료/시작되면 알림이 오도록 설정
- Input A 주의
- 폴더 없으면 생성

## 3. 동작 확인
애플리케이션 종료/시작할 경우에 알림이 제대로 전송되는지 확인한다.
- 애플리케이션을 종료하면 먼저 pending 상태로 변경된다.
<img width="800px" alt="pending" src="https://github.com/user-attachments/assets/45423dfb-3797-44f3-bfc8-4cb51bcfd5fe">

- 종료가 완료되면 firing 으로 변경되며 slack에 알림이 전송된다.
<img width="800px" alt="firing" src="https://github.com/user-attachments/assets/4065b700-7249-47d1-8e1c-8a5e572e8607">
<img width="800px" alt="슬랙 알림 확인" src="https://github.com/user-attachments/assets/763a6ec7-4785-403b-89ee-7fa352752b3a">

- 애플리케이션을 다시 실행하고 기다리면 nomal 상태로 변경되며 알림이 전송된다.
<img width="800px" alt="normal" src="https://github.com/user-attachments/assets/2849ed84-7f78-4d28-9283-48204737ede8">
<img width="800px" alt="슬랙 알림 확인" src="https://github.com/user-attachments/assets/fa0563db-eedc-46d9-9cc3-83b7054b00c7">