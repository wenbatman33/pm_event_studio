---
name: generate-event-page
description: 根據需求描述，自動產生 Nuxt 3 活動頁面（index.vue）、AI 生圖 Prompt、圖檔清單、工程師 TODO，並將新頁面連結加入首頁列表。PM 只需以自然語言描述活動需求即可。
---

# 🎯 generate-event-page Skill

## 適用情境

當 PM / 使用者說出以下任何一種指令時，觸發本 Skill：

- `幫我生成一個活動頁面`
- `新增一個 XXX 賽事頁`
- `create event page for ...`
- `/generate-event-page`
- 或任何含有「建立/新增/生成 + 活動/事件/頁面」語意的描述

---

## 📋 執行流程（共 6 步，依序完成）

### Step 0 — 收集資訊

若使用者未提供完整資訊，**一次性詢問以下欄位**（不要逐條追問）：

```
請提供以下活動資訊（未確定可留空，AI 會補充預設值）：

1. 活動名稱（中文顯示名稱）：
2. 活動英文 slug（用於路由與圖片路徑，例如：wbc2026、world-cup-2026）：
3. 活動期間（開始 ~ 結束，格式：YYYY/MM/DD）：
4. 活動類型（投注型 / 賽程展示型 / 預測型 / 其他）：
5. 主題色（例如：紅色系、金色系、藍紫色系）：
6. 副標題：
7. CTA 按鈕文字（例如：立即投注、查看賽程）：
8. 特色介紹（最多 3 點，每點一行，格式：圖示 標題 說明）：
9. 活動條款（條列式，至少 3 條）：
10. 首頁卡片 Icon（Emoji，例如：⚽ 🏀 🎾）：
```

---

### Step 1 — 建立資料夾與確認路徑

確認以下路徑結構（不需實際建立，只在生成檔案時自動處理）：

```
pages/event/<slug>/
├── index.vue                          ← 主頁面（本 skill 產生）
└── Event_Requirement_<slug>.md        ← 需求文件（本 skill 產生）

public/static/img/event/<slug>/
├── hero_pc.webp                       ← PM 放置（AI Prompt 輔助生成）
├── hero_mo.webp                       ← PM 放置
└── section_bg.webp                    ← PM 放置（非賽程型才需要）
```

---

### Step 2 — 產生 `index.vue`

根據活動類型決定頁面骨架：

#### 🅰 投注型 / 預測型（參考：`pages/event/wbc2026/index.vue`）

骨架包含：
- **區塊 A**：Hero Banner（PC + Mobile 雙圖、漸層、發光 Badge、CTA 按鈕含呼吸燈、獎金池動畫數字）
- **倒數計時器**（距下場開賽）
- **區塊 B**：特色介紹（section_bg 半透明背景圖 + 特色卡片 Grid）
- **區塊 C**：主要互動區（賽事列表 or 投注卡片，加 `ref="sectionC"`）
- **區塊 D**：活動條款
- **Rule Modal**（Teleport to body）
- **Toast 通知**（Teleport to body）

#### 🅱 賽程展示型（參考：`pages/event/2026-world-cup-page/index.vue`）

骨架包含：
- **Hero Section**（CSS 背景圖 + 漸層 + 標題 + Tags）
- **日期選擇器**（自動從賽程資料生成，水平滾動）
- **篩選下拉**（賽程階段 + 組別）
- **比賽卡片 Grid**（含 `computed filteredMatches`）
- **Empty State**
- **Footer**

#### 🔒 必須 100% 遵守的技術規範

```
1. 圖片路徑必須用 ref 宣告，禁止字串硬寫：
   const hero_pc = ref('/static/img/event/<slug>/hero_pc.webp');

2. Hero Banner 使用 position: absolute 疊加結構：
   <img :src="hero_pc" style="position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; opacity: 0.55;" />

3. 背景色一律 inline CSS，禁止 Tailwind bg-[] 寫法：
   style="background-color: #080c14 !important;"

4. 最外層 div：
   style="background-color: #080c14 !important;" class="text-white min-h-screen font-sans pb-20"

5. 動畫延遲用 style="animation-delay: 0.2s"，禁止 class="delay-200"

6. useHead() 設定 SEO title 與 description

7. Fade-in-up 動畫用 IntersectionObserver（參考 wbc2026 寫法）

8. <style scoped> 內含：
   - .hero-img-pc / .hero-img-mo 響應式切換
   - @keyframes pulse-glow（CTA 呼吸燈）
   - @keyframes float（吉祥物浮動，如有）
```

---

### Step 3 — 產生「🎨 AI 生圖 Prompt 包」

針對活動主題，為每張圖片輸出英文 AI 生圖 Prompt：

#### hero_pc.webp（1920×800）— PC 主視覺
```
根據活動主題，生成震撼場景：
- 主題相關高衝擊力畫面（賽事現場、選手、主題符號）
- 寬景 16:9，主視覺偏下方留上方空間供文字疊加
- 電影感光影、高飽和度、深色調
- Photorealistic, cinematic, dramatic lighting, dark atmosphere.
- No text. No logo. Wide 16:9 ratio.
```

#### hero_mo.webp（750×1334）— Mobile 主視覺
```
直式構圖 9:16，主題相關視覺元素：
- 手機全屏，主角置中或偏下
- 深色背景 + 強烈主題色光源
- Cinematic portrait, dramatic lighting, vertical 9:16.
- No text. No logo. Vertical 9:16 portrait format.
```

#### section_bg.webp（1920×1080）— 特色區背景（投注型必須）
```
抽象科技俯視圖或數據視覺化背景：
- opacity 12% 使用，細節可豐富
- 深色底 + 主題色發光線條（金/紅/藍）
- Dark futuristic tech background, holographic data visualization, wide 16:9.
- No text. No logo. Dark background.
```

---

### Step 4 — 產生需求文件 `Event_Requirement_<slug>.md`

格式參考 `pages/event/2026-world-cup-page/Event_Requirement_2026WorldCup.md`，包含：
- 活動基本資訊表格（含 PM 填寫欄）
- Hero 區塊說明
- 篩選 / 互動功能說明
- 比賽資料 JSON Schema（如為賽程型）
- 色彩 Token 說明
- PM 提交 Checklist

---

### Step 5 — 更新首頁列表

在 `pages/index.vue` 的 `events` 陣列末端新增一筆：

```typescript
{ 
  slug: '<slug>', 
  label: '<活動中文名稱>', 
  icon: '<Emoji>', 
  color: 'linear-gradient(135deg, <主題色1>, <主題色2>)' 
}
```

**主題色參考：**
| 活動類型 | 建議漸層 |
|---------|---------|
| 足球 | `#16a34a, #d4a574`（綠金） |
| 棒球 | `#dc2626, #ea580c`（紅橘） |
| 籃球 | `#f59e0b, #ef4444`（金紅） |
| 網球 | `#84cc16, #0ea5e9`（黃綠藍） |
| 電競  | `#6366f1, #8b5cf6`（紫藍） |

---

### Step 6 — 輸出摘要

最後輸出完整的操作摘要，格式如下：

```
✅ 活動頁面生成完成！

📁 已建立的檔案：
  - pages/event/<slug>/index.vue
  - pages/event/<slug>/Event_Requirement_<slug>.md

🔗 首頁連結：
  - http://localhost:3000（首頁已新增卡片）
  - http://localhost:3000/event/<slug>（活動頁面）

🖼️ 待放置圖片（public/static/img/event/<slug>/）：
  - hero_pc.webp（1920×800）→ 上方 Prompt 已提供
  - hero_mo.webp（750×1334）→ 上方 Prompt 已提供
  - section_bg.webp（1920×1080）→ 上方 Prompt 已提供（如適用）

⚠️ 工程師 TODO：
  - isLogin → 串接 userStore.isLogin
  - 登入彈窗 → 觸發全站 login modal
  - [其他根據頁面內容自動列出]
```

---

## 📂 參考資源（執行前建議先讀取）

| 用途 | 路徑 |
|------|------|
| 投注型頁面範本 | `pages/event/wbc2026/index.vue` |
| 賽程展示型頁面範本 | `pages/event/2026-world-cup-page/index.vue` |
| 需求文件範本 | `pages/event/2026-world-cup-page/Event_Requirement_2026WorldCup.md` |
| 首頁（需更新） | `pages/index.vue` |
| 原始 System Prompt（舊版參考） | `.agents/pm-tools/PM_AI_System_Prompt.md` |
| 圖片存放根目錄 | `public/static/img/event/` |
