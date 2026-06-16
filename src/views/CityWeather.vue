<template>
  <div class="weather-page">
    <!-- 顶部天气概览栏 -->
    <div class="weather-header">
      <div class="header-left">
        <div class="header-location">
          <i class="fas fa-map-marker-alt"></i>
          <span>{{ selectedCity }}</span>
        </div>
        <div class="header-time">
          <i class="fas fa-clock"></i>
          <span>{{ currentDateTime }}</span>
        </div>
      </div>
      <div class="header-main">
        <div class="header-temp">
          <span class="big-temp">{{ currentWeather.temp }}</span>
          <span class="temp-unit">°C</span>
        </div>
        <div class="header-weather">
          <span class="weather-icon">{{ getWeatherIcon(currentWeather.description) }}</span>
          <span class="weather-text">{{ currentWeather.description }}</span>
        </div>
      </div>
      <div class="header-stats">
        <div class="stat-item">
          <i class="fas fa-tint"></i>
          <span class="stat-label">降水</span>
          <span class="stat-value">{{ currentWeather.precipitation }}mm</span>
        </div>
        <div class="stat-item">
          <i class="fas fa-location-arrow"></i>
          <span class="stat-label">{{ currentWeather.windDirection }}</span>
          <span class="stat-value">{{ currentWeather.windLevel }}</span>
        </div>
        <div class="stat-item">
          <i class="fas fa-tint"></i>
          <span class="stat-label">相对湿度</span>
          <span class="stat-value">{{ currentWeather.humidity }}%</span>
        </div>
        <div class="stat-item">
          <i class="fas fa-tachometer-alt"></i>
          <span class="stat-label">气压</span>
          <span class="stat-value">{{ currentWeather.pressure }}hpa</span>
        </div>
      </div>
      <!-- 7天预报栅格 -->
      <div class="forecast-grid">
        <div
          v-for="(day, idx) in currentCityForecast"
          :key="idx"
          class="forecast-cell"
          :class="{ active: hoveredDayIndex === idx }"
          @mouseenter="hoveredDayIndex = idx"
        >
          <div class="forecast-day">{{ day.dayName }}</div>
          <div class="forecast-date">{{ day.date }}</div>
          <div class="forecast-icon">{{ getWeatherIcon(day.description) }}</div>
          <div class="forecast-temp">{{ day.tempHigh }}°C/{{ day.tempLow }}°C</div>
          <div class="forecast-desc">{{ day.description }}</div>
          <div class="forecast-wind">{{ day.windLevel }}</div>
        </div>
      </div>
    </div>

    <!-- 中间内容区：左侧卫星图 + 中间小图 + 右侧排行 -->
    <div class="content-split">
      <!-- 左侧卫星云图 -->
      <div class="left-panel">
        <div class="panel-title">
          <i class="fas fa-satellite"></i>
          <span>卫星云图</span>
          <span class="panel-sub">{{ currentCityData.satellite.time }}</span>
        </div>
        <div class="satellite-view">
          <img
            v-if="!imageError"
            :src="satelliteImage"
            alt="卫星云图"
            class="satellite-img"
            @error="handleImageError"
          />
          <div v-else class="image-placeholder">
            <i class="fas fa-image"></i>
            <span>卫星云图加载失败</span>
            <span class="placeholder-sub">请检查网络连接</span>
          </div>
        </div>
      </div>

      <!-- 中间小图列表 -->
      <div class="middle-panel">
        <div class="panel-title">
          <i class="fas fa-images"></i>
          <span>气象图集</span>
        </div>
        <div class="thumbnail-list-vertical">
          <div
            v-for="(img, idx) in satelliteThumbnails"
            :key="idx"
            class="thumb-item-vertical"
            :class="{ active: activeThumb === idx }"
            @mouseenter="onThumbHover(idx)"
          >
            <div class="thumb-img-wrap-vertical">
              <img
                v-if="img.src && !img.error"
                :src="img.src"
                :alt="img.label"
                @error="handleThumbError(idx)"
              />
              <div v-else class="thumb-placeholder">
                <i class="fas fa-image"></i>
              </div>
            </div>
            <span class="thumb-label-vertical">{{ img.label }}</span>
          </div>
        </div>
      </div>

      <!-- 右侧实况排行 -->
      <div class="right-panel">
        <div class="panel-title">
          <i class="fas fa-list-ol"></i>
          <span>实况排行</span>
        </div>
        <!-- 排序标签 -->
        <div class="sort-tabs">
          <a
            v-for="tab in sortTabs"
            :key="tab.key"
            class="sort-tab"
            :class="{ active: sortKey === tab.key }"
            @click="setSort(tab.key)"
          >
            {{ tab.label }}
          </a>
        </div>
        <!-- 排行表格 -->
        <div class="rank-table-wrapper">
          <table class="rank-table">
            <thead>
              <tr>
                <th>排名</th>
                <th>城市</th>
                <th>省份</th>
                <th>{{ sortLabel }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="(item, idx) in sortedRankData"
                :key="item.city"
                @mouseenter="onRankHover(item)"
                :class="{ 'row-hover': hoveredRankCity === item.city }"
              >
                <td class="rank-num">
                  <span class="rank-badge" :class="'rank-' + (idx + 1)">{{ idx + 1 }}</span>
                </td>
                <td class="city-name">{{ item.city }}</td>
                <td class="province">{{ item.province }}</td>
                <td class="rank-value">{{ item.value }}{{ item.unit }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="rank-footer">
          根据今日00时至{{ currentHour }}时整点实况资料统计
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// ============ 城市数据 ============
const allCities = [
  { city: '乐东', province: '海南', temp: 29.3, lowTemp: 22.1, humidity: 78, windSpeed: 8, pressure: 1005, precipitation: 0.2, aqi: 35, uv: 9 },
  { city: '昌江', province: '海南', temp: 28.8, lowTemp: 21.5, humidity: 82, windSpeed: 6, pressure: 1006, precipitation: 0.5, aqi: 42, uv: 8 },
  { city: '景洪', province: '云南', temp: 28.8, lowTemp: 15.2, humidity: 65, windSpeed: 5, pressure: 1012, precipitation: 0, aqi: 55, uv: 7 },
  { city: '东川', province: '云南', temp: 28.8, lowTemp: 12.8, humidity: 45, windSpeed: 12, pressure: 1010, precipitation: 0, aqi: 48, uv: 9 },
  { city: '保亭', province: '海南', temp: 28.5, lowTemp: 21.8, humidity: 80, windSpeed: 7, pressure: 1005, precipitation: 0.3, aqi: 38, uv: 8 },
  { city: '元谋', province: '云南', temp: 28.5, lowTemp: 10.5, humidity: 35, windSpeed: 9, pressure: 1015, precipitation: 0, aqi: 62, uv: 9 },
  { city: '三亚', province: '海南', temp: 27.7, lowTemp: 22.0, humidity: 75, windSpeed: 10, pressure: 1007, precipitation: 0.1, aqi: 30, uv: 7 },
  { city: '元江', province: '云南', temp: 27.6, lowTemp: 14.3, humidity: 55, windSpeed: 4, pressure: 1013, precipitation: 0, aqi: 58, uv: 8 },
  { city: '儋州', province: '海南', temp: 27.5, lowTemp: 21.2, humidity: 79, windSpeed: 11, pressure: 1006, precipitation: 0.4, aqi: 40, uv: 7 },
  { city: '勐腊', province: '云南', temp: 27.5, lowTemp: 16.8, humidity: 72, windSpeed: 3, pressure: 1011, precipitation: 0.1, aqi: 45, uv: 6 }
]

// 选中城市
const selectedCity = ref('京山')
const hoveredRankCity = ref(null)
const hoveredDayIndex = ref(0)
const imageError = ref(false)
const activeThumb = ref(0)

// 当前城市天气
const currentWeather = ref({
  temp: 8.4,
  description: '多云',
  humidity: 63,
  windDirection: '东南风',
  windLevel: '3级',
  pressure: 1014,
  precipitation: 0,
  visibility: 15
})

const currentCityData = ref({
  satellite: { time: '01-28 08:30 (UTC)' }
})

// 7天预报
const currentCityForecast = ref([
  { dayName: '今天', date: '01/28', tempHigh: 10, tempLow: 1, description: '多云', windLevel: '微风' },
  { dayName: '明天', date: '01/29', tempHigh: 8, tempLow: 2, description: '小雨', windLevel: '微风' },
  { dayName: '后天', date: '01/30', tempHigh: 5, tempLow: 2, description: '雨夹雪', windLevel: '3~4级' },
  { dayName: '周六', date: '01/31', tempHigh: 9, tempLow: 0, description: '多云转阴', windLevel: '微风' },
  { dayName: '周日', date: '02/01', tempHigh: 12, tempLow: 1, description: '晴转阴', windLevel: '微风' },
  { dayName: '周一', date: '02/02', tempHigh: 16, tempLow: 3, description: '晴转阴', windLevel: '微风' },
  { dayName: '周二', date: '02/03', tempHigh: 13, tempLow: 4, description: '晴转阴', windLevel: '微风' }
])

// 卫星云图缩略图 - 使用占位图避免加载失败
const satelliteThumbnails = ref([
  { src: 'https://picsum.photos/200/150?random=1', label: '全国24小时\n降水量预报', error: false },
  { src: 'https://picsum.photos/200/150?random=2', label: 'FY-4B', error: false },
  { src: 'https://picsum.photos/200/150?random=3', label: '每日天气\n提示', error: false },
  { src: 'https://picsum.photos/200/150?random=4', label: '交通气象\n预报', error: false }
])

const satelliteImage = ref(satelliteThumbnails.value[0].src)

// 天气图标映射
const weatherIcons = {
  '晴': '☀️', '多云': '⛅', '阴': '☁️', '小雨': '🌧️',
  '中雨': '🌧️', '大雨': '🌧️', '雷阵雨': '⛈️', '阵雨': '🌦️',
  '雪': '❄️', '雨夹雪': '🌨️', '雾': '🌫️', '霾': '🌫️',
  '多云转阴': '⛅', '晴转阴': '☀️'
}

const getWeatherIcon = (desc) => {
  if (!desc) return '❓'
  for (const key in weatherIcons) {
    if (desc.includes(key)) return weatherIcons[key]
  }
  return '☀️'
}

// ============ 时间 ============
const currentDateTime = computed(() => {
  const now = new Date()
  return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`
})

const currentHour = computed(() => {
  return new Date().getHours()
})

// ============ 排序功能 ============
const sortKey = ref('temp')
const sortOrder = ref('desc')

const sortTabs = [
  { key: 'temp', label: '今日高温' },
  { key: 'lowTemp', label: '今日低温' },
  { key: 'tempDiff', label: '昼夜温差' },
  { key: 'precipitation', label: '24小时降水' }
]

const sortLabel = computed(() => {
  const map = { temp: '最高温度', lowTemp: '最低温度', tempDiff: '昼夜温差', precipitation: '降水量' }
  return map[sortKey.value] || '最高温度'
})

const setSort = (key) => {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'desc'
  }
}

const sortedRankData = computed(() => {
  const data = allCities.map(c => ({
    ...c,
    value: sortKey.value === 'tempDiff' ? (c.temp - c.lowTemp).toFixed(1) : c[sortKey.value],
    unit: sortKey.value === 'precipitation' ? 'mm' : '°C'
  }))
  data.sort((a, b) => sortOrder.value === 'asc' ? a.value - b.value : b.value - a.value)
  return data
})

// ============ 鼠标交互 ============
const onThumbHover = (idx) => {
  activeThumb.value = idx
  if (!satelliteThumbnails.value[idx].error) {
    satelliteImage.value = satelliteThumbnails.value[idx].src
  }
}

const onRankHover = (item) => {
  hoveredRankCity.value = item.city
}

const handleImageError = () => {
  imageError.value = true
}

const handleThumbError = (idx) => {
  satelliteThumbnails.value[idx].error = true
  if (activeThumb.value === idx) {
    satelliteImage.value = ''
  }
}
</script>

<style scoped>
.weather-page {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

/* ===== 顶部天气概览 ===== */
.weather-header {
  background: linear-gradient(135deg, #1a5f9e 0%, #2d8bc9 50%, #1a5f9e 100%);
  border-radius: 0.5rem;
  padding: 1rem 1.5rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  color: #fff;
  flex-wrap: wrap;
}

.header-left {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.header-location {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 1rem;
}

.header-location i {
  color: #fbbf24;
}

.header-time {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  color: rgba(255,255,255,0.9);
}

.header-main {
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.header-temp {
  display: flex;
  align-items: flex-start;
}

.big-temp {
  font-size: 3.5rem;
  font-weight: 300;
  line-height: 1;
}

.temp-unit {
  font-size: 1.2rem;
  margin-top: 0.3rem;
}

.header-weather {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.2rem;
}

.weather-icon {
  font-size: 2.5rem;
}

.weather-text {
  font-size: 0.9rem;
}

/* 基础数据 */
.header-stats {
  display: flex;
  gap: 1.5rem;
  margin-left: auto;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.2rem;
}

.stat-item i {
  font-size: 1rem;
  color: rgba(255,255,255,0.8);
}

.stat-label {
  font-size: 0.75rem;
  color: rgba(255,255,255,0.8);
}

.stat-value {
  font-size: 0.9rem;
  font-weight: 500;
}

/* 7天预报栅格 */
.forecast-grid {
  display: flex;
  flex: 1;
  gap: 0;
  margin-left: auto;
  min-width: 0;
}

.forecast-cell {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
  padding: 0.6rem 0.3rem;
  border-left: 1px solid rgba(255,255,255,0.15);
  cursor: pointer;
  transition: background 0.2s;
  min-width: 0;
}

.forecast-cell:first-child {
  border-left: none;
}

.forecast-cell:hover,
.forecast-cell.active {
  background: rgba(255,255,255,0.1);
}

.forecast-day {
  font-size: 0.8rem;
  font-weight: 500;
}

.forecast-date {
  font-size: 0.7rem;
  color: rgba(255,255,255,0.8);
}

.forecast-icon {
  font-size: 1.8rem;
  line-height: 1;
}

.forecast-temp {
  font-size: 0.8rem;
  font-weight: 500;
}

.forecast-desc {
  font-size: 0.7rem;
  color: rgba(255,255,255,0.9);
}

.forecast-wind {
  font-size: 0.7rem;
  color: rgba(255,255,255,0.7);
}

/* ===== 中间内容区分栏 ===== */
.content-split {
  display: flex;
  gap: 0.8rem;
  flex: 1;
}

.left-panel {
  flex: 1.5;
  background: #fff;
  border-radius: 0.5rem;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.middle-panel {
  flex: 0 0 120px;
  background: #fff;
  border-radius: 0.5rem;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.right-panel {
  flex: 1;
  background: #fff;
  border-radius: 0.5rem;
  display: flex;
  flex-direction: column;
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.8rem 1rem;
  border-bottom: 1px solid #e8e8e8;
  font-size: 0.9rem;
  font-weight: 600;
  color: #333;
}

.panel-title i {
  color: #2d8bc9;
}

.panel-sub {
  margin-left: auto;
  font-size: 0.75rem;
  color: #999;
  font-weight: 400;
}

/* 卫星云图 */
.satellite-view {
  flex: 1;
  position: relative;
  background: #f5f7fa;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.satellite-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  color: #999;
  padding: 2rem;
}

.image-placeholder i {
  font-size: 3rem;
}

.placeholder-sub {
  font-size: 0.8rem;
  color: #bbb;
}

/* 中间竖排缩略图 */
.thumbnail-list-vertical {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0;
  overflow-y: auto;
}

.thumb-item-vertical {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0.5rem;
  cursor: pointer;
  border-bottom: 1px solid #e8e8e8;
  transition: background 0.2s;
  gap: 0.3rem;
  flex: 1;
  justify-content: center;
}

.thumb-item-vertical:last-child {
  border-bottom: none;
}

.thumb-item-vertical:hover,
.thumb-item-vertical.active {
  background: #e8f4fc;
}

.thumb-img-wrap-vertical {
  width: 100px;
  height: 75px;
  border-radius: 0.3rem;
  overflow: hidden;
  background: #e8e8e8;
}

.thumb-img-wrap-vertical img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.thumb-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #bbb;
  font-size: 1.2rem;
}

.thumb-label-vertical {
  font-size: 0.7rem;
  color: #666;
  text-align: center;
  line-height: 1.3;
  white-space: pre-line;
}

/* ===== 右侧排行 ===== */
.sort-tabs {
  display: flex;
  border-bottom: 1px solid #e8e8e8;
}

.sort-tab {
  flex: 1;
  text-align: center;
  padding: 0.7rem;
  font-size: 0.85rem;
  color: #666;
  cursor: pointer;
  transition: all 0.2s;
  border-bottom: 2px solid transparent;
}

.sort-tab:hover {
  color: #2d8bc9;
  background: #f8f9fa;
}

.sort-tab.active {
  color: #2d8bc9;
  border-bottom-color: #2d8bc9;
  font-weight: 500;
}

/* 排行表格 */
.rank-table-wrapper {
  flex: 1;
  overflow-y: auto;
}

.rank-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.85rem;
}

.rank-table th {
  background: #f8f9fa;
  padding: 0.7rem;
  text-align: center;
  font-weight: 500;
  color: #666;
  border-bottom: 1px solid #e8e8e8;
}

.rank-table td {
  padding: 0.6rem 0.7rem;
  text-align: center;
  border-bottom: 1px solid #f0f0f0;
  color: #333;
}

.rank-table tbody tr {
  transition: background 0.2s;
  cursor: pointer;
}

.rank-table tbody tr:hover,
.rank-table tbody tr.row-hover {
  background: #e8f4fc;
}

.rank-num {
  width: 50px;
}

.rank-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  font-size: 0.8rem;
  font-weight: 600;
  color: #fff;
}

.rank-1 { background: linear-gradient(135deg, #ff6b6b, #ee5a5a); }
.rank-2 { background: linear-gradient(135deg, #ffa502, #ff7f00); }
.rank-3 { background: linear-gradient(135deg, #2ed573, #1dd1a1); }
.rank-badge:not(.rank-1):not(.rank-2):not(.rank-3) {
  background: #e8e8e8;
  color: #666;
}

.city-name {
  font-weight: 500;
}

.province {
  color: #666;
  font-size: 0.8rem;
}

.rank-value {
  font-weight: 600;
  color: #e74c3c;
}

.rank-footer {
  padding: 0.6rem;
  text-align: center;
  font-size: 0.75rem;
  color: #999;
  border-top: 1px solid #f0f0f0;
}

/* 响应式 */
@media (max-width: 1024px) {
  .content-split {
    flex-direction: column;
  }

  .middle-panel {
    flex: 0 0 auto;
  }

  .thumbnail-list-vertical {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .thumb-item-vertical {
    flex: 1 1 50%;
    border-bottom: 1px solid #e8e8e8;
    border-right: 1px solid #e8e8e8;
  }

  .weather-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.8rem;
  }

  .forecast-grid {
    width: 100%;
    margin-left: 0;
    overflow-x: auto;
  }

  .header-stats {
    margin-left: 0;
    width: 100%;
    justify-content: space-around;
  }
}

@media (max-width: 768px) {
  .forecast-cell {
    min-width: 70px;
  }

  .thumbnail-list {
    flex-wrap: wrap;
  }

  .thumb-item {
    flex: 1 1 50%;
    border-bottom: 1px solid #e8e8e8;
  }

  .big-temp {
    font-size: 2.5rem;
  }
}
</style>
