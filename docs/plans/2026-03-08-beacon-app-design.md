# Beacon — Personal AI Agent Dashboard

## Context

Claude Code 세션 기록을 기반으로 daily/weekly/monthly note를 자동 생성하고, 향후 다양한 시간 기반 자동화 태스크를 등록/관리할 수 있는 macOS 데스크톱 앱.

## Architecture

```
Beacon (Electron App)
├── Main Process
│   ├── Scheduler (node-cron)
│   ├── CLI Runner (child_process.spawn → claude -p)
│   ├── Session Parser (JSONL → condensed summary)
│   ├── Tray Icon (메뉴바 상주)
│   └── Notifier (macOS Notification)
├── Renderer (React SPA)
│   ├── Dashboard (요약 카드 + 최근 실행)
│   ├── Tasks (CRUD, 활성/비활성, Run Now)
│   ├── Logs (실행 이력, stdout/stderr)
│   └── Preview (마크다운 렌더링)
└── Storage
    ├── ~/.beacon/tasks.json
    └── ~/.beacon/logs/{taskId}/{timestamp}.json
```

IPC: Electron ipcMain/ipcRenderer로 Main ↔ Renderer 통신.

## Tech Stack

| 영역 | 기술 |
|------|------|
| Framework | Electron + React 19 |
| Language | JavaScript (no TypeScript) |
| Build | Vite 7 + @electron-forge/cli |
| Styling | Tailwind CSS 4 |
| UI Components | Radix UI (Dialog, Tabs, Dropdown) |
| Icons | Lucide React |
| Utils | clsx, tailwind-merge, date-fns |
| Routing | react-router-dom 7 |
| Scheduler | node-cron |
| Markdown Preview | react-markdown + remark-gfm |
| IDs | uuid |
| Packaging | electron-forge (.dmg) |

## Data Models

### Task (tasks.json)

```json
{
  "id": "uuid",
  "name": "Daily Note",
  "enabled": true,
  "schedule": "3 9 * * *",
  "prompt": "...",
  "workingDirectory": "/Users/jieun/Documents/workspaces/Lighthouse",
  "claudeArgs": {
    "model": "sonnet",
    "permissionMode": "bypassPermissions",
    "allowedTools": ["Read", "Write", "Bash", "Glob", "Grep"],
    "maxBudgetUsd": 0.50
  },
  "outputDir": ".../Work-Log/Daily/",
  "createdAt": "2026-03-08T09:00:00Z",
  "lastRunAt": null,
  "lastStatus": null
}
```

### Execution Log (logs/{taskId}/{timestamp}.json)

```json
{
  "id": "uuid",
  "taskId": "uuid",
  "startedAt": "2026-03-08T09:03:00Z",
  "finishedAt": "2026-03-08T09:03:45Z",
  "status": "success",
  "stdout": "...",
  "stderr": "",
  "exitCode": 0,
  "outputFiles": ["2026-03-08.md"]
}
```

## Session Parser (전처리)

Main process에서 Claude 호출 전 JSONL 세션 파일을 전처리:

1. `~/.claude/projects/*/*.jsonl` 전체 스캔
2. 내부 timestamp 기준 어제(또는 해당 기간) 세션 필터
3. user/assistant text만 추출 (thinking, tool_use 제외)
4. 프로젝트별 그룹핑
5. `/tmp/beacon-sessions-{date}.md`로 저장
6. Claude -p 프롬프트에서 이 파일을 참조

## Execution Flow

```
Scheduler 트리거 → Session Parser → claude -p 실행
→ stdout/exit code 캡처 → 로그 저장 → macOS Notification
```

claude CLI 호출:
```bash
claude -p "프롬프트" \
  --permission-mode bypassPermissions \
  --allowed-tools "Read,Write,Bash,Glob,Grep" \
  --model sonnet \
  --max-budget-usd 0.50
```

## UI Pages

1. **Dashboard** — Active Tasks 수, Today's Runs (성공/실패), Next Run 카운트다운, 최근 실행 목록
2. **Tasks** — 태스크 목록, 생성/편집 폼, 활성/비활성 토글, [Run Now] 버튼
3. **Logs** — 태스크별 실행 이력 테이블, 클릭 시 stdout/stderr 상세
4. **Preview** — outputDir의 최근 .md 파일 마크다운 렌더링

사이드바 네비게이션, 하단 상태바 (다음 실행 카운트다운 + Run Now).

## Preset Tasks

| 태스크 | 스케줄 | 입력 | 출력 |
|--------|--------|------|------|
| Daily Note | 매일 9:03 AM | 어제 Claude 세션 전체 | Work-Log/Daily/YYYY-MM-DD.md |
| Weekly Report | 토 9:07 AM | 해당 주 Daily Notes | Work-Log/Weekly/YYYY-WNN.md |
| Monthly Report | 매월 1일 9:11 AM | 해당 월 Weekly Reports | Work-Log/Monthly/YYYY-MM.md |

각 프롬프트에 obsidian-action-items skill 활용 명시 → `[act:: category]` 자동 적용.

## Skill Integration

Claude CLI 호출 시 `--append-system-prompt`로 skill 내용을 주입하거나,
working directory의 CLAUDE.md에서 skill이 자동 발견되도록 설정.
obsidian-action-items skill 경로: `~/.claude/skills/obsidian-action-items/SKILL.md`

## Output Location

모든 생성 파일:
`/Users/jieun/Library/Mobile Documents/iCloud~md~obsidian/Documents/Awesome-Vault/07-Projects/5NortDigital/Work-Log/`
