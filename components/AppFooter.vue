<template>
  <footer style="background-color: #161b27; border-top: 1px solid #2d3748; padding: 24px;">
    <div style="max-width: 1280px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px;">
      <span style="color: #475569; font-size: 13px;">
        © {{ currentYear }} PM Event Studio — 活動頁面預覽工具
      </span>
      <span style="color: #334155; font-size: 12px;">
        新增活動頁面請參考 <code style="color: #6366f1; background: rgba(99,102,241,0.1); padding: 2px 6px; border-radius: 4px;">.agents/pm-tools/PM_AI_System_Prompt.md</code>
      </span>
    </div>
  </footer>
</template>

<script setup lang="ts">
const currentYear = new Date().getFullYear();
</script>
