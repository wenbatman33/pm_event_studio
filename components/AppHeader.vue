<template>
  <header style="background-color: #161b27; border-bottom: 1px solid #2d3748; position: sticky; top: 0; z-index: 50;">
    <div style="max-width: 1280px; margin: 0 auto; padding: 0 24px; height: 64px; display: flex; align-items: center; justify-content: space-between;">

      <!-- Logo -->
      <NuxtLink to="/" style="display: flex; align-items: center; gap: 10px; text-decoration: none;">
        <div style="width: 32px; height: 32px; background: linear-gradient(135deg, #6366f1, #8b5cf6); border-radius: 8px; display: flex; align-items: center; justify-content: center;">
          <span style="color: white; font-size: 16px; font-weight: 700;">P</span>
        </div>
        <span style="color: #f1f5f9; font-weight: 600; font-size: 16px; letter-spacing: -0.3px;">PM Event Studio</span>
      </NuxtLink>

      <!-- Nav -->
      <nav style="display: flex; align-items: center; gap: 8px;">
        <NuxtLink
          to="/"
          style="color: #94a3b8; font-size: 14px; padding: 6px 12px; border-radius: 6px; text-decoration: none; transition: all 0.2s;"
          active-class="active-nav"
        >
          首頁
        </NuxtLink>
        <a
          href="https://github.com"
          target="_blank"
          style="color: #94a3b8; font-size: 14px; padding: 6px 12px; border-radius: 6px; text-decoration: none; border: 1px solid #2d3748;"
        >
          操作說明 →
        </a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
a:hover {
  background-color: rgba(255, 255, 255, 0.05);
  color: #f1f5f9 !important;
}
.active-nav {
  color: #818cf8 !important;
  background-color: rgba(99, 102, 241, 0.1);
}
</style>
