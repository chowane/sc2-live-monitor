# SC2 AI 모니터

스타크래프트 II AI 봇의 실시간 전적·경기 현황을 스마트폰으로 보는 웹사이트입니다.  
GitHub Pages 주소: **https://chowane.github.io/sc2-live-monitor/**

---

## 오너가 할 일 (순서대로)

### 0단계 — Tailscale Serve 기능 활성화 (최초 1회)

`tailscale serve` 명령을 처음 실행하면 아래와 같은 메시지가 나올 수 있습니다:

```
Serve is not enabled on your tailnet.
Enable it here: https://login.tailscale.com/admin/dns
```

이 경우:
1. CLI가 출력한 링크(또는 https://login.tailscale.com/admin/dns)를 브라우저에서 열기
2. Tailscale 관리 콘솔 → **DNS** 탭에서 **Enable HTTPS** 켜기
3. 같은 페이지에서 **MagicDNS**도 활성화되어 있는지 확인
4. 완료 후 `tailscale serve --bg 8581` 재실행

> HTTPS 인증서는 DNS 설정 저장 후 자동으로 발급됩니다. 처음에는 수 분이 걸릴 수 있습니다.

---

### 1단계 — Flask 서버 재시작 (CORS 적용)

app.py에 추가된 CORS 설정을 적용하려면 서버를 재시작해야 합니다.

**방법 A — start_silent.vbs (권장, 콘솔 창 없음)**
```
D:\AI_SC_Monitor\start_silent.vbs 더블클릭
```

**방법 B — stop.bat → start.bat**
```
D:\AI_SC_Monitor\stop.bat    ← 실행 중인 서버 종료
D:\AI_SC_Monitor\start.bat   ← 재시작
```

**방법 C — 직접 종료 후 재실행**
1. 작업 관리자에서 `pythonw.exe` (또는 `python.exe`) 종료
2. `start_silent.vbs` 또는 `start.bat` 실행

> Flask 서버가 포트 **8581**에서 실행 중인지 확인하세요.  
> (D:\AI_SC의 대시보드가 8580을 사용하므로 모니터 서버는 8581을 사용합니다.)

---

### 2단계 — tailscale serve 실행

Flask 서버(포트 8581)를 Tailscale tailnet에 HTTPS로 노출합니다.  
휴대폰 브라우저는 `https://` 주소가 필요합니다.

```
tailscale serve --bg 8581
```

- `--bg`: 백그라운드 실행 (프롬프트 즉시 반환)
- 접속 주소 확인: `tailscale serve status`
  - 출력 예: `https://pnxdom.tail1234a.ts.net`

**서비스를 끄려면 (둘 중 하나):**
```
tailscale serve reset
```
또는
```
tailscale serve --https=443 off
```

---

### 3단계 — 휴대폰 Tailscale 설정

1. **Tailscale 앱** 설치 (Android/iOS)
2. PC와 같은 Tailscale 계정으로 로그인
3. 연결 상태 유지 (VPN 아이콘 활성화)

---

### 4단계 — 사이트에서 API 주소 입력

1. 휴대폰에서 **https://chowane.github.io/sc2-live-monitor/** 접속
2. 우상단 **설정** 버튼 클릭
3. API 베이스 URL에 2단계에서 확인한 주소 입력:
   - 형태: `https://pnxdom.tail1234a.ts.net`
   - 끝에 슬래시 없이, http가 아닌 **https**
4. 저장

---

## 문제 해결

| 증상 | 원인 | 해결 |
|---|---|---|
| "Serve is not enabled" 오류 | Tailscale 관리 콘솔에서 미활성 | 0단계 실행 |
| "연결 실패" 표시 | tailscale serve 미실행 또는 Tailscale 앱 비활성 | 2단계·3단계 확인 |
| 화면은 뜨지만 데이터가 모두 — | CORS 미적용 (Flask 미재시작) | 1단계 실행 |
| 미니맵 비어있음 | SC2 게임이 꺼짐 | 정상 — 게임 시작 시 자동 표시 |
| "게임 대기 중" 표시 | SC2 꺼짐 or 로딩 중 | 정상 |

---

## 보안 메모

- 이 저장소에는 게임 데이터·로그·API 키·내부 IP가 없습니다
- tailscale serve는 Tailscale tailnet 전용 (공개 인터넷 노출 없음)
- CORS는 `https://chowane.github.io` origin의 GET 요청만 허용
- POST 쓰기 엔드포인트(/api/tvz/apply_fix)에는 CORS 없음
- curl로 검증 완료: GET+PNA 헤더 허용, 다른 Origin 차단, POST 차단

---

## app.py 변경 내역

| 파일 | 설명 |
|---|---|
| `backup_app_20261203.py` | 1차 수정 전 원본 백업 |
| `backup_app_20261203_084445.py` | 2차 수정 전 백업 (PNA 헤더 추가 전) |
| `backup_app_20261203_port.py` | 포트 8580 → 8581 변경 전 백업 |

**추가된 내용 (현재 app.py):**
- 포트 `8581`로 실행 (`host="0.0.0.0", port=8581`)
- `ALLOWED_ORIGIN = "https://chowane.github.io"`
- `add_cors_headers` after_request 함수
  - GET/OPTIONS/HEAD + 올바른 Origin에만 CORS 헤더 부여
  - `Access-Control-Request-Private-Network: true` 요청에 `Access-Control-Allow-Private-Network: true` 응답 (tailnet 주소 접근 허용)
  - POST 엔드포인트에는 CORS 없음
