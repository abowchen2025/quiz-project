# 題庫測驗網站

國小學生線上測驗平台，題庫來源為 PDF 試卷，透過半自動流程萃取後存入雲端資料庫供前端讀取。

## 技術架構

| 層級 | 技術 |
|------|------|
| 前端 | React (Vite)，部署至 GitHub Pages |
| 後端 / 資料庫 | Supabase（PostgreSQL + REST API） |

## 資料夾說明

```
quiz-project/
├── raw-pdf/              # PDF 原始試卷（⚠️ 不可進版控）
├── extraction/           # 題庫萃取過程的中間產物（⚠️ 不可進版控）
│   ├── method-a-output/  # 萃取方法 A 的輸出
│   ├── method-b-output/  # 萃取方法 B 的輸出
│   ├── diff-report/      # 兩種方法的差異比對報告
│   └── review-log.md     # 人工審核日誌
├── question-bank-final/  # 審核通過的最終題庫 JSON（⚠️ 不可進版控）
└── frontend/             # React 前端原始碼（進版控）
```

> **重要**：`raw-pdf/`、`extraction/`、`question-bank-final/` 三個目錄含有題庫原始內容，
> 已透過 `.gitignore` 排除，**絕對不可推送至任何公開 repository**。

## 本地開發

```bash
cd frontend
npm install
npm run dev
```

前端開發伺服器預設啟動於 `http://localhost:5173`。
