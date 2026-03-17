---
name: cmux-pane-control
description: >
  Use when user asks to do something in another terminal pane, read logs from a running process,
  send commands to a specific pane, restart a server, or interact with a browser pane via cmux.
  Triggers: 패널에서, 터미널에서, 서버 재시작, 로그 확인, 브라우저에서, pane, 다른 터미널, 명령어 실행해줘
---

# cmux Pane Control

cmux를 통해 다른 패인/서피스를 찾고, 로그를 읽거나 명령어를 실행한다.

## 절차

### 1. 워크스페이스 트리 확인

```bash
cmux tree
```

현재 워크스페이스에 대상이 없으면:

```bash
cmux tree --all
```

출력에서 각 서피스의 **타입**(terminal/browser), **이름**(실행 중인 명령어), **ref**(surface:N)를 파악한다.

### 2. 대상 서피스 식별

사용자의 요청을 서피스 이름/타입과 매칭:

| 사용자 표현 | 매칭 기준 |
|------------|----------|
| 서버, dev server | "pnpm dev", "npm run dev", "next dev", "turbo dev", "vite" |
| 터미널, 쉘 | [terminal] 타입 중 유휴 상태 (프롬프트가 보이는 것) |
| 브라우저 | [browser] 타입 |
| e2e, 테스트 | "test", "playwright", "cypress", "vitest", "e2e" |
| 특정 앱 이름 | 서피스 이름이나 URL에 포함 |

- **`◀ here` 표시된 서피스(현재 Claude Code)는 항상 제외**
- 후보 1개 → 바로 진행
- 후보 여러 개 → 사용자에게 목록 보여주고 선택 요청
- 후보 0개 → 사용자에게 알림

### 3. 작업 수행

#### 로그 읽기

```bash
cmux read-screen --surface <ref> --scrollback --lines 100
```

에러/경고 위주로 요약. 필요 시 `--lines` 조절.

#### 명령어 실행

```bash
# 텍스트 전송 (\n = Enter)
cmux send --surface <ref> "명령어\n"

# 또는 텍스트 + Enter 분리
cmux send --surface <ref> "명령어"
cmux send-key --surface <ref> Enter
```

#### 프로세스 중지 후 재시작

```bash
# 1. 현재 실행 중인 명령어 확인 (로그로 파악)
cmux read-screen --surface <ref> --lines 5

# 2. 중지
cmux send-key --surface <ref> Ctrl+c

# 3. 중지 확인 (프롬프트가 돌아왔는지)
cmux read-screen --surface <ref> --lines 3

# 4. 새 명령어 실행
cmux send --surface <ref> "명령어\n"
```

#### 브라우저 제어

```bash
cmux browser navigate <url> --surface <ref>
cmux browser reload --surface <ref>
cmux browser screenshot --surface <ref>
cmux browser click <selector> --surface <ref>
cmux browser snapshot --surface <ref>   # DOM 접근성 트리
```

### 4. 결과 확인

명령어 전송 후 실행 결과를 확인:

```bash
# 2-3초 대기 후 출력 확인
sleep 2 && cmux read-screen --surface <ref> --lines 20
```

결과를 사용자에게 요약 보고.
