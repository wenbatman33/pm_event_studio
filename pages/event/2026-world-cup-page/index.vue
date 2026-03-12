<template>
  <div class="world-cup-root">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-content">
        <div class="hero-badge">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="10" />
            <path d="M12 2a10 10 0 0 1 0 20" />
            <path d="M2 12h20" />
            <path d="M12 2c2.5 2.5 4 6 4 10s-1.5 7.5-4 10" />
            <path d="M12 2c-2.5 2.5-4 6-4 10s1.5 7.5 4 10" />
          </svg>
          <span class="hero-badge-text">FIFA World Cup 2026</span>
        </div>
        <h1 class="hero-title">
          <span class="gradient">2026世界杯</span><br>
          <span>赛事狂想曲</span>
        </h1>
        <p class="hero-subtitle">美国 · 加拿大 · 墨西哥 | 史上首届48支球队参赛的世界杯</p>
        <div class="hero-tags">
          <span class="tag tag-primary">2026年6月11日 - 7月19日</span>
          <span class="tag tag-accent">104场比赛</span>
          <span class="tag tag-secondary">16座城市</span>
        </div>
      </div>
    </section>

    <!-- Date Selector -->
    <section class="date-selector">
      <div class="date-container">
        <button class="scroll-btn" @click="scrollDates('left')">‹</button>
        <div class="date-scroll" ref="dateScrollRef">
          <button
            class="date-btn"
            :class="{ active: selectedDate === null }"
            @click="selectDate(null)"
          >
            <span class="month">全部</span>
            <span class="day">日期</span>
          </button>
          <button
            v-for="d in uniqueDates"
            :key="d.dateStr"
            class="date-btn"
            :class="{ active: selectedDate === d.dateStr }"
            @click="selectDate(d.dateStr)"
          >
            <span class="month">{{ d.month }}月 周{{ d.weekday }}</span>
            <span class="day">{{ d.day }}</span>
          </button>
        </div>
        <button class="scroll-btn" @click="scrollDates('right')">›</button>
      </div>
    </section>

    <!-- Filter Section -->
    <section class="filter-section">
      <div class="filter-container">
        <span class="filter-label">筛选条件：</span>
        <div class="filter-group">
          <label class="filter-label">赛程阶段</label>
          <select v-model="selectedStage">
            <option value="all">未选择</option>
            <option value="小组赛">小组赛</option>
            <option value="淘汰赛">淘汰赛</option>
          </select>
        </div>
        <div class="filter-group">
          <label class="filter-label">队伍组别</label>
          <select v-model="selectedGroup">
            <option value="all">未选择</option>
            <option v-for="g in groupOptions" :key="g" :value="g">{{ g.length === 1 ? g + '组' : g }}</option>
          </select>
        </div>
      </div>
    </section>

    <!-- Match Grid -->
    <section class="match-grid">
      <div class="match-header">
        <h2 class="match-title">
          赛程列表
          <span class="match-count">共 {{ filteredMatches.length }} 场比赛</span>
        </h2>
      </div>

      <!-- Empty State -->
      <div v-if="filteredMatches.length === 0" class="empty-state">
        <div class="empty-icon">⚽</div>
        <h3 class="empty-title">暂无符合条件的赛事</h3>
        <p class="empty-text">请尝试调整筛选条件或选择其他日期</p>
      </div>

      <!-- Match Cards -->
      <div v-else class="matches">
        <div
          v-for="match in filteredMatches"
          :key="match.id"
          class="match-card"
        >
          <div class="card-header">
            <span class="group-badge" :class="getGroupBadgeClass(match.group)">
              {{ match.group.length === 1 ? match.group + '组' : match.group }}
            </span>
            <span class="stage-label">{{ match.stage }}</span>
          </div>
          <div class="card-body">
            <div class="teams">
              <div class="team">
                <span class="team-flag">{{ countryFlags[match.teamACode] || '🏳️' }}</span>
                <span class="team-name">{{ match.teamA }}</span>
              </div>
              <div class="vs-section">
                <span class="vs-date">{{ formatDate(match.date) }}</span>
                <span class="vs">VS</span>
                <span class="vs-time">{{ match.time }}</span>
              </div>
              <div class="team">
                <span class="team-flag">{{ countryFlags[match.teamBCode] || '🏳️' }}</span>
                <span class="team-name">{{ match.teamB }}</span>
              </div>
            </div>
            <div class="card-footer">
              <div class="match-info">
                <span class="info-item">📅 {{ formatDate(match.date) }}</span>
                <span class="info-item">⏰ {{ match.time }}</span>
              </div>
              <div class="venue">📍 {{ match.venue }}</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer>
      <p class="footer-text">2026 FIFA 世界杯赛事狂想曲</p>
      <p class="footer-small">美国 · 加拿大 · 墨西哥 | 2026年6月11日 - 7月19日</p>
      <p class="footer-small" style="margin-top: 0.5rem;">本页面仅供参考，实际赛程以FIFA官方公布为准</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// ── SEO ──────────────────────────────────────────────
useHead({
  title: '2026世界杯赛事狂想曲',
  meta: [
    { name: 'description', content: '2026 FIFA 世界杯完整赛程表，尽情感受足球的魅力！' },
  ],
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    {
      rel: 'stylesheet',
      href: 'https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;600;700;800&display=swap',
    },
  ],
})

// ── 資料 ──────────────────────────────────────────────
interface Match {
  id: string
  date: string
  time: string
  teamA: string
  teamACode: string
  teamB: string
  teamBCode: string
  group: string
  stage: string
  venue: string
}

const matches: Match[] = [
  {"id":"1","date":"2026-06-11","time":"18:00","teamA":"美国","teamACode":"USA","teamB":"墨西哥","teamBCode":"MEX","group":"A","stage":"小组赛","venue":"墨西哥城阿兹台克球场"},
  {"id":"2","date":"2026-06-11","time":"21:00","teamA":"加拿大","teamACode":"CAN","teamB":"哥伦比亚","teamBCode":"COL","group":"A","stage":"小组赛","venue":"洛杉矶玫瑰碗球场"},
  {"id":"3","date":"2026-06-16","time":"18:00","teamA":"墨西哥","teamACode":"MEX","teamB":"加拿大","teamBCode":"CAN","group":"A","stage":"小组赛","venue":"达拉斯AT&T球场"},
  {"id":"4","date":"2026-06-16","time":"21:00","teamA":"美国","teamACode":"USA","teamB":"哥伦比亚","teamBCode":"COL","group":"A","stage":"小组赛","venue":"纽约大都会球场"},
  {"id":"5","date":"2026-06-21","time":"18:00","teamA":"哥伦比亚","teamACode":"COL","teamB":"墨西哥","teamBCode":"MEX","group":"A","stage":"小组赛","venue":"迈阿密硬石球场"},
  {"id":"6","date":"2026-06-21","time":"18:00","teamA":"加拿大","teamACode":"CAN","teamB":"美国","teamBCode":"USA","group":"A","stage":"小组赛","venue":"西雅图流明球场"},
  {"id":"7","date":"2026-06-12","time":"15:00","teamA":"巴西","teamACode":"BRA","teamB":"塞尔维亚","teamBCode":"SRB","group":"B","stage":"小组赛","venue":"洛杉矶SoFi球场"},
  {"id":"8","date":"2026-06-12","time":"18:00","teamA":"瑞士","teamACode":"SUI","teamB":"喀麦隆","teamBCode":"CAM","group":"B","stage":"小组赛","venue":"旧金山李维斯球场"},
  {"id":"9","date":"2026-06-17","time":"15:00","teamA":"巴西","teamACode":"BRA","teamB":"瑞士","teamBCode":"SUI","group":"B","stage":"小组赛","venue":"休斯顿NRG球场"},
  {"id":"10","date":"2026-06-17","time":"18:00","teamA":"喀麦隆","teamACode":"CAM","teamB":"塞尔维亚","teamBCode":"SRB","group":"B","stage":"小组赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"11","date":"2026-06-22","time":"18:00","teamA":"塞尔维亚","teamACode":"SRB","teamB":"瑞士","teamBCode":"SUI","group":"B","stage":"小组赛","venue":"费城林肯金融球场"},
  {"id":"12","date":"2026-06-22","time":"18:00","teamA":"喀麦隆","teamACode":"CAM","teamB":"巴西","teamBCode":"BRA","group":"B","stage":"小组赛","venue":"波士顿吉列球场"},
  {"id":"13","date":"2026-06-12","time":"21:00","teamA":"阿根廷","teamACode":"ARG","teamB":"沙特阿拉伯","teamBCode":"SAU","group":"C","stage":"小组赛","venue":"纽约大都会球场"},
  {"id":"14","date":"2026-06-13","time":"15:00","teamA":"墨西哥","teamACode":"MEX","teamB":"波兰","teamBCode":"POL","group":"C","stage":"小组赛","venue":"蒙特雷BBVA球场"},
  {"id":"15","date":"2026-06-18","time":"15:00","teamA":"波兰","teamACode":"POL","teamB":"沙特阿拉伯","teamBCode":"SAU","group":"C","stage":"小组赛","venue":"多伦多BMO球场"},
  {"id":"16","date":"2026-06-18","time":"18:00","teamA":"阿根廷","teamACode":"ARG","teamB":"墨西哥","teamBCode":"MEX","group":"C","stage":"小组赛","venue":"瓜达拉哈拉阿科龙球场"},
  {"id":"17","date":"2026-06-23","time":"18:00","teamA":"沙特阿拉伯","teamACode":"SAU","teamB":"墨西哥","teamBCode":"MEX","group":"C","stage":"小组赛","venue":"堪萨斯城箭头球场"},
  {"id":"18","date":"2026-06-23","time":"18:00","teamA":"波兰","teamACode":"POL","teamB":"阿根廷","teamBCode":"ARG","group":"C","stage":"小组赛","venue":"迈阿密硬石球场"},
  {"id":"19","date":"2026-06-13","time":"18:00","teamA":"法国","teamACode":"FRA","teamB":"澳大利亚","teamBCode":"AUS","group":"D","stage":"小组赛","venue":"达拉斯AT&T球场"},
  {"id":"20","date":"2026-06-13","time":"21:00","teamA":"丹麦","teamACode":"DEN","teamB":"突尼斯","teamBCode":"TUN","group":"D","stage":"小组赛","venue":"洛杉矶SoFi球场"},
  {"id":"21","date":"2026-06-19","time":"15:00","teamA":"突尼斯","teamACode":"TUN","teamB":"澳大利亚","teamBCode":"AUS","group":"D","stage":"小组赛","venue":"旧金山李维斯球场"},
  {"id":"22","date":"2026-06-19","time":"18:00","teamA":"法国","teamACode":"FRA","teamB":"丹麦","teamBCode":"DEN","group":"D","stage":"小组赛","venue":"休斯顿NRG球场"},
  {"id":"23","date":"2026-06-24","time":"18:00","teamA":"澳大利亚","teamACode":"AUS","teamB":"丹麦","teamBCode":"DEN","group":"D","stage":"小组赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"24","date":"2026-06-24","time":"18:00","teamA":"突尼斯","teamACode":"TUN","teamB":"法国","teamBCode":"FRA","group":"D","stage":"小组赛","venue":"费城林肯金融球场"},
  {"id":"25","date":"2026-06-14","time":"15:00","teamA":"西班牙","teamACode":"ESP","teamB":"哥斯达黎加","teamBCode":"CRC","group":"E","stage":"小组赛","venue":"洛杉矶玫瑰碗球场"},
  {"id":"26","date":"2026-06-14","time":"18:00","teamA":"德国","teamACode":"GER","teamB":"日本","teamBCode":"JPN","group":"E","stage":"小组赛","venue":"纽约大都会球场"},
  {"id":"27","date":"2026-06-20","time":"15:00","teamA":"日本","teamACode":"JPN","teamB":"哥斯达黎加","teamBCode":"CRC","group":"E","stage":"小组赛","venue":"西雅图流明球场"},
  {"id":"28","date":"2026-06-20","time":"18:00","teamA":"西班牙","teamACode":"ESP","teamB":"德国","teamBCode":"GER","group":"E","stage":"小组赛","venue":"墨西哥城阿兹台克球场"},
  {"id":"29","date":"2026-06-25","time":"18:00","teamA":"日本","teamACode":"JPN","teamB":"西班牙","teamBCode":"ESP","group":"E","stage":"小组赛","venue":"多伦多BMO球场"},
  {"id":"30","date":"2026-06-25","time":"18:00","teamA":"哥斯达黎加","teamACode":"CRC","teamB":"德国","teamBCode":"GER","group":"E","stage":"小组赛","venue":"堪萨斯城箭头球场"},
  {"id":"31","date":"2026-06-14","time":"21:00","teamA":"比利时","teamACode":"BEL","teamB":"加拿大","teamBCode":"CAN","group":"F","stage":"小组赛","venue":"温哥华BC体育场"},
  {"id":"32","date":"2026-06-15","time":"15:00","teamA":"摩洛哥","teamACode":"MAR","teamB":"克罗地亚","teamBCode":"CRO","group":"F","stage":"小组赛","venue":"旧金山李维斯球场"},
  {"id":"33","date":"2026-06-20","time":"21:00","teamA":"比利时","teamACode":"BEL","teamB":"摩洛哥","teamBCode":"MAR","group":"F","stage":"小组赛","venue":"达拉斯AT&T球场"},
  {"id":"34","date":"2026-06-21","time":"15:00","teamA":"克罗地亚","teamACode":"CRO","teamB":"加拿大","teamBCode":"CAN","group":"F","stage":"小组赛","venue":"蒙特雷BBVA球场"},
  {"id":"35","date":"2026-06-26","time":"18:00","teamA":"克罗地亚","teamACode":"CRO","teamB":"比利时","teamBCode":"BEL","group":"F","stage":"小组赛","venue":"洛杉矶SoFi球场"},
  {"id":"36","date":"2026-06-26","time":"18:00","teamA":"加拿大","teamACode":"CAN","teamB":"摩洛哥","teamBCode":"MAR","group":"F","stage":"小组赛","venue":"休斯顿NRG球场"},
  {"id":"37","date":"2026-06-15","time":"18:00","teamA":"英格兰","teamACode":"ENG","teamB":"伊朗","teamBCode":"IRN","group":"G","stage":"小组赛","venue":"纽约大都会球场"},
  {"id":"38","date":"2026-06-15","time":"21:00","teamA":"美国","teamACode":"USA","teamB":"威尔士","teamBCode":"WAL","group":"G","stage":"小组赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"39","date":"2026-06-21","time":"15:00","teamA":"威尔士","teamACode":"WAL","teamB":"伊朗","teamBCode":"IRN","group":"G","stage":"小组赛","venue":"费城林肯金融球场"},
  {"id":"40","date":"2026-06-21","time":"21:00","teamA":"英格兰","teamACode":"ENG","teamB":"美国","teamBCode":"USA","group":"G","stage":"小组赛","venue":"达拉斯AT&T球场"},
  {"id":"41","date":"2026-06-27","time":"18:00","teamA":"伊朗","teamACode":"IRN","teamB":"美国","teamBCode":"USA","group":"G","stage":"小组赛","venue":"迈阿密硬石球场"},
  {"id":"42","date":"2026-06-27","time":"18:00","teamA":"威尔士","teamACode":"WAL","teamB":"英格兰","teamBCode":"ENG","group":"G","stage":"小组赛","venue":"波士顿吉列球场"},
  {"id":"43","date":"2026-06-16","time":"15:00","teamA":"葡萄牙","teamACode":"POR","teamB":"加纳","teamBCode":"GHA","group":"H","stage":"小组赛","venue":"洛杉矶玫瑰碗球场"},
  {"id":"44","date":"2026-06-16","time":"21:00","teamA":"乌拉圭","teamACode":"URU","teamB":"韩国","teamBCode":"KOR","group":"H","stage":"小组赛","venue":"西雅图流明球场"},
  {"id":"45","date":"2026-06-22","time":"15:00","teamA":"韩国","teamACode":"KOR","teamB":"加纳","teamBCode":"GHA","group":"H","stage":"小组赛","venue":"多伦多BMO球场"},
  {"id":"46","date":"2026-06-22","time":"21:00","teamA":"葡萄牙","teamACode":"POR","teamB":"乌拉圭","teamBCode":"URU","group":"H","stage":"小组赛","venue":"堪萨斯城箭头球场"},
  {"id":"47","date":"2026-06-28","time":"18:00","teamA":"加纳","teamACode":"GHA","teamB":"乌拉圭","teamBCode":"URU","group":"H","stage":"小组赛","venue":"蒙特雷BBVA球场"},
  {"id":"48","date":"2026-06-28","time":"18:00","teamA":"韩国","teamACode":"KOR","teamB":"葡萄牙","teamBCode":"POR","group":"H","stage":"小组赛","venue":"瓜达拉哈拉阿科龙球场"},
  {"id":"49","date":"2026-06-17","time":"15:00","teamA":"荷兰","teamACode":"NED","teamB":"塞内加尔","teamBCode":"SEN","group":"I","stage":"小组赛","venue":"迈阿密硬石球场"},
  {"id":"50","date":"2026-06-17","time":"21:00","teamA":"厄瓜多尔","teamACode":"ECU","teamB":"卡塔尔","teamBCode":"QAT","group":"I","stage":"小组赛","venue":"温哥华BC体育场"},
  {"id":"51","date":"2026-06-23","time":"15:00","teamA":"卡塔尔","teamACode":"QAT","teamB":"塞内加尔","teamBCode":"SEN","group":"I","stage":"小组赛","venue":"洛杉矶SoFi球场"},
  {"id":"52","date":"2026-06-23","time":"21:00","teamA":"荷兰","teamACode":"NED","teamB":"厄瓜多尔","teamBCode":"ECU","group":"I","stage":"小组赛","venue":"纽约大都会球场"},
  {"id":"53","date":"2026-06-29","time":"18:00","teamA":"塞内加尔","teamACode":"SEN","teamB":"厄瓜多尔","teamBCode":"ECU","group":"I","stage":"小组赛","venue":"旧金山李维斯球场"},
  {"id":"54","date":"2026-06-29","time":"18:00","teamA":"卡塔尔","teamACode":"QAT","teamB":"荷兰","teamBCode":"NED","group":"I","stage":"小组赛","venue":"休斯顿NRG球场"},
  {"id":"55","date":"2026-06-18","time":"15:00","teamA":"意大利","teamACode":"ITA","teamB":"尼日利亚","teamBCode":"NGA","group":"J","stage":"小组赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"56","date":"2026-06-18","time":"21:00","teamA":"智利","teamACode":"CHI","teamB":"埃及","teamBCode":"EGY","group":"J","stage":"小组赛","venue":"费城林肯金融球场"},
  {"id":"57","date":"2026-06-24","time":"15:00","teamA":"埃及","teamACode":"EGY","teamB":"尼日利亚","teamBCode":"NGA","group":"J","stage":"小组赛","venue":"达拉斯AT&T球场"},
  {"id":"58","date":"2026-06-24","time":"21:00","teamA":"意大利","teamACode":"ITA","teamB":"智利","teamBCode":"CHI","group":"J","stage":"小组赛","venue":"波士顿吉列球场"},
  {"id":"59","date":"2026-06-30","time":"18:00","teamA":"尼日利亚","teamACode":"NGA","teamB":"智利","teamBCode":"CHI","group":"J","stage":"小组赛","venue":"西雅图流明球场"},
  {"id":"60","date":"2026-06-30","time":"18:00","teamA":"埃及","teamACode":"EGY","teamB":"意大利","teamBCode":"ITA","group":"J","stage":"小组赛","venue":"多伦多BMO球场"},
  {"id":"61","date":"2026-06-19","time":"15:00","teamA":"奥地利","teamACode":"AUT","teamB":"秘鲁","teamBCode":"PER","group":"K","stage":"小组赛","venue":"堪萨斯城箭头球场"},
  {"id":"62","date":"2026-06-19","time":"21:00","teamA":"乌克兰","teamACode":"UKR","teamB":"巴拉圭","teamBCode":"PAR","group":"K","stage":"小组赛","venue":"蒙特雷BBVA球场"},
  {"id":"63","date":"2026-06-25","time":"15:00","teamA":"巴拉圭","teamACode":"PAR","teamB":"秘鲁","teamBCode":"PER","group":"K","stage":"小组赛","venue":"瓜达拉哈拉阿科龙球场"},
  {"id":"64","date":"2026-06-25","time":"21:00","teamA":"奥地利","teamACode":"AUT","teamB":"乌克兰","teamBCode":"UKR","group":"K","stage":"小组赛","venue":"迈阿密硬石球场"},
  {"id":"65","date":"2026-07-01","time":"18:00","teamA":"秘鲁","teamACode":"PER","teamB":"乌克兰","teamBCode":"UKR","group":"K","stage":"小组赛","venue":"温哥华BC体育场"},
  {"id":"66","date":"2026-07-01","time":"18:00","teamA":"巴拉圭","teamACode":"PAR","teamB":"奥地利","teamBCode":"AUT","group":"K","stage":"小组赛","venue":"洛杉矶玫瑰碗球场"},
  {"id":"67","date":"2026-06-20","time":"15:00","teamA":"捷克","teamACode":"CZE","teamB":"瑞典","teamBCode":"SWE","group":"L","stage":"小组赛","venue":"纽约大都会球场"},
  {"id":"68","date":"2026-06-20","time":"21:00","teamA":"丹麦","teamACode":"DEN","teamB":"塞尔维亚","teamBCode":"SRB","group":"L","stage":"小组赛","venue":"洛杉矶SoFi球场"},
  {"id":"69","date":"2026-06-26","time":"15:00","teamA":"塞尔维亚","teamACode":"SRB","teamB":"瑞典","teamBCode":"SWE","group":"L","stage":"小组赛","venue":"旧金山李维斯球场"},
  {"id":"70","date":"2026-06-26","time":"21:00","teamA":"捷克","teamACode":"CZE","teamB":"丹麦","teamBCode":"DEN","group":"L","stage":"小组赛","venue":"休斯顿NRG球场"},
  {"id":"71","date":"2026-07-02","time":"18:00","teamA":"瑞典","teamACode":"SWE","teamB":"丹麦","teamBCode":"DEN","group":"L","stage":"小组赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"72","date":"2026-07-02","time":"18:00","teamA":"塞尔维亚","teamACode":"SRB","teamB":"捷克","teamBCode":"CZE","group":"L","stage":"小组赛","venue":"费城林肯金融球场"},
  {"id":"73","date":"2026-07-04","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"纽约大都会球场"},
  {"id":"74","date":"2026-07-04","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"洛杉矶SoFi球场"},
  {"id":"75","date":"2026-07-05","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"达拉斯AT&T球场"},
  {"id":"76","date":"2026-07-05","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"墨西哥城阿兹台克球场"},
  {"id":"77","date":"2026-07-06","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"迈阿密硬石球场"},
  {"id":"78","date":"2026-07-06","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"休斯顿NRG球场"},
  {"id":"79","date":"2026-07-07","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"80","date":"2026-07-07","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"32强","stage":"淘汰赛","venue":"旧金山李维斯球场"},
  {"id":"81","date":"2026-07-09","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"纽约大都会球场"},
  {"id":"82","date":"2026-07-09","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"洛杉矶SoFi球场"},
  {"id":"83","date":"2026-07-10","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"达拉斯AT&T球场"},
  {"id":"84","date":"2026-07-10","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"墨西哥城阿兹台克球场"},
  {"id":"85","date":"2026-07-11","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"迈阿密硬石球场"},
  {"id":"86","date":"2026-07-11","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"休斯顿NRG球场"},
  {"id":"87","date":"2026-07-12","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"亚特兰大梅赛德斯奔驰球场"},
  {"id":"88","date":"2026-07-12","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"16强","stage":"淘汰赛","venue":"旧金山李维斯球场"},
  {"id":"89","date":"2026-07-13","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"半准决赛","stage":"淘汰赛","venue":"达拉斯AT&T球场"},
  {"id":"90","date":"2026-07-13","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"半准决赛","stage":"淘汰赛","venue":"洛杉矶SoFi球场"},
  {"id":"91","date":"2026-07-14","time":"18:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"半准决赛","stage":"淘汰赛","venue":"纽约大都会球场"},
  {"id":"92","date":"2026-07-14","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"半准决赛","stage":"淘汰赛","venue":"墨西哥城阿兹台克球场"},
  {"id":"93","date":"2026-07-15","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"准决赛","stage":"淘汰赛","venue":"达拉斯AT&T球场"},
  {"id":"94","date":"2026-07-16","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"准决赛","stage":"淘汰赛","venue":"纽约大都会球场"},
  {"id":"95","date":"2026-07-19","time":"21:00","teamA":"待定","teamACode":"TBD","teamB":"待定","teamBCode":"TBD","group":"决赛","stage":"淘汰赛","venue":"纽约大都会球场"},
]

const countryFlags: Record<string, string> = {
  USA: "🇺🇸", MEX: "🇲🇽", CAN: "🇨🇦", BRA: "🇧🇷", ARG: "🇦🇷", GER: "🇩🇪",
  FRA: "🇫🇷", ESP: "🇪🇸", ENG: "🏴󠁧󠁢󠁥󠁮󠁧󠁿", ITA: "🇮🇹", POR: "🇵🇹", NED: "🇳🇱",
  BEL: "🇧🇪", CRO: "🇭🇷", URU: "🇺🇾", COL: "🇨🇴", JPN: "🇯🇵", KOR: "🇰🇷",
  AUS: "🇦🇺", SEN: "🇸🇳", MAR: "🇲🇦", NGA: "🇳🇬", GHA: "🇬🇭", EGY: "🇪🇬",
  TUN: "🇹🇳", CAM: "🇨🇲", SUI: "🇨🇭", DEN: "🇩🇰", POL: "🇵🇱", SWE: "🇸🇪",
  WAL: "🏴󠁧󠁢󠁷󠁬󠁳󠁿", SRB: "🇷🇸", CZE: "🇨🇿", AUT: "🇦🇹", UKR: "🇺🇦", QAT: "🇶🇦",
  IRN: "🇮🇷", SAU: "🇸🇦", CRC: "🇨🇷", ECU: "🇪🇨", CHI: "🇨🇱", PER: "🇵🇪",
  PAR: "🇵🇾", TBD: "🏳️",
}

// ── 篩選狀態 ──────────────────────────────────────────
const selectedDate = ref<string | null>(null)
const selectedStage = ref('all')
const selectedGroup = ref('all')
const dateScrollRef = ref<HTMLElement | null>(null)

const groupOptions = ['A','B','C','D','E','F','G','H','I','J','K','L','32强','16强','半准决赛','准决赛','决赛']

// ── 計算唯一日期列表 ──────────────────────────────────
const weekdays = ['日', '一', '二', '三', '四', '五', '六']

const uniqueDates = computed(() => {
  const dateSet = [...new Set(matches.map(m => m.date))].sort()
  return dateSet.map(dateStr => {
    const d = new Date(dateStr)
    return {
      dateStr,
      month: d.getMonth() + 1,
      day: d.getDate(),
      weekday: weekdays[d.getDay()],
    }
  })
})

// ── 篩選後的比賽 ──────────────────────────────────────
const filteredMatches = computed(() => {
  return matches.filter(match => {
    if (selectedDate.value && match.date !== selectedDate.value) return false
    if (selectedStage.value !== 'all' && match.stage !== selectedStage.value) return false
    if (selectedGroup.value !== 'all' && match.group !== selectedGroup.value) return false
    return true
  })
})

// ── 工具函式 ──────────────────────────────────────────
function formatDate(dateStr: string) {
  const d = new Date(dateStr)
  return `${d.getMonth() + 1}月${d.getDate()}日`
}

function getGroupBadgeClass(group: string) {
  if (group === '决赛' || group === '准决赛') return 'final'
  if (group === '半准决赛') return 'semi'
  return ''
}

function selectDate(date: string | null) {
  selectedDate.value = date
}

function scrollDates(dir: 'left' | 'right') {
  if (dateScrollRef.value) {
    dateScrollRef.value.scrollBy({ left: dir === 'right' ? 200 : -200, behavior: 'smooth' })
  }
}
</script>

<style scoped>
.world-cup-root {
  font-family: 'Noto Sans SC', sans-serif;
  background: #1a1a2e;
  color: #fafafa;
  min-height: 100vh;

  --background: #1a1a2e;
  --foreground: #fafafa;
  --card: #242442;
  --card-foreground: #fafafa;
  --primary: #d4a574;
  --primary-foreground: #1a1a2e;
  --secondary: #2d2d4a;
  --secondary-foreground: #fafafa;
  --muted: #333355;
  --muted-foreground: #a0a0a0;
  --accent: #c45c3e;
  --accent-foreground: #fafafa;
  --border: #3a3a5c;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

/* ── Hero ─────────────────────────────── */
.hero {
  position: relative;
  width: 100%;
  height: 50vh;
  min-height: 400px;
  max-height: 600px;
  overflow: hidden;
  background:
    linear-gradient(to bottom, rgba(26, 26, 46, 0.3), rgba(26, 26, 46, 0.5), #1a1a2e),
    url('/static/img/event/2026-world-cup/world-cup-hero.jpg') center/cover no-repeat;
}

.hero-content {
  position: relative;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 1rem;
}

.hero-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--primary);
  margin-bottom: 1rem;
}

.hero-badge-text {
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

.hero-title {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.gradient {
  background: linear-gradient(to right, var(--primary), var(--accent), var(--primary));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: var(--muted-foreground);
  max-width: 600px;
  margin-bottom: 1.5rem;
}

.hero-tags {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.75rem;
}

.tag {
  padding: 0.5rem 1rem;
  border-radius: 9999px;
  font-size: 0.875rem;
  font-weight: 500;
}

.tag-primary {
  background: rgba(212, 165, 116, 0.2);
  border: 1px solid rgba(212, 165, 116, 0.3);
  color: var(--primary);
}

.tag-accent {
  background: rgba(196, 92, 62, 0.2);
  border: 1px solid rgba(196, 92, 62, 0.3);
  color: var(--accent);
}

.tag-secondary {
  background: var(--secondary);
  border: 1px solid var(--border);
  color: var(--secondary-foreground);
}

/* ── Date Selector ────────────────────── */
.date-selector {
  background: rgba(36, 36, 66, 0.5);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  padding: 1rem 0;
}

.date-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.date-scroll {
  flex: 1;
  overflow-x: auto;
  display: flex;
  gap: 0.5rem;
  scrollbar-width: none;
}

.date-scroll::-webkit-scrollbar { display: none; }

.date-btn {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-width: 72px;
  padding: 0.5rem 0.75rem;
  border-radius: 0.5rem;
  background: var(--secondary);
  border: none;
  color: var(--foreground);
  cursor: pointer;
  transition: all 0.2s;
}

.date-btn:hover { background: rgba(45, 45, 74, 0.8); }
.date-btn.active { background: var(--primary); color: var(--primary-foreground); }

.date-btn .month { font-size: 0.75rem; font-weight: 500; }
.date-btn .day   { font-size: 1.25rem; font-weight: 700; }

.scroll-btn {
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: transparent;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--foreground);
  font-size: 1.5rem;
}

/* ── Filter ───────────────────────────── */
.filter-section {
  background: rgba(36, 36, 66, 0.3);
  border-bottom: 1px solid var(--border);
  padding: 1rem 0;
}

.filter-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 1rem;
}

.filter-label {
  font-size: 0.875rem;
  color: var(--muted-foreground);
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

select {
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
  background: var(--secondary);
  border: 1px solid var(--border);
  color: var(--foreground);
  font-size: 0.875rem;
  cursor: pointer;
}

/* ── Match Grid ───────────────────────── */
.match-grid {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.match-header { margin-bottom: 1rem; }

.match-title {
  font-size: 1.25rem;
  font-weight: 700;
}

.match-count {
  font-size: 0.875rem;
  font-weight: 400;
  color: var(--muted-foreground);
  margin-left: 0.5rem;
}

.matches {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1rem;
}

@media (min-width: 768px) {
  .matches { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1024px) {
  .matches { grid-template-columns: repeat(3, 1fr); }
}

/* ── Match Card ───────────────────────── */
.match-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 0.75rem;
  overflow: hidden;
  transition: all 0.3s;
}

.match-card:hover {
  border-color: rgba(212, 165, 116, 0.5);
  box-shadow: 0 10px 30px rgba(212, 165, 116, 0.1);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.5rem 1rem;
  background: rgba(45, 45, 74, 0.5);
  border-bottom: 1px solid var(--border);
}

.group-badge {
  padding: 0.125rem 0.5rem;
  border-radius: 0.25rem;
  font-size: 0.75rem;
  font-weight: 600;
  background: var(--secondary);
}

.group-badge.final {
  background: var(--primary);
  color: var(--primary-foreground);
}

.group-badge.semi {
  background: var(--accent);
}

.stage-label {
  font-size: 0.75rem;
  color: var(--muted-foreground);
}

.card-body { padding: 1rem; }

.teams {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.team {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  flex: 1;
}

.team-flag  { font-size: 2rem; }
.team-name  { font-size: 0.875rem; font-weight: 600; text-align: center; }

.vs-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 1rem;
}

.vs-date { font-size: 0.75rem; color: var(--muted-foreground); }
.vs      { font-size: 1.25rem; font-weight: 700; color: var(--primary); }
.vs-time { font-size: 0.875rem; font-weight: 500; }

.card-footer {
  padding-top: 0.75rem;
  border-top: 1px solid var(--border);
}

.match-info {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  font-size: 0.75rem;
  color: var(--muted-foreground);
}

.info-item {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.venue {
  margin-top: 0.5rem;
  text-align: center;
  font-size: 0.75rem;
  color: var(--muted-foreground);
}

/* ── Empty State ──────────────────────── */
.empty-state {
  text-align: center;
  padding: 4rem 1rem;
}

.empty-icon  { font-size: 4rem; margin-bottom: 1rem; }
.empty-title { font-size: 1.25rem; font-weight: 600; margin-bottom: 0.5rem; }
.empty-text  { color: var(--muted-foreground); }

/* ── Footer ───────────────────────────── */
footer {
  border-top: 1px solid var(--border);
  background: rgba(36, 36, 66, 0.3);
  padding: 2rem 0;
  text-align: center;
}

.footer-text  { font-size: 0.875rem; color: var(--muted-foreground); margin-bottom: 0.5rem; }
.footer-small { font-size: 0.75rem; color: var(--muted-foreground); }
</style>
