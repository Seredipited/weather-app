<template>
  <div class="stats-page">
    <div class="page-header">
      <h3><i class="fas fa-chart-bar"></i> 实况排行统计</h3>
    </div>

    <!-- 统计卡片 -->
    <div class="stats-cards">
      <div class="stat-card" v-for="(card, idx) in statCards" :key="idx" :style="{ background: card.gradient }">
        <div class="stat-icon">{{ card.icon }}</div>
        <div class="stat-info">
          <div class="stat-value">{{ card.value }}</div>
          <div class="stat-label">{{ card.label }}</div>
        </div>
      </div>
    </div>

    <!-- 排行表格 -->
    <div class="stats-table-wrapper">
      <div class="table-header">
        <span class="table-title">全国城市温度排行</span>
        <div class="table-filters">
          <select v-model="filterProvince" class="filter-select">
            <option value="">全部省份</option>
            <option value="海南">海南</option>
            <option value="云南">云南</option>
            <option value="广东">广东</option>
            <option value="福建">福建</option>
          </select>
        </div>
      </div>
      <table class="stats-table">
        <thead>
          <tr>
            <th>排名</th>
            <th>城市</th>
            <th>省份</th>
            <th @click="sortBy('temp')" class="sortable">
              最高温 <i :class="sortKey === 'temp' ? (sortOrder === 'asc' ? 'fas fa-sort-up' : 'fas fa-sort-down') : 'fas fa-sort'"></i>
            </th>
            <th @click="sortBy('lowTemp')" class="sortable">
              最低温 <i :class="sortKey === 'lowTemp' ? (sortOrder === 'asc' ? 'fas fa-sort-up' : 'fas fa-sort-down') : 'fas fa-sort'"></i>
            </th>
            <th @click="sortBy('humidity')" class="sortable">
              湿度 <i :class="sortKey === 'humidity' ? (sortOrder === 'asc' ? 'fas fa-sort-up' : 'fas fa-sort-down') : 'fas fa-sort'"></i>
            </th>
            <th @click="sortBy('aqi')" class="sortable">
              空气质量 <i :class="sortKey === 'aqi' ? (sortOrder === 'asc' ? 'fas fa-sort-up' : 'fas fa-sort-down') : 'fas fa-sort'"></i>
            </th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, idx) in filteredSortedData" :key="item.city">
            <td><span class="rank-badge" :class="'rank-' + (idx + 1)">{{ idx + 1 }}</span></td>
            <td class="city-cell">{{ item.city }}</td>
            <td>{{ item.province }}</td>
            <td class="temp-high">{{ item.temp }}°C</td>
            <td class="temp-low">{{ item.lowTemp }}°C</td>
            <td>{{ item.humidity }}%</td>
            <td><span class="aqi-badge" :class="getAqiClass(item.aqi)">{{ item.aqi }}</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const allCities = [
  { city: '乐东', province: '海南', temp: 29.3, lowTemp: 22.1, humidity: 78, aqi: 35 },
  { city: '昌江', province: '海南', temp: 28.8, lowTemp: 21.5, humidity: 82, aqi: 42 },
  { city: '景洪', province: '云南', temp: 28.8, lowTemp: 15.2, humidity: 65, aqi: 55 },
  { city: '东川', province: '云南', temp: 28.8, lowTemp: 12.8, humidity: 45, aqi: 48 },
  { city: '保亭', province: '海南', temp: 28.5, lowTemp: 21.8, humidity: 80, aqi: 38 },
  { city: '元谋', province: '云南', temp: 28.5, lowTemp: 10.5, humidity: 35, aqi: 62 },
  { city: '三亚', province: '海南', temp: 27.7, lowTemp: 22.0, humidity: 75, aqi: 30 },
  { city: '元江', province: '云南', temp: 27.6, lowTemp: 14.3, humidity: 55, aqi: 58 },
  { city: '儋州', province: '海南', temp: 27.5, lowTemp: 21.2, humidity: 79, aqi: 40 },
  { city: '勐腊', province: '云南', temp: 27.5, lowTemp: 16.8, humidity: 72, aqi: 45 },
  { city: '海口', province: '海南', temp: 26.8, lowTemp: 20.5, humidity: 76, aqi: 33 },
  { city: '福州', province: '福建', temp: 25.2, lowTemp: 18.3, humidity: 68, aqi: 52 }
]

const statCards = [
  { icon: '🌡️', value: '29.3°C', label: '全国最高温', gradient: 'linear-gradient(135deg, #ff6b6b, #ee5a5a)' },
  { icon: '💧', value: '82%', label: '最高湿度', gradient: 'linear-gradient(135deg, #56ccf2, #2f80ed)' },
  { icon: '🌬️', value: '12km/h', label: '最大风速', gradient: 'linear-gradient(135deg, #a8edea, #fed6e3)' },
  { icon: '😷', value: '30', label: '最优AQI', gradient: 'linear-gradient(135deg, #d299c2, #fef9d7)' }
]

const sortKey = ref('temp')
const sortOrder = ref('desc')
const filterProvince = ref('')

const sortBy = (key) => {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'desc'
  }
}

const filteredSortedData = computed(() => {
  let data = [...allCities]
  if (filterProvince.value) {
    data = data.filter(c => c.province === filterProvince.value)
  }
  data.sort((a, b) => {
    return sortOrder.value === 'asc' ? a[sortKey.value] - b[sortKey.value] : b[sortKey.value] - a[sortKey.value]
  })
  return data
})

const getAqiClass = (aqi) => {
  if (aqi <= 50) return 'aqi-excellent'
  if (aqi <= 100) return 'aqi-good'
  if (aqi <= 150) return 'aqi-light'
  return 'aqi-moderate'
}
</script>

<style scoped>
.stats-page {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.page-header h3 {
  font-size: 1rem;
  color: #333;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.page-header h3 i {
  color: #2d8bc9;
}

/* 统计卡片 */
.stats-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.stat-card {
  border-radius: 0.5rem;
  padding: 1.2rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  color: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.stat-icon {
  font-size: 2rem;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
}

.stat-label {
  font-size: 0.85rem;
  opacity: 0.9;
}

/* 表格 */
.stats-table-wrapper {
  background: #fff;
  border-radius: 0.5rem;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.table-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.8rem 1rem;
  border-bottom: 1px solid #e8e8e8;
}

.table-title {
  font-weight: 600;
  color: #333;
}

.filter-select {
  padding: 0.3rem 0.6rem;
  border: 1px solid #ddd;
  border-radius: 0.3rem;
  font-size: 0.85rem;
}

.stats-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.85rem;
}

.stats-table th {
  background: #f8f9fa;
  padding: 0.8rem;
  text-align: center;
  font-weight: 500;
  color: #666;
  border-bottom: 1px solid #e8e8e8;
  white-space: nowrap;
}

.stats-table th.sortable {
  cursor: pointer;
  user-select: none;
}

.stats-table th.sortable:hover {
  background: #e8f4fc;
  color: #2d8bc9;
}

.stats-table td {
  padding: 0.7rem 0.8rem;
  text-align: center;
  border-bottom: 1px solid #f0f0f0;
}

.stats-table tbody tr:hover {
  background: #f8f9fa;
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

.city-cell {
  font-weight: 500;
}

.temp-high { color: #e74c3c; font-weight: 600; }
.temp-low { color: #2d8bc9; }

.aqi-badge {
  padding: 0.15rem 0.5rem;
  border-radius: 0.3rem;
  font-size: 0.75rem;
  font-weight: 500;
}

.aqi-excellent { background: #d4edda; color: #155724; }
.aqi-good { background: #fff3cd; color: #856404; }
.aqi-light { background: #ffe0b2; color: #e65100; }
.aqi-moderate { background: #f8d7da; color: #721c24; }
</style>
