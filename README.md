# iFTTT-LED-alarm

IFTTT를 이용해 기존에 있던 p5.js와 arduino를 thinkspeak에 기록하는 프로그램을 통해 LED가 켜지면 알림을 받는 프로젝트를 진행해 보았습니다.

전체적인 흐름은 아래와 같습니다.

1. LED 제어 및 상태 반환 (p5.js ↔ Arduino)p5.js 화면을 조작해 시리얼 통신으로 켜기 명령을 보내면, 아두이노가 LED를 켜고 현재 상태 값(1)을 다시 시리얼 포트로 p5.js에 전달합니다.

2. 채널 데이터 기록 (p5.js → ThingSpeak)p5.js가 시리얼로 받은 1을 ThingSpeak 채널의 Write API로 전송해 Field 2에 기록합니다.

3. 조건 감지 및 웹훅 호출 (ThingSpeak React → ThingHTTP)
ThingSpeak의 React가 Field 2 값이 1로 들어온 순간을 감지하면, 연결된 ThingHTTP를 실행해 IFTTT의 Webhooks 고유 URL로 트리거 신호를 보냅니다.

4. 푸시 알림 수신 (IFTTT Webhooks → IFTTT 앱)
웹훅 신호를 받은 IFTTT 애플릿(Applet)이 즉시 실행되면서 스마트폰의 IFTTT 앱으로 푸시 알림을 띄웁니다.

<img width="1200" height="404" alt="gemini-svg" src="https://github.com/user-attachments/assets/08ea44be-d5d3-4b5c-a5b9-4c78fe0d820a" />
