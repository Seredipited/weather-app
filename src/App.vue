<template>
  <div class="app-container">
    <!-- 顶部导航栏 -->
    <header class="top-nav">
      <div class="nav-brand">
        <i class="fas fa-cloud-sun"></i>
        <span>中国气象站</span>
      </div>
      <nav class="nav-tabs">
        <a
          v-for="tab in tabs"
          :key="tab.key"
          class="nav-tab"
          :class="{ active: currentTab === tab.key }"
          @click="currentTab = tab.key"
        >
          <i :class="tab.icon"></i>
          {{ tab.label }}
        </a>
      </nav>
      <div class="nav-right">
        <span class="time-display">{{ currentTime }}</span>
        <span class="admin-badge"><i class="fas fa-user-circle"></i> 管理员</span>
      </div>
    </header>

    <!-- 主内容区 -->
    <main class="main-content">
      <CityWeather v-if="currentTab === 'weather'" />
      <ForecastManage v-if="currentTab === 'forecast'" />
      <StatsAnalysis v-if="currentTab === 'stats'" />
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import CityWeather from './views/CityWeather.vue'
import ForecastManage from './views/ForecastManage.vue'
import StatsAnalysis from './views/StatsAnalysis.vue'

const currentTab = ref('weather')
const currentTime = ref('')

const tabs = [
  { key: 'weather', label: '城市天气', icon: 'fas fa-city' },
  { key: 'forecast', label: '预报管理', icon: 'fas fa-calendar-alt' },
  { key: 'stats', label: '实况排行', icon: 'fas fa-chart-bar' }
]

const updateTime = () => {
  const now = new Date()
  currentTime.value = now.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' })
}

let timer
onMounted(() => {
  updateTime()
  timer = setInterval(updateTime, 1000)
})
onUnmounted(() => {
  clearInterval(timer)
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif;
  background: #f0f2f5;
}

.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* ===== 顶部导航栏 ===== */
.top-nav {
  display: flex;
  align-items: center;
  background: linear-gradient(90deg, #1a5f9e 0%, #2d8bc9 50%, #1a5f9e 100%);
  padding: 0 1.5rem;
  height: 56px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
  flex-shrink: 0;
}

.nav-brand {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  color: #fff;
  font-size: 1.1rem;
  font-weight: 600;
  margin-right: 2rem;
  white-space: nowrap;
}

.nav-brand i {
  font-size: 1.4rem;
  color: #fbbf24;
}

/* 导航标签 - 均分布局 */
.nav-tabs {
  display: flex;
  flex: 1;
  gap: 0;
}

.nav-tab {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  padding: 0 1.5rem;
  height: 56px;
  color: rgba(255,255,255,0.85);
  text-decoration: none;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.2s;
  border-bottom: 3px solid transparent;
  white-space: nowrap;
  flex: 1;
  max-width: 160px;
}

.nav-tab:hover {
  background: rgba(255,255,255,0.1);
  color: #fff;
}

.nav-tab.active {
  background: rgba(255,255,255,0.15);
  color: #fff;
  border-bottom-color: #fbbf24;
}

.nav-tab i {
  font-size: 0.9rem;
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-left: auto;
}

.time-display {
  color: rgba(255,255,255,0.9);
  font-size: 0.9rem;
  font-weight: 500;
}

.admin-badge {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  color: rgba(255,255,255,0.85);
  font-size: 0.8rem;
  background: rgba(255,255,255,0.15);
  padding: 0.3rem 0.8rem;
  border-radius: 1rem;
}

/* 主内容 */
.main-content {
  flex: 1;
  padding: 1rem;
  overflow-y: auto;
}

/* 响应式 */
@media (max-width: 768px) {
  .top-nav {
    flex-wrap: wrap;
    height: auto;
    padding: 0.5rem;
  }

  .nav-brand {
    margin-right: 0;
    margin-bottom: 0.5rem;
  }

  .nav-tabs {
    width: 100%;
  }

  .nav-tab {
    flex: 1;
    padding: 0.6rem;
    height: 40px;
    font-size: 0.8rem;
  }

  .nav-right {
    display: none;
  }

  .main-content {
    padding: 0.5rem;
  }
}
</style>
