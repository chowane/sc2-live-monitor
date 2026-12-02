# SC2 AI 모니터

스타크래프트 II AI 봇의 실시간 전적·경기 현황을 스마트폰으로 보는 웹사이트입니다.  
GitHub Pages 주소: **https://chowane.github.io/sc2-live-monitor/**

---

## 연결 방법

### 1. PC에서 tailscale serve 실행

Flask 서버(포트 8580)를 Tailscale tailnet에 HTTPS로 노출합니다.

```
tailscale serve --bg 8580
```

- `--bg`: 백그라운드 실행(프롬프트 반환)
- 접속 주소 확인: `tailscale serve status`
  - 출력 예: `https://pnxdom.tail1234a.ts.net`

**서비스를 끄려면:**
```
tailscale serve --bg --set-path / off
```
또는 모든 serve 설정 초기화:
```
tailscale serve reset
```

### 2. 휴대폰 설정

1. **Tailscale 앱** 설치 (Android/iOS)
2. PC와 같은 Tailscale 계정으로 로그인
3. Tailscale을 연결 상태로 유지

### 3. 웹사이트에서 주소 입력

1. https://chowane.github.io/sc2-live-monitor/ 접속
2. **설정** 버튼 클릭
3. API 베이스 URL에 `tailscale serve status`에서 확인한 주소 입력  
   예: `https://pnxdom.tail1234a.ts.net`
4. 저장

---

## 문제 해결

| 증상 | 원인 | 해결 |
|---|---|---|
| "연결 실패" 표시 | tailscale serve 미실행 또는 Tailscale 앱 비활성 | PC에서 `tailscale serve --bg 8580` 실행, 폰에서 Tailscale ON |
| 화면은 뜨지만 데이터 없음 | Flask 서버(app.py) 미실행 | PC에서 `python D:\AI_SC_Monitor\app.py` 실행 |
| CORS 오류 (브라우저 콘솔) | app.py CORS 설정 반영 안 됨 | app.py 재시작 필요 (오너 승인 필요) |
| 미니맵 비어있음 | SC2 게임이 실행 중이 아님 | 정상 — 게임 시작 시 자동 표시 |

---

## 보안 메모

- 이 저장소에는 게임 데이터·로그·API 키·내부 IP가 없습니다.
- tailscale serve는 Tailscale tailnet 전용(공개 인터넷 노출 없음)
- CORS는 `https://chowane.github.io` origin의 GET 요청만 허용

---

## app.py 변경 내역

- `backup_app_20261203.py` — 수정 전 원본 백업
- 추가 내용: `add_cors_headers` 함수 (GET 전용, `https://chowane.github.io` origin)
- **서버 재시작 필요**: app.py 변경이 적용되려면 Flask 서버를 재시작해야 합니다
