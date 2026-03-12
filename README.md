# 🎯 PM Event Studio

> 給 PM 使用的活動頁面預覽專案。無需懂程式碼，只需填寫需求文件，讓 AI 自動生成活動頁面。

---

## 📁 專案結構

```
pm_event_studio/
├── pages/
│   ├── index.vue                        ← 首頁（活動連結列表）
│   └── event/
│       ├── Event_Requirement_Example.md ← 需求文件範本
│       └── <活動名稱>/
│           └── index.vue                ← AI 生成的活動頁面放這裡
├── public/static/img/event/
│   └── <活動名稱>/                      ← 設計師的圖片放這裡
└── .agents/pm-tools/
    └── PM_AI_System_Prompt.md           ← AI 工具用的 System Prompt
```

---

## 🚀 快速開始

### 安裝與啟動

```bash
npm install
npm run dev
```

瀏覽器開啟 http://localhost:3000 即可看到首頁。

---

## ✨ 新增活動頁面（PM 操作流程）

### Step 1：打開 AI 工具
打開 ChatGPT、Claude 或 Gemini。

### Step 2：複製 System Prompt
打開 `.agents/pm-tools/PM_AI_System_Prompt.md`，複製「System Prompt」區塊的全部內容，貼到 AI 工具的對話開頭。

### Step 3：填寫需求文件
參考 `pages/event/Event_Requirement_Example.md` 格式，填寫活動資訊後貼到 AI。

### Step 4：取得生成的 index.vue
AI 會輸出完整的 Vue 頁面。複製後建立新資料夾：
```
pages/event/<活動英文名稱>/index.vue
```

### Step 5：在首頁新增卡片
打開 `pages/index.vue`，在 `events` 陣列加入一筆：
```javascript
{ slug: '活動英文名稱', label: '活動中文名稱', icon: '🎉', color: 'linear-gradient(135deg, #6366f1, #8b5cf6)' }
```

### Step 6：通知設計師放圖
請設計師將圖片放到：
```
public/static/img/event/<活動英文名稱>/
```

---

## 📌 注意事項

- 活動資料夾名稱請使用**全小寫英數字 + 連字號**，例如：`nba2026`、`point-up`
- 圖片格式建議使用 `.webp`（較小，載入快）
- 生成的頁面會有 `// TODO` 標記，代表需要工程師串接登入狀態或 API

---

*此專案由 Antigravity AI 建立，版本：2026-03-12*
