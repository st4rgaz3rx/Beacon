# Beacon — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Claude CLI 기반 시간 자동화를 관리하는 macOS Electron 데스크톱 앱 (Personal AI Agent Dashboard)

**Architecture:** Electron (Main: scheduler + CLI runner + session parser, Renderer: React SPA). Main process에서 node-cron으로 스케줄링, child_process.spawn으로 claude -p 실행. IPC는 contextBridge 패턴.

**Tech Stack:** Electron + Forge, React 19, Vite 7, Tailwind CSS 4, Radix UI, Lucide, node-cron, react-markdown

---

## Task 1: Project Scaffolding

**Files:**
- Create: `/Users/jieun/Documents/workspaces/Beacon/` (Electron Forge template)

**Step 1: Scaffold Electron Forge + Vite project**

```bash
cd /Users/jieun/Documents/workspaces
npx create-electron-app@latest Beacon --template=vite
cd Beacon
```

**Step 2: Install dependencies**

```bash
# React + rendering
npm install react react-dom react-router-dom @vitejs/plugin-react

# UI (Lighthouse-matching stack)
npm install @radix-ui/react-dialog @radix-ui/react-tabs @radix-ui/react-dropdown-menu @radix-ui/react-switch
npm install lucide-react clsx tailwind-merge date-fns
npm install class-variance-authority

# Tailwind CSS 4
npm install tailwindcss @tailwindcss/vite

# Main process
npm install node-cron uuid

# Markdown preview
npm install react-markdown remark-gfm

# DMG packaging
npm install --save-dev @electron-forge/maker-dmg
```

**Step 3: Verify it runs**

```bash
npm start
```

Expected: Electron window opens with default Vite template content.

---

## Task 2: Project Structure Setup

**Files:**
- Create: directory structure and config files

**Step 1: Create the directory structure**

```bash
mkdir -p src/main src/preload src/renderer/pages src/renderer/components src/renderer/lib
```

Target structure:
```
Beacon/
├── src/
│   ├── main/
│   │   ├── index.js          # Electron main entry
│   │   ├── tray.js            # Tray icon + menu
│   │   ├── scheduler.js       # node-cron wrapper
│   │   ├── runner.js          # claude CLI executor
│   │   ├── sessionParser.js   # JSONL preprocessor
│   │   ├── storage.js         # tasks.json + logs read/write
│   │   └── ipc.js             # IPC handlers registration
│   ├── preload/
│   │   └── index.js           # contextBridge API
│   ├── renderer/
│   │   ├── index.html
│   │   ├── index.jsx          # React entry
│   │   ├── App.jsx            # Router + layout
│   │   ├── index.css          # Tailwind import
│   │   ├── components/
│   │   │   ├── Sidebar.jsx
│   │   │   ├── StatusBar.jsx
│   │   │   └── ui/            # Radix wrappers (Button, Dialog, etc.)
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Tasks.jsx
│   │   │   ├── TaskEditor.jsx
│   │   │   ├── Logs.jsx
│   │   │   └── Preview.jsx
│   │   └── lib/
│   │       └── utils.js       # cn() helper
│   └── shared/
│       └── constants.js       # Shared constants
├── assets/
│   └── iconTemplate.png       # Tray icon (16x16, macOS template)
├── vite.main.config.mjs
├── vite.preload.config.mjs
├── vite.renderer.config.mjs
└── forge.config.js
```

**Step 2: Configure vite.renderer.config.mjs for React + Tailwind**

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

**Step 3: Create src/renderer/index.html**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Beacon</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="./index.jsx"></script>
  </body>
</html>
```

**Step 4: Create src/renderer/index.css**

```css
@import "tailwindcss";
```

**Step 5: Create src/renderer/lib/utils.js**

```javascript
import { clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs) {
  return twMerge(clsx(inputs));
}
```

**Step 6: Create src/shared/constants.js**

```javascript
import { join } from 'path';
import { homedir } from 'os';

export const BEACON_DIR = join(homedir(), '.beacon');
export const TASKS_FILE = join(BEACON_DIR, 'tasks.json');
export const LOGS_DIR = join(BEACON_DIR, 'logs');
export const CLAUDE_PROJECTS_DIR = join(homedir(), '.claude', 'projects');

export const WORK_LOG_BASE = '/Users/jieun/Library/Mobile Documents/iCloud~md~obsidian/Documents/Awesome-Vault/07-Projects/5NortDigital/Work-Log';

export const TASK_STATUS = {
  SUCCESS: 'success',
  ERROR: 'error',
  RUNNING: 'running',
};
```

**Step 7: Update forge.config.js for renderer entry**

Ensure `forge.config.js` renderer config points to `src/renderer/index.html`.

**Step 8: Verify**

```bash
npm start
```

Expected: Electron window opens (may be blank or basic React content).

---

## Task 3: Storage Layer (Main Process)

**Files:**
- Create: `src/main/storage.js`

**Step 1: Implement storage module**

```javascript
import { readFileSync, writeFileSync, mkdirSync, existsSync, readdirSync } from 'fs';
import { join } from 'path';
import { BEACON_DIR, TASKS_FILE, LOGS_DIR } from '../shared/constants.js';

function ensureDirs() {
  if (!existsSync(BEACON_DIR)) mkdirSync(BEACON_DIR, { recursive: true });
  if (!existsSync(LOGS_DIR)) mkdirSync(LOGS_DIR, { recursive: true });
}

export function loadTasks() {
  ensureDirs();
  if (!existsSync(TASKS_FILE)) {
    writeFileSync(TASKS_FILE, JSON.stringify({ tasks: [] }, null, 2));
    return [];
  }
  const data = JSON.parse(readFileSync(TASKS_FILE, 'utf-8'));
  return data.tasks || [];
}

export function saveTasks(tasks) {
  ensureDirs();
  writeFileSync(TASKS_FILE, JSON.stringify({ tasks }, null, 2));
}

export function saveLog(taskId, log) {
  const taskLogDir = join(LOGS_DIR, taskId);
  if (!existsSync(taskLogDir)) mkdirSync(taskLogDir, { recursive: true });
  const filename = `${log.startedAt.replace(/[:.]/g, '-')}.json`;
  writeFileSync(join(taskLogDir, filename), JSON.stringify(log, null, 2));
}

export function loadLogs(taskId) {
  const taskLogDir = join(LOGS_DIR, taskId);
  if (!existsSync(taskLogDir)) return [];
  return readdirSync(taskLogDir)
    .filter(f => f.endsWith('.json'))
    .map(f => JSON.parse(readFileSync(join(taskLogDir, f), 'utf-8')))
    .sort((a, b) => new Date(b.startedAt) - new Date(a.startedAt));
}

export function loadAllLogs() {
  ensureDirs();
  if (!existsSync(LOGS_DIR)) return [];
  return readdirSync(LOGS_DIR)
    .flatMap(taskId => loadLogs(taskId))
    .sort((a, b) => new Date(b.startedAt) - new Date(a.startedAt));
}
```

**Step 2: Verify** — will be tested via IPC in later tasks.

---

## Task 4: Session Parser (Main Process)

**Files:**
- Create: `src/main/sessionParser.js`

**Step 1: Implement session parser**

Reads all `~/.claude/projects/*/*.jsonl`, filters by date, extracts user/assistant messages.

```javascript
import { readdirSync, readFileSync, existsSync } from 'fs';
import { join } from 'path';
import { CLAUDE_PROJECTS_DIR } from '../shared/constants.js';

export function parseSessionsForDate(targetDate) {
  // targetDate: 'YYYY-MM-DD'
  const projects = [];

  if (!existsSync(CLAUDE_PROJECTS_DIR)) return projects;

  const projectDirs = readdirSync(CLAUDE_PROJECTS_DIR, { withFileTypes: true })
    .filter(d => d.isDirectory())
    .map(d => d.name);

  for (const projectDir of projectDirs) {
    const projectPath = join(CLAUDE_PROJECTS_DIR, projectDir);
    const jsonlFiles = readdirSync(projectPath)
      .filter(f => f.endsWith('.jsonl'));

    const sessions = [];

    for (const file of jsonlFiles) {
      const filePath = join(projectPath, file);
      const lines = readFileSync(filePath, 'utf-8').split('\n').filter(Boolean);

      const messages = [];
      let sessionDate = null;

      for (const line of lines) {
        try {
          const obj = JSON.parse(line);
          if (!obj.timestamp) continue;

          const msgDate = obj.timestamp.slice(0, 10); // 'YYYY-MM-DD'

          if (obj.type === 'user' || obj.type === 'assistant') {
            const msg = obj.message || {};
            const content = msg.content;

            let text = '';
            if (typeof content === 'string') {
              text = content;
            } else if (Array.isArray(content)) {
              text = content
                .filter(c => c.type === 'text')
                .map(c => c.text)
                .join('\n');
            }

            if (text && msgDate === targetDate) {
              if (!sessionDate) sessionDate = msgDate;
              messages.push({
                role: msg.role,
                text: text.slice(0, 500), // truncate per message
                timestamp: obj.timestamp,
              });
            }
          }
        } catch (e) {
          // skip malformed lines
        }
      }

      if (messages.length > 0) {
        sessions.push({
          sessionId: file.replace('.jsonl', ''),
          messageCount: messages.length,
          messages: messages.slice(0, 40), // cap messages per session
        });
      }
    }

    if (sessions.length > 0) {
      // Derive readable project name from dir name
      const projectName = projectDir
        .replace(/^-Users-jieun-/, '')
        .replace(/-/g, '/');

      projects.push({ project: projectName, sessions });
    }
  }

  return projects;
}

export function formatSessionsAsMarkdown(projects, targetDate) {
  let md = `# Claude Sessions — ${targetDate}\n\n`;

  for (const { project, sessions } of projects) {
    md += `## Project: ${project}\n\n`;
    md += `Sessions: ${sessions.length}\n\n`;

    for (const session of sessions) {
      md += `### Session ${session.sessionId.slice(0, 8)} (${session.messageCount} messages)\n\n`;
      for (const msg of session.messages) {
        const time = msg.timestamp.slice(11, 19);
        md += `**[${time}] ${msg.role}:** ${msg.text}\n\n`;
      }
    }
  }

  return md;
}
```

---

## Task 5: CLI Runner (Main Process)

**Files:**
- Create: `src/main/runner.js`

**Step 1: Implement claude CLI runner**

```javascript
import { spawn } from 'child_process';
import { v4 as uuidv4 } from 'uuid';
import { saveLog } from './storage.js';

export function runTask(task, inputText) {
  return new Promise((resolve) => {
    const logEntry = {
      id: uuidv4(),
      taskId: task.id,
      startedAt: new Date().toISOString(),
      finishedAt: null,
      status: 'running',
      stdout: '',
      stderr: '',
      exitCode: null,
      outputFiles: [],
    };

    const args = [
      '-p', task.prompt + '\n\n---\n\nSession Data:\n' + inputText,
      '--permission-mode', task.claudeArgs.permissionMode || 'bypassPermissions',
      '--model', task.claudeArgs.model || 'sonnet',
    ];

    if (task.claudeArgs.allowedTools?.length) {
      args.push('--allowed-tools', task.claudeArgs.allowedTools.join(','));
    }

    if (task.claudeArgs.maxBudgetUsd) {
      args.push('--max-budget-usd', String(task.claudeArgs.maxBudgetUsd));
    }

    const proc = spawn('claude', args, {
      cwd: task.workingDirectory || process.env.HOME,
      env: { ...process.env },
      shell: true,
    });

    proc.stdout.on('data', (data) => {
      logEntry.stdout += data.toString();
    });

    proc.stderr.on('data', (data) => {
      logEntry.stderr += data.toString();
    });

    proc.on('close', (code) => {
      logEntry.exitCode = code;
      logEntry.finishedAt = new Date().toISOString();
      logEntry.status = code === 0 ? 'success' : 'error';

      saveLog(task.id, logEntry);
      resolve(logEntry);
    });

    proc.on('error', (err) => {
      logEntry.stderr += err.message;
      logEntry.finishedAt = new Date().toISOString();
      logEntry.status = 'error';
      logEntry.exitCode = -1;

      saveLog(task.id, logEntry);
      resolve(logEntry);
    });
  });
}
```

---

## Task 6: Scheduler (Main Process)

**Files:**
- Create: `src/main/scheduler.js`

**Step 1: Implement scheduler with node-cron**

```javascript
import cron from 'node-cron';
import { format, subDays, startOfWeek, endOfWeek, startOfMonth, subMonths } from 'date-fns';
import { loadTasks, saveTasks } from './storage.js';
import { parseSessionsForDate, formatSessionsAsMarkdown } from './sessionParser.js';
import { runTask } from './runner.js';

const activeJobs = new Map(); // taskId -> cron.ScheduledTask

export function startScheduler(onTaskComplete) {
  const tasks = loadTasks();
  for (const task of tasks) {
    if (task.enabled) {
      scheduleTask(task, onTaskComplete);
    }
  }
}

export function scheduleTask(task, onTaskComplete) {
  if (activeJobs.has(task.id)) {
    activeJobs.get(task.id).stop();
  }

  if (!cron.validate(task.schedule)) {
    console.error(`Invalid cron: ${task.schedule} for task ${task.name}`);
    return;
  }

  const job = cron.schedule(task.schedule, async () => {
    console.log(`[Beacon] Running task: ${task.name}`);

    // Prepare input based on task type
    let inputText = '';
    if (task.sessionParserConfig) {
      const cfg = task.sessionParserConfig;
      if (cfg.type === 'yesterday') {
        const yesterday = format(subDays(new Date(), 1), 'yyyy-MM-dd');
        const projects = parseSessionsForDate(yesterday);
        inputText = formatSessionsAsMarkdown(projects, yesterday);
      }
      // weekly/monthly tasks read existing .md files via the prompt
    }

    const logEntry = await runTask(task, inputText);

    // Update task lastRun
    const tasks = loadTasks();
    const idx = tasks.findIndex(t => t.id === task.id);
    if (idx !== -1) {
      tasks[idx].lastRunAt = logEntry.startedAt;
      tasks[idx].lastStatus = logEntry.status;
      saveTasks(tasks);
    }

    if (onTaskComplete) onTaskComplete(task, logEntry);
  });

  activeJobs.set(task.id, job);
}

export function unscheduleTask(taskId) {
  if (activeJobs.has(taskId)) {
    activeJobs.get(taskId).stop();
    activeJobs.delete(taskId);
  }
}

export function stopAll() {
  for (const [, job] of activeJobs) {
    job.stop();
  }
  activeJobs.clear();
}

export function getNextRun(tasks) {
  // Returns the task with the soonest next run
  // node-cron doesn't expose next run time natively,
  // so we compute from cron expression with date-fns
  return tasks.filter(t => t.enabled).sort((a, b) => {
    return (a.lastRunAt || '') > (b.lastRunAt || '') ? 1 : -1;
  })[0] || null;
}
```

---

## Task 7: Tray Icon + Notifications (Main Process)

**Files:**
- Create: `src/main/tray.js`
- Create: `assets/iconTemplate.png` (16x16 monochrome PNG for macOS menu bar)

**Step 1: Implement tray**

```javascript
import { Tray, Menu, Notification, nativeImage } from 'electron';
import { join } from 'path';

let tray = null;

export function createTray(mainWindow) {
  // macOS template image (auto dark/light mode)
  const iconPath = join(__dirname, '../../assets/iconTemplate.png');
  tray = new Tray(iconPath);

  const contextMenu = Menu.buildFromTemplate([
    {
      label: 'Open Beacon',
      click: () => mainWindow.show(),
    },
    { type: 'separator' },
    {
      label: 'Quit',
      click: () => {
        mainWindow.destroy();
        const { app } = require('electron');
        app.quit();
      },
    },
  ]);

  tray.setToolTip('Beacon — AI Agent Dashboard');
  tray.setContextMenu(contextMenu);

  tray.on('click', () => {
    mainWindow.isVisible() ? mainWindow.hide() : mainWindow.show();
  });

  return tray;
}

export function sendNotification(title, body) {
  if (Notification.isSupported()) {
    const notification = new Notification({
      title,
      body,
      sound: 'Glass',
    });
    notification.show();
  }
}
```

---

## Task 8: IPC Bridge (Preload + Main)

**Files:**
- Create: `src/preload/index.js`
- Create: `src/main/ipc.js`

**Step 1: Implement preload (contextBridge)**

```javascript
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('beacon', {
  // Tasks
  getTasks: () => ipcRenderer.invoke('tasks:getAll'),
  saveTask: (task) => ipcRenderer.invoke('tasks:save', task),
  deleteTask: (id) => ipcRenderer.invoke('tasks:delete', id),
  toggleTask: (id, enabled) => ipcRenderer.invoke('tasks:toggle', id, enabled),
  runTaskNow: (id) => ipcRenderer.invoke('tasks:runNow', id),

  // Logs
  getLogs: (taskId) => ipcRenderer.invoke('logs:get', taskId),
  getAllLogs: () => ipcRenderer.invoke('logs:getAll'),

  // Preview
  readFile: (filePath) => ipcRenderer.invoke('fs:readFile', filePath),
  listFiles: (dirPath) => ipcRenderer.invoke('fs:listFiles', dirPath),

  // Events from main → renderer
  onTaskComplete: (callback) => {
    ipcRenderer.on('task:complete', (_, data) => callback(data));
  },
});
```

**Step 2: Implement IPC handlers (main)**

```javascript
import { ipcMain } from 'electron';
import { readFileSync, readdirSync, existsSync } from 'fs';
import { join } from 'path';
import { v4 as uuidv4 } from 'uuid';
import { loadTasks, saveTasks, loadLogs, loadAllLogs } from './storage.js';
import { scheduleTask, unscheduleTask } from './scheduler.js';
import { parseSessionsForDate, formatSessionsAsMarkdown } from './sessionParser.js';
import { runTask } from './runner.js';
import { format, subDays } from 'date-fns';

export function registerIpcHandlers(onTaskComplete) {
  // Tasks
  ipcMain.handle('tasks:getAll', () => loadTasks());

  ipcMain.handle('tasks:save', (_, task) => {
    const tasks = loadTasks();
    const idx = tasks.findIndex(t => t.id === task.id);
    if (idx === -1) {
      task.id = task.id || uuidv4();
      task.createdAt = new Date().toISOString();
      tasks.push(task);
    } else {
      tasks[idx] = { ...tasks[idx], ...task };
    }
    saveTasks(tasks);
    if (task.enabled) {
      scheduleTask(task, onTaskComplete);
    } else {
      unscheduleTask(task.id);
    }
    return tasks;
  });

  ipcMain.handle('tasks:delete', (_, id) => {
    unscheduleTask(id);
    const tasks = loadTasks().filter(t => t.id !== id);
    saveTasks(tasks);
    return tasks;
  });

  ipcMain.handle('tasks:toggle', (_, id, enabled) => {
    const tasks = loadTasks();
    const task = tasks.find(t => t.id === id);
    if (task) {
      task.enabled = enabled;
      saveTasks(tasks);
      if (enabled) {
        scheduleTask(task, onTaskComplete);
      } else {
        unscheduleTask(id);
      }
    }
    return tasks;
  });

  ipcMain.handle('tasks:runNow', async (_, id) => {
    const tasks = loadTasks();
    const task = tasks.find(t => t.id === id);
    if (!task) return null;

    let inputText = '';
    if (task.sessionParserConfig?.type === 'yesterday') {
      const yesterday = format(subDays(new Date(), 1), 'yyyy-MM-dd');
      const projects = parseSessionsForDate(yesterday);
      inputText = formatSessionsAsMarkdown(projects, yesterday);
    }

    const logEntry = await runTask(task, inputText);

    // Update task
    task.lastRunAt = logEntry.startedAt;
    task.lastStatus = logEntry.status;
    saveTasks(tasks);

    return logEntry;
  });

  // Logs
  ipcMain.handle('logs:get', (_, taskId) => loadLogs(taskId));
  ipcMain.handle('logs:getAll', () => loadAllLogs());

  // File system (for preview)
  ipcMain.handle('fs:readFile', (_, filePath) => {
    if (!existsSync(filePath)) return null;
    return readFileSync(filePath, 'utf-8');
  });

  ipcMain.handle('fs:listFiles', (_, dirPath) => {
    if (!existsSync(dirPath)) return [];
    return readdirSync(dirPath)
      .filter(f => f.endsWith('.md'))
      .sort()
      .reverse()
      .slice(0, 20);
  });
}
```

---

## Task 9: Main Process Entry

**Files:**
- Modify: `src/main/index.js`

**Step 1: Wire everything together**

```javascript
import { app, BrowserWindow } from 'electron';
import { join } from 'path';
import { createTray, sendNotification } from './tray.js';
import { startScheduler } from './scheduler.js';
import { registerIpcHandlers } from './ipc.js';

let mainWindow;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 960,
    height: 680,
    titleBarStyle: 'hiddenInset',
    webPreferences: {
      preload: join(__dirname, '../preload/index.js'),
      contextIsolation: true,
      nodeIntegration: false,
    },
  });

  // In dev, Forge serves via Vite dev server
  if (MAIN_WINDOW_VITE_DEV_SERVER_URL) {
    mainWindow.loadURL(MAIN_WINDOW_VITE_DEV_SERVER_URL);
  } else {
    mainWindow.loadFile(
      join(__dirname, `../renderer/${MAIN_WINDOW_VITE_NAME}/index.html`)
    );
  }

  // Hide instead of close
  mainWindow.on('close', (e) => {
    if (!app.isQuitting) {
      e.preventDefault();
      mainWindow.hide();
    }
  });
}

app.whenReady().then(() => {
  createWindow();
  createTray(mainWindow);

  const onTaskComplete = (task, logEntry) => {
    const status = logEntry.status === 'success' ? '✓' : '✗';
    sendNotification(
      `${status} ${task.name}`,
      logEntry.status === 'success'
        ? `완료 (${Math.round((new Date(logEntry.finishedAt) - new Date(logEntry.startedAt)) / 1000)}s)`
        : `에러: ${logEntry.stderr.slice(0, 100)}`
    );
    mainWindow.webContents.send('task:complete', { task, logEntry });
  };

  registerIpcHandlers(onTaskComplete);
  startScheduler(onTaskComplete);
});

app.on('before-quit', () => {
  app.isQuitting = true;
});

app.on('window-all-closed', () => {
  // Don't quit — stay in tray
});

app.on('activate', () => {
  mainWindow.show();
});
```

---

## Task 10: React App Shell (Renderer)

**Files:**
- Create: `src/renderer/index.jsx`
- Create: `src/renderer/App.jsx`
- Create: `src/renderer/components/Sidebar.jsx`
- Create: `src/renderer/components/StatusBar.jsx`

**Step 1: Create React entry**

```jsx
// src/renderer/index.jsx
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import './index.css';

createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
```

**Step 2: Create App with layout**

```jsx
// src/renderer/App.jsx
import { Routes, Route } from 'react-router-dom';
import Sidebar from './components/Sidebar';
import StatusBar from './components/StatusBar';
import Dashboard from './pages/Dashboard';
import Tasks from './pages/Tasks';
import TaskEditor from './pages/TaskEditor';
import Logs from './pages/Logs';
import Preview from './pages/Preview';

export default function App() {
  return (
    <div className="flex h-screen bg-zinc-950 text-zinc-100">
      <Sidebar />
      <div className="flex flex-col flex-1 overflow-hidden">
        <main className="flex-1 overflow-y-auto p-6">
          <Routes>
            <Route path="/" element={<Dashboard />} />
            <Route path="/tasks" element={<Tasks />} />
            <Route path="/tasks/:id" element={<TaskEditor />} />
            <Route path="/tasks/new" element={<TaskEditor />} />
            <Route path="/logs" element={<Logs />} />
            <Route path="/preview" element={<Preview />} />
          </Routes>
        </main>
        <StatusBar />
      </div>
    </div>
  );
}
```

**Step 3: Create Sidebar**

```jsx
// src/renderer/components/Sidebar.jsx
import { NavLink } from 'react-router-dom';
import { LayoutDashboard, ListTodo, ScrollText, Eye } from 'lucide-react';
import { cn } from '../lib/utils';

const links = [
  { to: '/', icon: LayoutDashboard, label: 'Dashboard' },
  { to: '/tasks', icon: ListTodo, label: 'Tasks' },
  { to: '/logs', icon: ScrollText, label: 'Logs' },
  { to: '/preview', icon: Eye, label: 'Preview' },
];

export default function Sidebar() {
  return (
    <nav className="w-48 border-r border-zinc-800 p-4 flex flex-col gap-1">
      <h1 className="text-lg font-bold mb-6 px-2">Beacon</h1>
      {links.map(({ to, icon: Icon, label }) => (
        <NavLink
          key={to}
          to={to}
          className={({ isActive }) =>
            cn(
              'flex items-center gap-3 px-3 py-2 rounded-lg text-sm transition-colors',
              isActive
                ? 'bg-zinc-800 text-zinc-100'
                : 'text-zinc-400 hover:text-zinc-100 hover:bg-zinc-800/50'
            )
          }
        >
          <Icon size={18} />
          {label}
        </NavLink>
      ))}
    </nav>
  );
}
```

**Step 4: Create StatusBar**

```jsx
// src/renderer/components/StatusBar.jsx
import { useEffect, useState } from 'react';
import { Play } from 'lucide-react';

export default function StatusBar() {
  const [tasks, setTasks] = useState([]);

  useEffect(() => {
    window.beacon.getTasks().then(setTasks);
  }, []);

  const enabledCount = tasks.filter(t => t.enabled).length;

  return (
    <div className="h-10 border-t border-zinc-800 px-4 flex items-center justify-between text-xs text-zinc-500">
      <span>{enabledCount} active tasks</span>
      <button
        className="flex items-center gap-1 text-zinc-400 hover:text-zinc-100 transition-colors"
        onClick={() => {/* TODO: run next task */}}
      >
        <Play size={12} />
        Run Now
      </button>
    </div>
  );
}
```

**Step 5: Verify**

```bash
npm start
```

Expected: Electron window with sidebar navigation and dark theme.

---

## Task 11: Dashboard Page

**Files:**
- Create: `src/renderer/pages/Dashboard.jsx`

```jsx
import { useEffect, useState } from 'react';
import { format } from 'date-fns';
import { CheckCircle, XCircle, Clock, Zap } from 'lucide-react';

export default function Dashboard() {
  const [tasks, setTasks] = useState([]);
  const [logs, setLogs] = useState([]);

  useEffect(() => {
    window.beacon.getTasks().then(setTasks);
    window.beacon.getAllLogs().then(setLogs);

    window.beacon.onTaskComplete(() => {
      window.beacon.getTasks().then(setTasks);
      window.beacon.getAllLogs().then(setLogs);
    });
  }, []);

  const todayLogs = logs.filter(
    l => l.startedAt?.slice(0, 10) === format(new Date(), 'yyyy-MM-dd')
  );
  const successCount = todayLogs.filter(l => l.status === 'success').length;
  const errorCount = todayLogs.filter(l => l.status === 'error').length;

  return (
    <div>
      <h2 className="text-2xl font-bold mb-6">Dashboard</h2>

      <div className="grid grid-cols-3 gap-4 mb-8">
        <Card icon={Zap} label="Active Tasks" value={tasks.filter(t => t.enabled).length} />
        <Card icon={CheckCircle} label="Today's Runs" value={`${successCount} ✓  ${errorCount} ✗`} />
        <Card icon={Clock} label="Total Tasks" value={tasks.length} />
      </div>

      <h3 className="text-lg font-semibold mb-3">Recent Executions</h3>
      <div className="space-y-2">
        {logs.slice(0, 10).map(log => {
          const task = tasks.find(t => t.id === log.taskId);
          return (
            <div key={log.id} className="flex items-center gap-3 px-4 py-3 bg-zinc-900 rounded-lg">
              {log.status === 'success'
                ? <CheckCircle size={16} className="text-green-500" />
                : <XCircle size={16} className="text-red-500" />
              }
              <span className="flex-1 text-sm">{task?.name || log.taskId}</span>
              <span className="text-xs text-zinc-500">
                {log.startedAt ? format(new Date(log.startedAt), 'MM/dd HH:mm') : ''}
              </span>
              <span className="text-xs text-zinc-500">
                {log.finishedAt && log.startedAt
                  ? `${Math.round((new Date(log.finishedAt) - new Date(log.startedAt)) / 1000)}s`
                  : ''}
              </span>
            </div>
          );
        })}
        {logs.length === 0 && (
          <p className="text-zinc-500 text-sm">No executions yet.</p>
        )}
      </div>
    </div>
  );
}

function Card({ icon: Icon, label, value }) {
  return (
    <div className="bg-zinc-900 rounded-lg p-4">
      <div className="flex items-center gap-2 text-zinc-400 text-xs mb-2">
        <Icon size={14} />
        {label}
      </div>
      <div className="text-xl font-bold">{value}</div>
    </div>
  );
}
```

---

## Task 12: Tasks Page + Editor

**Files:**
- Create: `src/renderer/pages/Tasks.jsx`
- Create: `src/renderer/pages/TaskEditor.jsx`

These are the CRUD pages for managing tasks. Tasks.jsx shows the list with toggle/run/delete. TaskEditor.jsx is a form for creating/editing tasks with fields for name, schedule (cron), prompt, working directory, claude args, and output directory.

Implementation: Standard React forms with `window.beacon.saveTask()`, `window.beacon.deleteTask()`, etc. Use Radix Switch for enable/disable toggle. Use Radix Dialog for delete confirmation.

---

## Task 13: Logs + Preview Pages

**Files:**
- Create: `src/renderer/pages/Logs.jsx`
- Create: `src/renderer/pages/Preview.jsx`

Logs.jsx: Table of execution logs with expandable stdout/stderr.
Preview.jsx: Lists .md files from outputDir, renders selected file with react-markdown + remark-gfm.

---

## Task 14: Preset Tasks (Daily, Weekly, Monthly)

**Files:**
- Modify: `src/main/storage.js` — seed default tasks on first run

**Step 1: Add seed function**

On first launch (tasks.json doesn't exist), create 3 preset tasks with prompts that:
1. Reference the obsidian-action-items skill design
2. Use the daily/weekly/monthly note templates
3. Write to the correct Work-Log subdirectories

Daily Note prompt (key excerpt):
```
Read the session data below. Generate a daily work log in markdown.

Output file: {WORK_LOG_BASE}/Daily/YYYY-MM-DD.md

Use this frontmatter:
---
type: daily
project: 5n
week: YYYY-WNN
issues_touched: []
prs_merged: []
prs_created: []
key_wins: "..."
---

IMPORTANT: For any action items, follow-ups, or TODOs, add [act:: category] tags:
- [act:: feature] for feature ideas
- [act:: question] for items needing CTO/team confirmation
- [act:: tech-debt] for code cleanup tasks
- [act:: design] for pending design decisions
- [act:: study] for learning items

Write the file using the Write tool.
```

Weekly/Monthly prompts similarly read existing daily/weekly notes and aggregate.

---

## Task 15: Tray Icon Asset + DMG Packaging

**Files:**
- Create: `assets/iconTemplate.png` (16x16 template image)
- Modify: `forge.config.js` — add DMG maker

**Step 1: Add DMG maker to forge.config.js**

```javascript
makers: [
  {
    name: '@electron-forge/maker-dmg',
    config: {
      format: 'ULFO',
    },
  },
],
```

**Step 2: Build**

```bash
npm run make
```

Expected: `.dmg` file in `out/make/` directory.

---

## Verification

1. `npm start` — 앱 실행, 사이드바 네비게이션 동작
2. Tasks 페이지에서 Daily Note 프리셋 확인
3. [Run Now] 클릭 → claude -p 실행 → 로그 생성
4. Work-Log/Daily/ 에 .md 파일 생성 확인
5. Preview 페이지에서 마크다운 렌더링 확인
6. 창 닫기 → 트레이에서 계속 실행 확인
7. macOS 알림 표시 확인
8. `npm run make` → .dmg 생성 확인
