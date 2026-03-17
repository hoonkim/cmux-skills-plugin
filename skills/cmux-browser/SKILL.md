---
name: cmux-browser
description: >
  Use when user asks to check the browser, inspect UI, read console errors, find source code for a visible element,
  take screenshots, interact with the page, or debug browser state via cmux.
  Triggers: 브라우저, 화면 확인, 스크린샷, 콘솔 에러, UI 확인, 요소 찾아, DOM, 쿠키, 로컬스토리지, 페이지 상태
---

# cmux Browser Control

cmux 내장 브라우저(WKWebView)를 제어한다.

**제약**: `network requests/route/unroute`는 WKWebView에서 미지원.

## 브라우저 서피스 찾기

```bash
cmux tree
```

`[browser]` 타입 서피스를 찾는다. 이후 모든 명령에 `--surface <ref>`를 붙인다.

## 작업별 절차

### UI 상태 확인

```bash
# 스크린샷
cmux browser screenshot --surface <ref> --json
# → path 필드의 png 파일을 Read 도구로 열어 확인

# 현재 URL
cmux browser get url --surface <ref>
```

### DOM 구조 파악

```bash
# 접근성 트리 (요소별 ref 포함)
cmux browser snapshot --surface <ref>

# 특정 요소의 HTML
cmux browser get html <ref> --surface <ref>

# 요소 하이라이트
cmux browser highlight <ref> --surface <ref>
```

### 요소의 소스 코드 찾기

1. `snapshot`으로 대상 요소 ref 확인
2. `get html <ref>`로 실제 HTML (클래스, 태그, 속성) 확인
3. `get url`로 현재 페이지 라우트 파악
4. 라우트에 대응하는 컴포넌트 디렉토리에서 태그/variant/텍스트로 Grep 검색

### 콘솔/에러 확인

```bash
# 브라우저 콘솔 로그 ([log], [warn], [error])
cmux browser console list --surface <ref>

# JS 에러 목록
cmux browser errors list --surface <ref>

# 지우기
cmux browser console clear --surface <ref>
cmux browser errors clear --surface <ref>
```

### 인터랙션

```bash
# snapshot의 ref 또는 CSS 셀렉터 사용
cmux browser click <ref|selector> --surface <ref>
cmux browser fill <ref|selector> "텍스트" --surface <ref>
cmux browser type <ref|selector> "텍스트" --surface <ref>    # 한 글자씩 타이핑
cmux browser press Enter --surface <ref>
cmux browser select <ref|selector> "value" --surface <ref>

# 페이지 이동
cmux browser navigate <url> --surface <ref>
cmux browser reload --surface <ref>
cmux browser back --surface <ref>
```

### 상태 관리

```bash
# 쿠키
cmux browser cookies get --all --surface <ref>
cmux browser cookies set --name "key" --value "val" --surface <ref>
cmux browser cookies clear --surface <ref>

# 스토리지
cmux browser storage local get --surface <ref>
cmux browser storage session get --surface <ref>
```

### JS 실행

```bash
cmux browser eval "document.title" --surface <ref>
cmux browser eval "JSON.stringify(localStorage)" --surface <ref>
```

### 조건 대기

```bash
cmux browser wait --selector "css" --surface <ref>
cmux browser wait --text "텍스트" --surface <ref>
cmux browser wait --url-contains "path" --surface <ref>
cmux browser wait --load-state complete --surface <ref>
```
