# 🎮 遊戲總匯 - 統一遊戲平台

將五款經典遊戲整合在同一個網站，支援帳號註冊/登入與訪客模式。

## 遊戲列表

| 遊戲 | 網址 | 特色 |
|------|------|------|
| 🎯 2048 | `/games/2048` | 雲端存檔、撤銷、個人最佳 |
| 🧱 俄羅斯方塊 | `/games/tetris` | 幽靈方塊、等級系統 |
| 🍬 糖果三消 | `/games/match3` | 關卡制、連擊特效 |
| 🦕 小恐龍 | `/games/dino` | 日夜循環、像素畫風 |
| 🏓 桌球大師 | `/games/pong` | 三種難度、殺球系統 |

## 啟動方式

```bash
cd C:\遊戲\unified-games
npm install
npm start
```

開啟瀏覽器前往 **http://localhost:3000**

## 功能

### 帳號系統
- **註冊**：用戶名 (3-20字元) + 密碼 (至少6字元)，電子郵件可選
- **登入**：JWT Token 驗證 (有效期 30 天)
- **訪客模式**：無需註冊即可遊玩所有遊戲，分數只存在本機

### 統一排行榜
- 所有遊戲共用同一組帳號 (`ug_token`)
- 每款遊戲有獨立排行榜 (全球榜)
- 登入用戶的分數自動上傳；訪客分數僅存本機

### 遊戲存檔 (2048)
- 登入後自動存檔到伺服器
- 換裝置登入同一帳號可接著玩

## 技術架構

- **後端**: Node.js + Express + SQLite + JWT + bcryptjs
- **前端**: 原生 HTML/CSS/JS (每款遊戲保持原本獨立實作)
- **資料庫**: `unified_games.db` (用戶、分數、遊戲存檔)

## API 端點

| 方法 | 端點 | 說明 |
|------|------|------|
| POST | `/api/auth/register` | 註冊 `{username, password, email?}` |
| POST | `/api/auth/login` | 登入 `{username, password}` |
| GET | `/api/auth/me` | 當前用戶 (需 Bearer Token) |
| POST | `/api/scores` | 提交分數 `{game, score, extraData}` |
| GET | `/api/scores/leaderboard?game=xxx` | 排行榜 |
| GET | `/api/scores/my-best?game=xxx` | 個人最佳 (需登入) |
| GET | `/api/scores/history?game=xxx` | 個人歷史 (需登入) |
| POST | `/api/game/save` | 保存遊戲狀態 `{game, state}` (需登入) |
| GET | `/api/game/latest?game=xxx` | 讀取最新存檔 (需登入) |

## 資料夾結構

```
unified-games/
├── src/
│   └── server.js          # Express 伺服器 + API
├── public/
│   ├── index.html         # 大廳首頁 (遊戲選擇)
│   ├── css/main.css       # 大廳樣式
│   ├── js/
│   │   ├── auth.js        # 大廳登入/註冊模組
│   │   └── main.js        # 大廳首頁邏輯
│   └── games/
│       ├── 2048/          # 2048 (原專案完整搬移)
│       ├── tetris/        # 俄羅斯方塊
│       ├── match3/        # 糖果三消
│       ├── dino/          # 小恐龍
│       └── pong/          # 桌球大師
├── package.json
└── unified_games.db       # SQLite 資料庫 (自動建立)
```

## 帳號同步機制

所有遊戲共用 `localStorage.ug_token` / `ug_user`：
- 在大廳或任一遊戲登入後，其他遊戲自動讀取登入狀態
- 各遊戲的排行榜分數統一儲存在伺服器 SQLite 資料庫
- 訪客模式的最高分保留在各遊戲原本的 localStorage 鍵值
