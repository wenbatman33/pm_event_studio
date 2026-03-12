<template>
  <div style="background-color: #080c14 !important;" class="text-white min-h-screen font-sans pb-20">

    <!-- ===== 區塊 A：Hero Banner ===== -->
    <section class="relative w-full overflow-hidden">
      <!-- PC Banner 圖 -->
      <img :src="hero_pc" alt="2026世界棒球經典賽主視覺" class="hero-img-pc" style="position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: center top; opacity: 0.55;" />
      <!-- Mobile Banner 圖 -->
      <img :src="hero_mo" alt="2026世界棒球經典賽行動版主視覺" class="hero-img-mo" style="position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: center top; opacity: 0.55;" />
      <div class="hero-bg" style="min-height: 560px; display: flex; flex-direction: column; align-items: center; justify-content: center; position: relative; padding: 80px 24px 100px;">

        <!-- 背景光暈 -->
        <div style="position: absolute; inset: 0; background: radial-gradient(ellipse at 20% 50%, rgba(220,38,38,0.18) 0%, transparent 55%), radial-gradient(ellipse at 80% 50%, rgba(234,179,8,0.12) 0%, transparent 55%), radial-gradient(ellipse at 50% 0%, rgba(239,68,68,0.1) 0%, transparent 50%);"></div>

        <!-- 頂部 Badge -->
        <div class="fade-in-up" style="animation-delay: 0s; margin-bottom: 20px; display: flex; align-items: center; gap: 8px; background: rgba(220,38,38,0.15); border: 1px solid rgba(220,38,38,0.4); border-radius: 100px; padding: 6px 18px;">
          <span style="width: 8px; height: 8px; border-radius: 50%; background: #ef4444; display: inline-block; animation: blink 1.2s infinite;"></span>
          <span style="color: #fca5a5; font-size: 12px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;">LIVE · 賽事進行中</span>
        </div>

        <!-- 主標題 -->
        <h1 class="fade-in-up" style="animation-delay: 0.15s; font-size: clamp(32px, 6vw, 64px); font-weight: 900; text-align: center; letter-spacing: -1.5px; line-height: 1.1; margin-bottom: 20px; color: #ffffff;">
          2026 世界棒球<br/>
          <span style="background: linear-gradient(90deg, #fbbf24, #ef4444, #f97316); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;">經典賽 王者之戰</span>
        </h1>

        <!-- 副標題 -->
        <p class="fade-in-up" style="animation-delay: 0.3s; color: #94a3b8; font-size: clamp(14px, 2vw, 18px); text-align: center; max-width: 560px; line-height: 1.7; margin-bottom: 12px;">
          全球頂尖球隊激烈交鋒，最強賽程等你預測！<br/>
          <strong style="color: #fbbf24;">百萬獎金池</strong>，命中越多分潤越高！
        </p>

        <!-- 獎金 Banner -->
        <div class="fade-in-up" style="animation-delay: 0.4s; background: linear-gradient(135deg, rgba(234,179,8,0.12), rgba(239,68,68,0.08)); border: 1px solid rgba(234,179,8,0.3); border-radius: 12px; padding: 14px 32px; margin-bottom: 36px; text-align: center;">
          <span style="color: #94a3b8; font-size: 13px;">本月獎金池累積</span>
          <div style="font-size: 36px; font-weight: 900; color: #fbbf24; letter-spacing: -1px; font-variant-numeric: tabular-nums;">
            {{ animatedPot.toLocaleString() }} <span style="font-size: 18px; color: #f59e0b;">點</span>
          </div>
        </div>

        <!-- CTA 按鈕 -->
        <div class="fade-in-up" style="animation-delay: 0.5s; display: flex; gap: 12px; flex-wrap: wrap; justify-content: center;">
          <button
            id="cta-bet-btn"
            @click="handleCtaClick"
            class="btn-pulse"
            :class="{ 'btn-disabled': eventStatus !== 'active' }"
            style="background: linear-gradient(135deg, #dc2626, #ea580c); color: white; padding: 16px 48px; border-radius: 12px; border: none; font-size: 18px; font-weight: 800; cursor: pointer; letter-spacing: 0.5px; transition: transform 0.2s, opacity 0.2s;"
          >
            {{ ctaText }} 🔥
          </button>
          <button
            @click="showRuleModal = true"
            style="background: rgba(255,255,255,0.06); color: #94a3b8; padding: 16px 28px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.1); font-size: 15px; font-weight: 600; cursor: pointer; transition: background 0.2s;"
            class="btn-rule"
          >
            查看條款
          </button>
        </div>
      </div>

      <!-- 底部漸層 -->
      <div class="absolute bottom-0 left-0 w-full h-28 pointer-events-none" style="background: linear-gradient(to top, #080c14, transparent);"></div>
    </section>

    <!-- ===== 倒數計時器 ===== -->
    <section class="fade-in-up" style="animation-delay: 0.4s; max-width: 700px; margin: 0 auto 64px; padding: 0 24px;">
      <div style="background: linear-gradient(135deg, #0f1520, #161b27); border: 1px solid rgba(220,38,38,0.25); border-radius: 16px; padding: 28px 32px; text-align: center;">
        <p style="color: #ef4444; font-size: 12px; font-weight: 700; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 8px;">⏰ 距離下一場開賽</p>
        <div style="display: flex; justify-content: center; gap: 6px; align-items: center; flex-wrap: wrap;">
          <div v-for="unit in countdown" :key="unit.label" style="display: flex; flex-direction: column; align-items: center;">
            <div style="background: rgba(220,38,38,0.1); border: 1px solid rgba(220,38,38,0.2); border-radius: 10px; min-width: 72px; padding: 12px 8px;">
              <span style="font-size: 40px; font-weight: 900; color: #ffffff; font-variant-numeric: tabular-nums; display: block; line-height: 1;">{{ unit.value }}</span>
            </div>
            <span style="color: #64748b; font-size: 11px; margin-top: 6px; font-weight: 600; letter-spacing: 1px;">{{ unit.label }}</span>
          </div>
          <span style="font-size: 36px; font-weight: 900; color: #dc2626; align-self: flex-start; margin-top: 12px; padding: 0 4px;" v-if="countdown.length > 1">:</span>
        </div>
        <p style="color: #475569; font-size: 12px; margin-top: 12px;">⚡ 限時賠率僅在開賽前 1 小時有效，快把握機會！</p>
      </div>
    </section>

    <!-- ===== 區塊 B：活動特色 ===== -->
    <section style="position: relative; margin: 0 0 72px; padding: 72px 24px; overflow: hidden;">
      <!-- 科技背景圖 -->
      <img :src="section_bg" alt="" aria-hidden="true" style="position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: center; opacity: 0.12; pointer-events: none;" />
      <div style="position: absolute; inset: 0; background: linear-gradient(to right, #080c14 0%, transparent 30%, transparent 70%, #080c14 100%), linear-gradient(to bottom, #080c14 0%, transparent 20%, transparent 80%, #080c14 100%); pointer-events: none;"></div>
      <div style="position: relative; max-width: 1100px; margin: 0 auto;">
      <div class="fade-in-up" style="text-align: center; margin-bottom: 40px;">
        <p style="color: #ef4444; font-size: 12px; font-weight: 700; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 12px;">WHY US</p>
        <h2 style="font-size: clamp(22px, 4vw, 36px); font-weight: 800; color: #f1f5f9; letter-spacing: -0.5px;">為什麼選擇我們的世界賽投注？</h2>
      </div>

      <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px;">
        <div v-for="(feat, i) in features" :key="i" class="fade-in-up feature-card"
          :style="`animation-delay: ${0.1 * (i+1)}s; background: linear-gradient(135deg, #0f1520, #161b27); border: 1px solid #1e293b; border-radius: 16px; padding: 28px; transition: all 0.3s;`">
          <div style="font-size: 40px; margin-bottom: 16px;">{{ feat.icon }}</div>
          <h3 style="font-size: 18px; font-weight: 700; color: #f1f5f9; margin-bottom: 8px;">{{ feat.title }}</h3>
          <p style="color: #64748b; font-size: 14px; line-height: 1.7;">{{ feat.desc }}</p>
        </div>
      </div>
      </div>
    </section>

    <!-- ===== 區塊 C：熱門賽事投注 ===== -->
    <section ref="sectionC" style="max-width: 1100px; margin: 0 auto 72px; padding: 0 24px;">
      <div class="fade-in-up" style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 32px; flex-wrap: wrap; gap: 12px;">
        <div>
          <p style="color: #ef4444; font-size: 12px; font-weight: 700; letter-spacing: 3px; text-transform: uppercase; margin-bottom: 8px;">MATCHES</p>
          <h2 style="font-size: clamp(22px, 4vw, 32px); font-weight: 800; color: #f1f5f9; letter-spacing: -0.5px;">🔥 熱門賽事 — 立即押注</h2>
        </div>
        <div style="display: flex; align-items: center; gap: 6px; background: rgba(220,38,38,0.1); border: 1px solid rgba(220,38,38,0.3); border-radius: 100px; padding: 6px 14px;">
          <span style="width: 7px; height: 7px; border-radius: 50%; background: #ef4444; animation: blink 1.2s infinite; display: inline-block;"></span>
          <span style="color: #fca5a5; font-size: 12px; font-weight: 700;">賠率即時更新中</span>
        </div>
      </div>

      <div style="display: flex; flex-direction: column; gap: 16px;">
        <div
          v-for="(match, i) in matches"
          :key="match.id"
          class="fade-in-up match-card"
          :style="`animation-delay: ${0.1 * (i+1)}s;`"
        >
          <!-- 賽事卡片 -->
          <div style="background: linear-gradient(135deg, #0f1520, #161b27); border: 1px solid #1e293b; border-radius: 16px; padding: 24px; display: grid; grid-template-columns: 1fr auto 1fr auto; align-items: center; gap: 16px; flex-wrap: wrap; transition: all 0.3s;">

            <!-- 主隊 -->
            <div style="display: flex; flex-direction: column; align-items: center; gap: 6px; text-align: center;">
              <span style="font-size: 40px;">{{ match.homeFlag }}</span>
              <span style="font-size: 15px; font-weight: 700; color: #f1f5f9;">{{ match.home }}</span>
              <div style="background: rgba(99,102,241,0.15); border: 1px solid rgba(99,102,241,0.3); border-radius: 8px; padding: 4px 12px;">
                <span style="color: #a5b4fc; font-size: 20px; font-weight: 900;">{{ match.homeOdds }}</span>
              </div>
              <button
                @click="handleBet(match, 'home')"
                :disabled="eventStatus !== 'active'"
                class="bet-btn"
                :style="`background: ${selectedBet?.matchId === match.id && selectedBet?.side === 'home' ? 'linear-gradient(135deg, #dc2626, #ea580c)' : 'rgba(220,38,38,0.12)'}; border: 1px solid rgba(220,38,38,0.4); color: ${selectedBet?.matchId === match.id && selectedBet?.side === 'home' ? '#fff' : '#fca5a5'}; padding: 8px 20px; border-radius: 8px; font-size: 13px; font-weight: 700; cursor: pointer; transition: all 0.2s; width: 100%;`"
              >
                {{ selectedBet?.matchId === match.id && selectedBet?.side === 'home' ? '✓ 已選擇' : '押主隊' }}
              </button>
            </div>

            <!-- 中間 VS -->
            <div style="display: flex; flex-direction: column; align-items: center; gap: 4px;">
              <span style="color: #475569; font-size: 11px; font-weight: 600; letter-spacing: 2px;">{{ match.time }}</span>
              <span style="font-size: 22px; font-weight: 900; color: #334155;">VS</span>
              <span style="font-size: 10px; color: #ef4444; font-weight: 700; background: rgba(220,38,38,0.1); border-radius: 100px; padding: 2px 8px;">{{ match.league }}</span>
            </div>

            <!-- 客隊 -->
            <div style="display: flex; flex-direction: column; align-items: center; gap: 6px; text-align: center;">
              <span style="font-size: 40px;">{{ match.awayFlag }}</span>
              <span style="font-size: 15px; font-weight: 700; color: #f1f5f9;">{{ match.away }}</span>
              <div style="background: rgba(234,179,8,0.12); border: 1px solid rgba(234,179,8,0.3); border-radius: 8px; padding: 4px 12px;">
                <span style="color: #fcd34d; font-size: 20px; font-weight: 900;">{{ match.awayOdds }}</span>
              </div>
              <button
                @click="handleBet(match, 'away')"
                :disabled="eventStatus !== 'active'"
                class="bet-btn"
                :style="`background: ${selectedBet?.matchId === match.id && selectedBet?.side === 'away' ? 'linear-gradient(135deg, #d97706, #ea580c)' : 'rgba(234,179,8,0.1)'}; border: 1px solid rgba(234,179,8,0.3); color: ${selectedBet?.matchId === match.id && selectedBet?.side === 'away' ? '#fff' : '#fcd34d'}; padding: 8px 20px; border-radius: 8px; font-size: 13px; font-weight: 700; cursor: pointer; transition: all 0.2s; width: 100%;`"
              >
                {{ selectedBet?.matchId === match.id && selectedBet?.side === 'away' ? '✓ 已選擇' : '押客隊' }}
              </button>
            </div>

            <!-- 確認投注按鈕 -->
            <div style="display: flex; flex-direction: column; gap: 8px; min-width: 100px;">
              <div style="background: rgba(255,255,255,0.03); border-radius: 8px; padding: 8px 12px; text-align: center;">
                <span style="color: #475569; font-size: 10px; display: block; margin-bottom: 2px;">熱度</span>
                <div class="heat-bar">
                  <div class="heat-fill" :style="`width: ${match.heat}%;`"></div>
                </div>
                <span style="color: #ef4444; font-size: 11px; font-weight: 700;">🔥 {{ match.heat }}% 熱注</span>
              </div>
              <button
                v-if="selectedBet?.matchId === match.id"
                @click="confirmBet(match)"
                style="background: linear-gradient(135deg, #dc2626, #ea580c); color: white; padding: 10px 14px; border-radius: 8px; border: none; font-size: 13px; font-weight: 800; cursor: pointer; animation: pulse-glow-red 1.5s infinite;"
              >
                確認投注 →
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== 區塊 D：活動條款 ===== -->
    <section style="max-width: 760px; margin: 0 auto; padding: 0 24px;">
      <div class="fade-in-up" style="background: linear-gradient(135deg, #0f1520, #161b27); border: 1px solid #1e293b; border-radius: 16px; padding: 32px;">
        <h2 style="font-size: 18px; font-weight: 700; color: #f1f5f9; margin-bottom: 20px;">📋 活動條款</h2>
        <ol style="color: #64748b; font-size: 14px; line-height: 2; padding-left: 20px;">
          <li>本活動限已完成 KYC 認證之有效會員參與。</li>
          <li>每場賽事投注上限為 10,000 點，下限為 100 點。</li>
          <li>賽事結果以官方公告為準，如遇延賽或取消，投注點數全額退回。</li>
          <li>活動期間每位會員最高可累計獲得 1,000,000 點獎勵。</li>
          <li>平台保留隨時修改、暫停或終止本活動的權利。</li>
        </ol>
      </div>
    </section>

    <!-- ===== Rule Modal ===== -->
    <Teleport to="body">
      <div
        v-if="showRuleModal"
        @click.self="showRuleModal = false"
        style="position: fixed; inset: 0; background: rgba(0,0,0,0.75); z-index: 999; display: flex; align-items: center; justify-content: center; padding: 24px; backdrop-filter: blur(4px);"
      >
        <div style="background: #0f1520; border: 1px solid #1e293b; border-radius: 20px; padding: 36px; max-width: 520px; width: 100%; position: relative;">
          <button @click="showRuleModal = false" style="position: absolute; top: 16px; right: 16px; background: rgba(255,255,255,0.06); border: none; color: #94a3b8; width: 32px; height: 32px; border-radius: 50%; font-size: 16px; cursor: pointer; display: flex; align-items: center; justify-content: center;">×</button>
          <h3 style="font-size: 20px; font-weight: 800; color: #f1f5f9; margin-bottom: 8px;">⚾ 2026 世界棒球經典賽</h3>
          <p style="color: #475569; font-size: 13px; margin-bottom: 24px;">活動期間：2026/03/01 ~ 2026/03/31</p>
          <ol style="color: #64748b; font-size: 14px; line-height: 2.2; padding-left: 20px;">
            <li>本活動限已完成 KYC 認證之有效會員參與。</li>
            <li>每場賽事投注上限為 10,000 點，下限為 100 點。</li>
            <li>賽事結果以官方公告為準，如遇延賽或取消，點數全額退回。</li>
            <li>活動期間每位會員最高可累計獲得 1,000,000 點獎勵。</li>
            <li>平台保留隨時修改、暫停或終止本活動的權利。</li>
          </ol>
          <button @click="showRuleModal = false" style="width: 100%; margin-top: 24px; background: linear-gradient(135deg, #dc2626, #ea580c); color: white; padding: 14px; border-radius: 10px; border: none; font-size: 15px; font-weight: 700; cursor: pointer;">
            我已了解，立即投注 🔥
          </button>
        </div>
      </div>
    </Teleport>

    <!-- ===== 投注成功 Toast ===== -->
    <Teleport to="body">
      <div
        v-if="showToast"
        style="position: fixed; bottom: 32px; left: 50%; transform: translateX(-50%); background: linear-gradient(135deg, #16a34a, #15803d); color: white; padding: 14px 28px; border-radius: 12px; font-size: 15px; font-weight: 700; z-index: 1000; box-shadow: 0 8px 32px rgba(22,163,74,0.4); white-space: nowrap;"
      >
        ✅ 投注成功！賽果公布後自動派獎
      </div>
    </Teleport>

  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';

// ── SEO ──────────────────────────────────────────────
useHead({
  title: '2026 世界棒球經典賽 — 投注贏大獎 | Globe',
  meta: [{ name: 'description', content: '全球最強棒球對決！即時賽程投注，命中率越高獎金越豐，最高 100 萬獎金池等你瓜分！' }],
});

// ── 圖片路徑 ─────────────────────────────────────────
const hero_pc = ref('/static/img/event/wbc2026/wbc_kv_pc.png');
const hero_mo = ref('/static/img/event/wbc2026/wbc_kv_mo.png');
const section_bg = ref('/static/img/event/wbc2026/wbc_section_bg.png');

// ── 資料 ──────────────────────────────────────────────
const isLogin = ref(false); // TODO: 替換為 userStore.isLogin
const eventStatus = ref<'not_started' | 'active' | 'ended'>('active');
const showRuleModal = ref(false);
const showToast = ref(false);
const sectionC = ref<HTMLElement | null>(null);
const selectedBet = ref<{ matchId: number; side: 'home' | 'away' } | null>(null);

const ctaText = computed(() => {
  if (eventStatus.value === 'not_started') return '活動尚未開始';
  if (eventStatus.value === 'ended') return '活動已結束';
  return '立即投注';
});

// 獎金池動畫
const animatedPot = ref(0);
onMounted(() => {
  const target = 876543;
  const duration = 1800;
  const step = target / (duration / 16);
  const timer = setInterval(() => {
    animatedPot.value = Math.min(animatedPot.value + step, target);
    if (animatedPot.value >= target) {
      animatedPot.value = target;
      clearInterval(timer);
    }
  }, 16);
});

// 特色列表
const features = [
  { icon: '⚡', title: '即時賠率更新', desc: '賠率每分鐘同步更新，緊跟賽場動態，確保你拿到最佳賠率。' },
  { icon: '💰', title: '百萬獎金池', desc: '命中越多，獎金分潤越高！活動期間最高可累積 1,000,000 點獎勵。' },
  { icon: '🛡️', title: '安全快速出金', desc: '得獎後 24 小時內自動入帳，資金安全有保障，出金零手續費。' },
];

// 賽事列表
const matches = ref([
  { id: 1, homeFlag: '🇯🇵', home: '日本', homeOdds: '1.85', awayFlag: '🇺🇸', away: '美國', awayOdds: '2.15', time: '03/20 12:00', league: 'WBC 決賽輪', heat: 82 },
  { id: 2, homeFlag: '🇹🇼', home: '中華台北', homeOdds: '2.30', awayFlag: '🇰🇷', away: '韓國', awayOdds: '1.70', time: '03/21 14:00', league: 'WBC 準決賽', heat: 91 },
  { id: 3, homeFlag: '🇩🇴', home: '多明尼加', homeOdds: '1.95', awayFlag: '🇵🇷', away: '波多黎各', awayOdds: '2.00', time: '03/22 18:00', league: 'WBC 小組賽', heat: 67 },
  { id: 4, homeFlag: '🇻🇪', home: '委內瑞拉', homeOdds: '1.60', awayFlag: '🇨🇺', away: '古巴', awayOdds: '2.50', time: '03/23 20:00', league: 'WBC 小組賽', heat: 58 },
]);

// ── 倒數計時 ──────────────────────────────────────────
const countdown = ref([
  { label: '時', value: '00' },
  { label: '分', value: '00' },
  { label: '秒', value: '00' },
]);

const nextMatchTime = new Date('2026-03-20T12:00:00+08:00');
let countdownTimer: ReturnType<typeof setInterval>;

const updateCountdown = () => {
  const now = new Date();
  const diff = nextMatchTime.getTime() - now.getTime();
  if (diff <= 0) {
    countdown.value = [{ label: '時', value: '00' }, { label: '分', value: '00' }, { label: '秒', value: '00' }];
    return;
  }
  const h = Math.floor(diff / 3600000);
  const m = Math.floor((diff % 3600000) / 60000);
  const s = Math.floor((diff % 60000) / 1000);
  countdown.value = [
    { label: '時', value: String(h).padStart(2, '0') },
    { label: '分', value: String(m).padStart(2, '0') },
    { label: '秒', value: String(s).padStart(2, '0') },
  ];
};

onMounted(() => {
  updateCountdown();
  countdownTimer = setInterval(updateCountdown, 1000);
});
onUnmounted(() => clearInterval(countdownTimer));

// ── 互動邏輯 ──────────────────────────────────────────
const handleCtaClick = () => {
  if (eventStatus.value !== 'active') return;
  if (!isLogin.value) {
    alert('請先登入'); // TODO: 觸發全站登入彈窗
    return;
  }
  sectionC.value?.scrollIntoView({ behavior: 'smooth' });
};

const handleBet = (match: typeof matches.value[0], side: 'home' | 'away') => {
  if (eventStatus.value !== 'active') return;
  if (!isLogin.value) {
    alert('請先登入'); // TODO: 觸發全站登入彈窗
    return;
  }
  if (selectedBet.value?.matchId === match.id && selectedBet.value?.side === side) {
    selectedBet.value = null;
  } else {
    selectedBet.value = { matchId: match.id, side };
  }
};

const confirmBet = (_match: typeof matches.value[0]) => {
  selectedBet.value = null;
  showToast.value = true;
  setTimeout(() => (showToast.value = false), 3000);
};

// ── Fade-in-up 動畫 ───────────────────────────────────
onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        (entry.target as HTMLElement).style.opacity = '1';
        (entry.target as HTMLElement).style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1 });
  document.querySelectorAll('.fade-in-up').forEach((el) => {
    const e = el as HTMLElement;
    e.style.opacity = '0';
    e.style.transform = 'translateY(28px)';
    e.style.transition = 'opacity 0.65s ease, transform 0.65s ease';
    observer.observe(e);
  });
});
</script>

<style scoped>
/* ── Hero 背景 ─────────────────────────── */
.hero-bg {
  background: radial-gradient(ellipse at 50% 30%, rgba(153,27,27,0.55) 0%, transparent 70%),
              linear-gradient(180deg, rgba(8,12,20,0.3) 0%, rgba(8,12,20,0.7) 60%, #080c14 100%);
}

/* PC 顯示主視覺，Mobile 隱藏 */
.hero-img-pc { display: block; }
.hero-img-mo { display: none; }
@media (max-width: 640px) {
  .hero-img-pc { display: none; }
  .hero-img-mo { display: block; }
}

/* ── CTA 按鈕動畫 ───────────────────────── */
@keyframes pulse-glow-red {
  0%   { box-shadow: 0 0 0 0 rgba(220,38,38,0.7); }
  70%  { box-shadow: 0 0 0 16px rgba(220,38,38,0); }
  100% { box-shadow: 0 0 0 0 rgba(220,38,38,0); }
}
.btn-pulse { animation: pulse-glow-red 2s infinite; }
.btn-pulse:hover { transform: scale(1.05) !important; }
.btn-disabled { opacity: 0.45 !important; cursor: not-allowed !important; animation: none !important; }

.btn-rule:hover { background: rgba(255,255,255,0.1) !important; }

/* ── Blink ──────────────────────────────── */
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.3; }
}

/* ── Feature Card ───────────────────────── */
.feature-card:hover {
  border-color: rgba(220,38,38,0.4) !important;
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(220,38,38,0.1);
}

/* ── Match Card ─────────────────────────── */
.match-card > div:hover {
  border-color: rgba(220,38,38,0.35) !important;
  box-shadow: 0 8px 32px rgba(220,38,38,0.08);
}

/* ── Bet Button ─────────────────────────── */
.bet-btn:hover:not(:disabled) { transform: scale(1.04); }
.bet-btn:disabled { opacity: 0.4 !important; cursor: not-allowed !important; }

/* ── Heat Bar ───────────────────────────── */
.heat-bar {
  height: 4px;
  background: #1e293b;
  border-radius: 999px;
  overflow: hidden;
  margin: 4px 0;
}
.heat-fill {
  height: 100%;
  background: linear-gradient(90deg, #dc2626, #f97316);
  border-radius: 999px;
  transition: width 1s ease;
}
</style>
