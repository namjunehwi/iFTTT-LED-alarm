# iFTTT-LED-alarm

IFTTT를 이용해 기존에 있던 p5.js와 arduino를 thinkspeak에 기록하는 프로그램을 통해 LED가 켜지면 알림을 받는 프로젝트를 진행해 보았습니다.

전체적인 흐름은 아래와 같습니다.

1. LED 제어 및 상태 반환 (p5.js ↔ Arduino)p5.js 화면을 조작해 시리얼 통신으로 켜기 명령을 보내면, 아두이노가 LED를 켜고 현재 상태 값(1)을 다시 시리얼 포트로 p5.js에 전달합니다.

2. 채널 데이터 기록 (p5.js → ThingSpeak)p5.js가 시리얼로 받은 1을 ThingSpeak 채널의 Write API로 전송해 Field 2에 기록합니다.

3. 조건 감지 및 웹훅 호출 (ThingSpeak React → ThingHTTP)
ThingSpeak의 React가 Field 2 값이 1로 들어온 순간을 감지하면, 연결된 ThingHTTP를 실행해 IFTTT의 Webhooks 고유 URL로 트리거 신호를 보냅니다.

4. 푸시 알림 수신 (IFTTT Webhooks → IFTTT 앱)
웹훅 신호를 받은 IFTTT 애플릿(Applet)이 즉시 실행되면서 스마트폰의 IFTTT 앱으로 푸시 알림을 띄웁니다.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 744 250" width="100%" role="img" aria-label="p5.js, Arduino, ThingSpeak, IFTTT 앱으로 이어지는 LED 제어 및 알림 파이프라인 흐름도">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor" />
    </marker>
  </defs>

  
  <rect x="20" y="55" width="146" height="95" rx="10" fill="var(--accent, #3b82f6)" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5" />
  <text x="93" y="96" text-anchor="middle" fill="currentColor" font-size="15" font-weight="600">p5.js 인터페이스</text>
  <text x="93" y="120" text-anchor="middle" fill="currentColor" font-size="13" opacity="0.85">웹 UI · 시리얼 중계</text>

  
  <rect x="206" y="55" width="146" height="95" rx="10" fill="var(--success, #10b981)" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5" />
  <text x="279" y="96" text-anchor="middle" fill="currentColor" font-size="15" font-weight="600">Arduino</text>
  <text x="279" y="120" text-anchor="middle" fill="currentColor" font-size="13" opacity="0.85">LED 점등 제어</text>

  
  <rect x="392" y="55" width="146" height="95" rx="10" fill="var(--warning, #f59e0b)" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5" />
  <text x="465" y="96" text-anchor="middle" fill="currentColor" font-size="15" font-weight="600">ThingSpeak</text>
  <text x="465" y="120" text-anchor="middle" fill="currentColor" font-size="13" opacity="0.85">Field 2 = 1 · React</text>

  
  <rect x="578" y="55" width="146" height="95" rx="10" fill="var(--danger, #ef4444)" fill-opacity="0.12" stroke="currentColor" stroke-width="1.5" />
  <text x="651" y="96" text-anchor="middle" fill="currentColor" font-size="15" font-weight="600">IFTTT 앱</text>
  <text x="651" y="120" text-anchor="middle" fill="currentColor" font-size="13" opacity="0.85">Webhooks 푸시 알림</text>

  
  <line x1="166" y1="84" x2="202" y2="84" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />
  <text x="186" y="42" text-anchor="middle" fill="currentColor" font-size="13">제어 명령</text>

  
  <line x1="206" y1="122" x2="170" y2="122" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />
  <text x="186" y="172" text-anchor="middle" fill="currentColor" font-size="13">상태 값(1)</text>

  
  <path d="M 93 150 L 93 204 L 465 204 L 465 154" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />
  <text x="279" y="228" text-anchor="middle" fill="currentColor" font-size="13">시리얼 수신 값(1)을 HTTP API로 기록</text>

  
  <line x1="538" y1="102" x2="574" y2="102" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />
  <text x="558" y="42" text-anchor="middle" fill="currentColor" font-size="13">ThingHTTP</text>
</svg>
