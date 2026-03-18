# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build

**소스 파일은 `index.html` 내 `<script type="text/babel">` 블록** (또는 별도 `.jsx` 파일)이다. 수정 후 반드시 아래 명령으로 `app.js`를 재생성해야 Chrome 확장이 최신 코드를 반영한다.

```bash
# JSX → app.js 컴파일 (index.html의 <script> 블록이 이미 분리된 경우)
node -e "
const babel = require('./node_modules/@babel/core');
const fs = require('fs');
const src = fs.readFileSync('_raw.jsx', 'utf8');
const result = babel.transformSync(src, {
  presets: [
    ['./node_modules/@babel/preset-env', {targets:{chrome:'120'}, modules:false}],
    ['./node_modules/@babel/preset-react', {runtime:'classic'}]
  ]
});
fs.writeFileSync('app.js', result.code);
"
```

**실제 편집 워크플로:**
1. `index.html` 안의 JSX를 수정
2. `sed -n '291,1310p' index.html > _raw.jsx` (줄 번호는 `<script src="app.js">` 태그 기준으로 변동될 수 있음 — `grep -n "text/babel\|</script>" index.html` 로 확인)
3. 위 빌드 명령 실행 → `app.js` 갱신
4. Chrome에서 `chrome://extensions` → 확장 새로고침 버튼 클릭

> `react.js` / `react-dom.js`는 React 18 production UMD 빌드. CDN에서 재다운로드 시: `curl -sL https://unpkg.com/react@18/umd/react.production.min.js -o react.js`

## 아키텍처

단일 파일 앱(`index.html` + 컴파일된 `app.js`). 별도 라우터/번들러 없음.

### 데이터 흐름

```
localStorage (flowtask_v2)
    ↕ Storage.load() / Storage.save()
useAppState() — 단일 전역 훅
    ↓ data, actions
App (root)
    ├── Header
    ├── CalendarView
    ├── DayView → TaskCard → FollowupPreview
    └── RulesView
```

- **모든 상태는 `useAppState()`** 하나에서 관리. `data = { tasks[], templates[], reminder }` 구조.
- `data`가 바뀔 때마다 `useEffect`로 `localStorage`에 자동 저장.

### 핵심 로직 모듈 (순수 객체)

| 모듈 | 역할 |
|------|------|
| `Storage` | localStorage 직렬화/역직렬화 |
| `D` (DateUtils) | 날짜 문자열 (`YYYY-MM-DD`) 연산 |
| `Pattern` | `000` 자리표시자 패턴 매칭 (예: `"000에 이력서 보내기"` → noun 추출) |
| `TaskLogic` | 태스크 생성 (순수 팩토리) |
| `FollowupLogic` | 완료 시 후속 일정 자동 생성 — **오직 `toggleTask` 내에서만 호출** |

### 후속 규칙(000 패턴) 흐름

1. 할 일 추가 시 `Pattern.find(title, templates)` → 매칭되면 `SuggestPopup` 표시
2. 수락 시 `type:'followup'` + `followupRule` 포함 태스크 저장 & `templates`에도 패턴 자동 저장
3. 완료(체크) 시 `FollowupLogic.generate()` → 자식 태스크 생성, `parentTaskId` 연결
4. `RulesView`는 읽기 전용 — 규칙은 할 일 추가 시 자동 감지·저장, 삭제만 가능

### CSS

`index.html` `<style>` 블록에 전체 CSS 인라인. CSS 변수(`--accent`, `--green` 등)로 색상 통일. 컴포넌트별 클래스 prefix: `.task-*`, `.cal-*`, `.template-*`, `.fpi-*`(followup preview item).
