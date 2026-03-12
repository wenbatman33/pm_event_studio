<template>
  <div style="max-width: 1280px; margin: 0 auto; padding: 48px 24px;">

    <!-- Page Header -->
    <div style="margin-bottom: 48px;">
      <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 16px;">
        <div style="width: 4px; height: 32px; background: linear-gradient(to bottom, #6366f1, #8b5cf6); border-radius: 2px;"></div>
        <h1 style="font-size: 28px; font-weight: 700; color: #f1f5f9; letter-spacing: -0.5px;">活動頁面列表</h1>
      </div>
      <p style="color: #64748b; font-size: 15px; line-height: 1.6;">
        以下為目前所有活動頁面。新增活動請使用 AI 工具依照規範生成後，放置到
        <code style="color: #818cf8; background: rgba(99,102,241,0.1); padding: 2px 8px; border-radius: 4px; font-size: 13px;">pages/event/&lt;活動名稱&gt;/index.vue</code>
      </p>
    </div>

    <!-- Event Cards Grid -->
    <div v-if="events.length > 0" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px;">
      <NuxtLink
        v-for="event in events"
        :key="event.slug"
        :to="`/event/${event.slug}`"
        style="text-decoration: none;"
      >
        <div class="event-card" style="background-color: #161b27; border: 1px solid #2d3748; border-radius: 12px; padding: 24px; transition: all 0.25s ease; cursor: pointer;">
          <!-- Card Icon -->
          <div style="width: 48px; height: 48px; border-radius: 10px; margin-bottom: 16px; display: flex; align-items: center; justify-content: center; font-size: 22px;"
               :style="{ background: event.color }">
            {{ event.icon }}
          </div>

          <!-- Card Title -->
          <h2 style="font-size: 17px; font-weight: 600; color: #f1f5f9; margin-bottom: 8px; letter-spacing: -0.3px;">
            {{ event.label }}
          </h2>

          <!-- Card Path -->
          <p style="font-size: 12px; color: #475569; font-family: monospace; margin-bottom: 16px;">
            /event/{{ event.slug }}
          </p>

          <!-- Arrow -->
          <div style="display: flex; align-items: center; gap: 6px; color: #6366f1; font-size: 13px; font-weight: 500;">
            預覽頁面
            <span style="transition: transform 0.2s;" class="arrow">→</span>
          </div>
        </div>
      </NuxtLink>
    </div>

    <!-- Empty State -->
    <div v-else style="text-align: center; padding: 80px 24px;">
      <div style="font-size: 64px; margin-bottom: 24px;">📭</div>
      <h2 style="font-size: 22px; font-weight: 600; color: #94a3b8; margin-bottom: 12px;">尚無活動頁面</h2>
      <p style="color: #475569; font-size: 15px; line-height: 1.7; max-width: 480px; margin: 0 auto;">
        請使用 AI 工具依照規範生成活動頁面，並放置到
        <br />
        <code style="color: #818cf8; font-size: 13px;">pages/event/&lt;活動名稱&gt;/index.vue</code>
      </p>
      <div style="margin-top: 32px;">
        <a
          href="#how-to"
          style="background: linear-gradient(135deg, #6366f1, #8b5cf6); color: white; padding: 12px 28px; border-radius: 8px; text-decoration: none; font-size: 14px; font-weight: 600;"
        >
          查看新增說明 ↓
        </a>
      </div>
    </div>

    <!-- How To Section -->
    <div id="how-to" style="margin-top: 72px; border-top: 1px solid #1e293b; padding-top: 48px;">
      <h2 style="font-size: 20px; font-weight: 700; color: #f1f5f9; margin-bottom: 8px;">⚡ 使用 AI Skill 一鍵生成活動頁面</h2>
      <p style="color: #475569; font-size: 14px; margin-bottom: 32px;">只需對 Antigravity AI 說出指令，Skill 會自動完成頁面生成、圖片 Prompt、需求文件與首頁卡片。</p>

      <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 16px;">
        <div v-for="step in steps" :key="step.num" style="background-color: #161b27; border: 1px solid #2d3748; border-radius: 10px; padding: 20px;">
          <div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;">
            <span style="background: linear-gradient(135deg, #6366f1, #8b5cf6); color: white; width: 28px; height: 28px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 13px; font-weight: 700; flex-shrink: 0;">
              {{ step.num }}
            </span>
            <span style="font-size: 14px; font-weight: 600; color: #e2e8f0;">{{ step.title }}</span>
          </div>
          <p style="color: #64748b; font-size: 13px; line-height: 1.6;">{{ step.desc }}</p>
          <code v-if="step.code" style="display: block; margin-top: 10px; background: rgba(99,102,241,0.08); color: #818cf8; padding: 8px 12px; border-radius: 6px; font-size: 12px; word-break: break-all;">{{ step.code }}</code>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup lang="ts">
useHead({
  title: '活動列表 | PM Event Studio',
  meta: [{ name: 'description', content: '活動頁面管理工具，PM 可快速預覽所有活動頁面' }],
});

// 活動清單 — 新增活動後在此陣列加入一筆即可
// 或未來可改為自動掃描目錄
const events = ref([
  // 範例：取消以下注解可顯示活動卡片
  // { slug: 'ai', label: 'AI 精準預測挑戰', icon: '🤖', color: 'linear-gradient(135deg, #0ea5e9, #6366f1)' },
  // { slug: 'nba2026', label: '2026 NBA 季後賽', icon: '🏀', color: 'linear-gradient(135deg, #f59e0b, #ef4444)' },
  { slug: 'wbc2026', label: '2026 世界棒球經典賽 — 王者之戰', icon: '⚾', color: 'linear-gradient(135deg, #dc2626, #ea580c)' },
  { slug: '2026-world-cup-page', label: '2026 FIFA 世界杯 — 赛事狂想曲', icon: '⚽', color: 'linear-gradient(135deg, #16a34a, #d4a574)' },
]);

// 操作步驟說明
const steps = [
  {
    num: 1,
    title: '對 AI 說出指令',
    desc: '直接對 Antigravity AI 輸入以下任一指令，Skill 會自動啟動。無需手動複製 System Prompt。',
    code: '幫我生成一個 XXX 賽事頁 / /generate-event-page',
  },
  {
    num: 2,
    title: 'AI 詢問活動資訊',
    desc: 'Skill 會一次列出所有需要填寫的欄位（名稱、期間、Slug、主題色、條款等），填完送出即可。未確定的欄位可留空，AI 自動補預設值。',
    code: null,
  },
  {
    num: 3,
    title: 'AI 自動完成所有輸出',
    desc: 'Skill 依序產出：① index.vue 頁面 ② AI 生圖 Prompt ③ 需求文件 ④ 更新首頁卡片。放上圖片即上線。',
    code: '.agents/skills/generate-event-page/SKILL.md',
  },
];
</script>

<style scoped>
.event-card:hover {
  border-color: #6366f1 !important;
  transform: translateY(-3px);
  box-shadow: 0 8px 32px rgba(99, 102, 241, 0.15);
}
.event-card:hover .arrow {
  transform: translateX(4px);
}
</style>
