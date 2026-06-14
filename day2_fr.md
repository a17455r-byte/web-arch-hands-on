# Day 2：task-spaを自分で作る（フロントエンジニアトラック）

> **対象：** フロントエンジニアトラック  
> **所要時間：** 約7時間  
> **前提：** Day 1修了、JavaScript基礎（変数・関数・非同期）あり、React基礎（コンポーネント・useState）あり

---

## このセッションで学ぶこと

- React + Viteでプロジェクトをゼロから作成できる
- ルーティング・認証・API通信・状態管理の仕組みを自分の手で実装する
- task-apiと接続して、実際に動くTODOアプリを完成させる

---

## タイムライン

| 時間 | 内容 |
|---|---|
| 9:00〜10:00 | 1. 完成コードを読んで全体像を把握する |
| 10:15〜11:15 | 2. プロジェクト作成とルーティング |
| 11:15〜12:15 | 3. LoginPageを実装する |
| 13:15〜14:15 | 4. PrivateRouteを実装する |
| 14:30〜16:30 | 5. TaskPageを実装する |
| 16:30〜17:00 | 6. 動作確認 |

---

## 進め方のルール

- 完成コード（`task-spa`フォルダ）はいつでも参照してOKです
- ただし、コピー&ペーストより**読んで理解してから自分で書く**方が身につきます
- 詰まったら「なぜこう書くのか」を考えながら完成コードを参照してください

---

---

# 1. 完成コードを読んで全体像を把握する

実装を始める前に、完成コードの構造を把握します。料理でいえば「作り始める前にレシピ全体を読む」感覚です。

## ファイル構成

`task-spa/src` の中を確認してください。

```
src/
├── main.tsx               ← アプリの起動点
├── App.tsx                ← ルーティングの設定
├── api/
│   └── client.ts          ← API通信の設定（JWTの自動付与）
├── types/
│   └── index.ts           ← 型定義
├── components/
│   └── PrivateRoute.tsx   ← 未ログイン時のアクセスガード
└── pages/
    ├── LoginPage.tsx      ← ログイン画面
    └── TaskPage.tsx       ← タスク一覧画面
```

今日作るのはこの6ファイルです。

---

## 各ファイルを読む

以下の順番でファイルを開き、「このコードは何をしているか」を自分の言葉でメモしてください。

---

**① types/index.ts**

```typescript
export type Task = {
  id: number;
  title: string;
  completed: boolean;
};
```

```
このファイルは何をしていますか？

______________________________
```

---

**② api/client.ts**

```typescript
import axios, { InternalAxiosRequestConfig } from 'axios';

const client = axios.create({
  baseURL: 'http://localhost:8080',
});

client.interceptors.request.use((config: InternalAxiosRequestConfig) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

export default client;
```

`interceptors.request.use` は**リクエストを送る前に自動で処理を挟む仕組み**です。  
localStorageからJWTを取り出して、AuthorizationヘッダーにセットしてからAPIを呼びます。

Day 2（QA）でPostmanに手動でAuthorizationヘッダーをセットしていた処理を、コードで自動化したイメージです。

```
このファイルは何をしていますか？

______________________________
```

---

**③ components/PrivateRoute.tsx**

```typescript
function PrivateRoute({ children }: { children: React.ReactNode }) {
  const token = localStorage.getItem('token')
  if (!token) {
    return <Navigate to="/login" />
  }
  return <>{children}</>
}
```

`children` というpropsに、このコンポーネントで囲まれた中身（子コンポーネント）が渡されます。

```
このコンポーネントは何をしていますか？

______________________________
```

---

**④ App.tsx**

```typescript
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/tasks" element={
          <PrivateRoute>
            <TaskPage />
          </PrivateRoute>
        } />
        <Route path="*" element={<Navigate to="/login" />} />
      </Routes>
    </BrowserRouter>
  )
}
```

```
path="*" は何を意味していますか？

______________________________
```

---

---

# 2. プロジェクト作成とルーティング

## Viteでプロジェクトを作成する

ターミナルで実行してください。

```bash
npm create vite@latest my-todo-spa -- --template react-ts
cd my-todo-spa
npm install
```

`react-ts` はReact + TypeScriptのテンプレートです。

---

## 必要なパッケージを追加する

```bash
npm install react-router-dom @tanstack/react-query axios
```

| パッケージ | 役割 |
|---|---|
| `react-router-dom` | URLと画面の対応を管理する（ルーティング） |
| `@tanstack/react-query` | APIから取得したデータを管理する |
| `axios` | APIと通信するためのHTTPクライアント |

---

## 不要なファイルを削除・整理する

- `src/App.css` → 削除
- `src/assets/react.svg` → 削除
- `public/vite.svg` → 削除
- `src/index.css` → 中身を空にする（ファイルは残す）

---

## 型定義ファイルを作る

`src/types/index.ts` を新規作成する。

```typescript
export type Task = {
  id: number;
  title: string;
  completed: boolean;
};
```

> TypeScriptでは扱うデータの形を型として定義します。この型を定義しておくことで、間違った使い方をしたときにエディタが教えてくれます。

---

## APIクライアントを作る

`src/api/client.ts` を新規作成する。

```typescript
import axios, { InternalAxiosRequestConfig } from 'axios';

const client = axios.create({
  baseURL: 'http://localhost:8080',
});

client.interceptors.request.use((config: InternalAxiosRequestConfig) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

export default client;
```

---

## main.tsxを修正する

`src/main.tsx` を以下のように書き換える。

```typescript
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import './index.css'
import App from './App.tsx'

const queryClient = new QueryClient()

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </StrictMode>,
)
```

> `QueryClientProvider` でアプリ全体を囲むことで、どのコンポーネントからでもTanStack Queryが使えるようになります。

---

## App.tsxを書く

`src/App.tsx` を書き換える。ページコンポーネントはまだないので、仮のdivで代用します。

```typescript
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom'

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<div>ログインページ（後で作る）</div>} />
        <Route path="/tasks" element={<div>タスクページ（後で作る）</div>} />
        <Route path="*" element={<Navigate to="/login" />} />
      </Routes>
    </BrowserRouter>
  )
}

export default App
```

---

## 動作確認

```bash
npm run dev
```

- [ ] `http://localhost:5173/login` でdivが表示される
- [ ] `http://localhost:5173/tasks` でdivが表示される
- [ ] `http://localhost:5173/abc` で `/login` にリダイレクトされる

---

---

# 3. LoginPageを実装する

`src/pages/` フォルダを作成し、`LoginPage.tsx` を新規作成します。

## ステップ1：まず構造だけ書く

```typescript
function LoginPage() {
  return (
    <form>
      <input placeholder="email" />
      <input type="password" placeholder="password" />
      <button type="submit">ログイン</button>
    </form>
  )
}

export default LoginPage
```

App.tsxのimportを更新します：

```typescript
import LoginPage from './pages/LoginPage'
// ...
<Route path="/login" element={<LoginPage />} />
```

ブラウザで `/login` にフォームが表示されることを確認してください。

---

## ステップ2：useStateでフォームの状態を管理する

入力内容を管理するために `useState` を追加します。

```typescript
import { useState } from 'react'

function LoginPage() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')

  return (
    <form>
      <input
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="email"
      />
      <input
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
        placeholder="password"
      />
      <button type="submit">ログイン</button>
    </form>
  )
}
```

> `value={email}` と `onChange={e => setEmail(e.target.value)}` を両方書くことで、inputの内容とstateが常に同期します。これを**制御コンポーネント**と言います。

---

## ステップ3：ログイン処理を実装する

```typescript
import { useState } from 'react'
import { useNavigate } from 'react-router-dom'
import client from '../api/client'

function LoginPage() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const navigate = useNavigate()

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    const res = await client.post('/api/auth/login', { email, password })
    localStorage.setItem('token', res.data.token)
    navigate('/tasks')
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="email"
      />
      <input
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
        placeholder="password"
      />
      <button type="submit">ログイン</button>
    </form>
  )
}

export default LoginPage
```

**3つの重要な処理：**

| 処理 | 意味 |
|---|---|
| `e.preventDefault()` | フォームのデフォルト動作（ページリロード）を止める |
| `client.post('/api/auth/login', {...})` | task-apiにログインリクエストを送る |
| `localStorage.setItem('token', ...)` | 返ってきたJWTを保存する |
| `navigate('/tasks')` | タスクページに遷移する |

---

## 動作確認

task-apiを起動した状態でログインを試してください。

- [ ] ログインするとURLが `/tasks` に変わる
- [ ] 開発者ツールの「Application」→「Local Storage」に `token` が保存されている

---

---

# 4. PrivateRouteを実装する

`src/components/` フォルダを作成し、`PrivateRoute.tsx` を新規作成します。

```typescript
import { Navigate } from 'react-router-dom'

function PrivateRoute({ children }: { children: React.ReactNode }) {
  const token = localStorage.getItem('token')
  if (!token) {
    return <Navigate to="/login" />
  }
  return <>{children}</>
}

export default PrivateRoute
```

App.tsxを更新します：

```typescript
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom'
import LoginPage from './pages/LoginPage'
import PrivateRoute from './components/PrivateRoute'

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/tasks" element={
          <PrivateRoute>
            <div>タスクページ（後で作る）</div>
          </PrivateRoute>
        } />
        <Route path="*" element={<Navigate to="/login" />} />
      </Routes>
    </BrowserRouter>
  )
}
```

## 動作確認

- [ ] localStorageの `token` を削除した状態で `/tasks` にアクセスすると `/login` にリダイレクトされる
- [ ] ログイン後は `/tasks` にアクセスできる

---

---

# 5. TaskPageを実装する

`src/pages/TaskPage.tsx` を新規作成します。段階的に機能を追加していきます。

## ステップ1：骨格を作る

```typescript
function TaskPage() {
  return (
    <div>
      <button>ログアウト</button>
      <form>
        <input placeholder="タスク名" />
        <button type="submit">追加</button>
      </form>
      <ul>
        <li>タスクが表示される場所</li>
      </ul>
    </div>
  )
}

export default TaskPage
```

App.tsxにimportを追加します：

```typescript
import TaskPage from './pages/TaskPage'
// ...
<PrivateRoute>
  <TaskPage />
</PrivateRoute>
```

---

## ステップ2：useQueryでタスク一覧を取得する

`useQuery` は「このURLからデータを取得して管理してください」という命令です。

```typescript
import { useQuery } from '@tanstack/react-query'
import client from '../api/client'
import type { Task } from '../types'

function TaskPage() {
  const { data: tasks } = useQuery<Task[]>({
    queryKey: ['tasks'],
    queryFn: () => client.get('/api/tasks').then(res => res.data),
  })

  return (
    <div>
      <button>ログアウト</button>
      <form>
        <input placeholder="タスク名" />
        <button type="submit">追加</button>
      </form>
      <ul>
        {tasks?.map(task => (
          <li key={task.id}>{task.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

| コード | 意味 |
|---|---|
| `queryKey: ['tasks']` | このデータを識別するキー。後でキャッシュを更新するときに使う |
| `queryFn` | データを取得する関数 |
| `tasks?.map(...)` | `?` をつけることで、データがまだないときにエラーにならない |

**動作確認：** task-apiを起動してログインし、タスク一覧が表示されることを確認してください。

---

## ステップ3：useMutationでタスクを追加する

データを**変更**する操作（作成・更新・削除）には `useMutation` を使います。

```typescript
import { useState } from 'react'
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import client from '../api/client'
import type { Task } from '../types'

function TaskPage() {
  const [title, setTitle] = useState('')
  const queryClient = useQueryClient()

  const { data: tasks } = useQuery<Task[]>({
    queryKey: ['tasks'],
    queryFn: () => client.get('/api/tasks').then(res => res.data),
  })

  const createTask = useMutation({
    mutationFn: (title: string) => client.post('/api/tasks', { title, completed: false }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
  })

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault()
    createTask.mutate(title)
    setTitle('')
  }

  return (
    <div>
      <button>ログアウト</button>
      <form onSubmit={handleSubmit}>
        <input
          value={title}
          onChange={e => setTitle(e.target.value)}
          placeholder="タスク名"
        />
        <button type="submit">追加</button>
      </form>
      <ul>
        {tasks?.map(task => (
          <li key={task.id}>{task.title}</li>
        ))}
      </ul>
    </div>
  )
}
```

> `onSuccess: () => queryClient.invalidateQueries(...)` のポイント：  
> タスク作成が成功したら `tasks` キーのキャッシュを無効化します。すると `useQuery` が自動的に再取得を行い、画面が最新状態に更新されます。「作ったら一覧を更新する」という処理がこの2行で完結します。

---

## ステップ4：完了切替と削除を追加する

```typescript
const toggleTask = useMutation({
  mutationFn: (task: Task) =>
    client.put(`/api/tasks/${task.id}`, { ...task, completed: !task.completed }),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
})

const deleteTask = useMutation({
  mutationFn: (id: number) => client.delete(`/api/tasks/${id}`),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
})
```

ul部分を更新します：

```typescript
<ul>
  {tasks?.map(task => (
    <li key={task.id}>
      <input
        type="checkbox"
        checked={task.completed}
        onChange={() => toggleTask.mutate(task)}
      />
      {task.title}
      <button onClick={() => deleteTask.mutate(task.id)}>削除</button>
    </li>
  ))}
</ul>
```

---

## ステップ5：ログアウトを実装する

```typescript
import { useNavigate } from 'react-router-dom'

// function TaskPage() の中に追加
const navigate = useNavigate()

const handleLogout = () => {
  localStorage.removeItem('token')
  navigate('/login')
}

// ボタンを更新
<button onClick={handleLogout}>ログアウト</button>
```

ログアウトは「localStorageからJWTを削除してログインページに遷移する」だけです。

---

---

# 6. 動作確認

以下の流れを順番に確認してください。

```
□ /login にアクセスするとログインフォームが表示される
□ 正しいemail・passwordでログインすると /tasks に遷移する
□ /tasks にタスク一覧が表示される
□ タスクを追加すると一覧に追加される
□ チェックボックスをクリックすると完了状態が切り替わる
□ 削除ボタンを押すとタスクが消える
□ リロードしてもタスクが保持されている
□ ログアウトすると /login に遷移する
□ ログアウト後に /tasks にアクセスすると /login にリダイレクトされる
```

---

## よくあるエラーと対処法

| エラー | 原因 | 対処 |
|---|---|---|
| `CORS error` | task-apiが起動していないまたはポートが違う | task-apiを起動する。port 8080か確認する |
| `401 Unauthorized` | JWTが正しく送られていない | `client.ts` のinterceptorsを確認する |
| `Cannot read properties of undefined` | APIのデータがまだ取得されていない | `tasks?.map(...)` の `?` が抜けていないか確認する |
| 画面が更新されない | `invalidateQueries` のkeyが一致していない | `['tasks']` が合っているか確認する |

---

## 今日作ったファイルの役割まとめ

| ファイル | 役割 |
|---|---|
| `types/index.ts` | データの型定義 |
| `api/client.ts` | APIクライアント（JWTの自動付与） |
| `main.tsx` | アプリの起動点（QueryClientProviderで囲む） |
| `App.tsx` | ルーティング定義 |
| `components/PrivateRoute.tsx` | 未ログイン時のアクセスガード |
| `pages/LoginPage.tsx` | ログイン画面（JWT取得・保存・遷移） |
| `pages/TaskPage.tsx` | タスク一覧・CRUD操作 |

明日はこのtask-spaをtask-app（Next.js）と比較して、なぜ書き方が違うのかを理解します。
