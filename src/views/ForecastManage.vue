<template>
  <div class="forecast-page">
    <div class="page-header">
      <h3><i class="fas fa-calendar-alt"></i> 预报管理</h3>
      <div class="header-actions">
        <button class="btn-primary"><i class="fas fa-plus"></i> 新增预报</button>
        <button class="btn-secondary"><i class="fas fa-download"></i> 导出数据</button>
      </div>
    </div>

    <div class="forecast-grid">
      <div v-for="(city, idx) in forecastCities" :key="idx" class="forecast-card">
        <div class="card-header" :style="{ background: city.gradient }">
          <span class="card-city">{{ city.name }}</span>
          <span class="card-date">{{ city.date }}</span>
        </div>
        <div class="card-body">
          <div class="card-main">
            <span class="card-icon">{{ city.icon }}</span>
            <div class="card-temp">
              <span class="temp-high">{{ city.high }}°</span>
              <span class="temp-low">{{ city.low }}°</span>
            </div>
          </div>
          <div class="card-desc">{{ city.weather }}</div>
          <div class="card-details">
            <span><i class="fas fa-tint"></i> {{ city.humidity }}%</span>
            <span><i class="fas fa-wind"></i> {{ city.wind }}</span>
            <span><i class="fas fa-eye"></i> {{ city.visibility }}km</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const forecastCities = ref([
  { name: '北京', date: '01/28', icon: '☀️', high: 26, low: 14, weather: '晴', humidity: 38, wind: '东北风3级', visibility: 15, gradient: 'linear-gradient(135deg, #ff9a56, #ff6b6b)' },
  { name: '上海', date: '01/28', icon: '⛅', high: 28, low: 22, weather: '多云', humidity: 78, wind: '东南风2级', visibility: 8, gradient: 'linear-gradient(135deg, #56ccf2, #2f80ed)' },
  { name: '广州', date: '01/28', icon: '⛈️', high: 32, low: 26, weather: '雷阵雨', humidity: 85, wind: '西南风2级', visibility: 5, gradient: 'linear-gradient(135deg, #a8edea, #fed6e3)' },
  { name: '深圳', date: '01/28', icon: '☀️', high: 30, low: 25, weather: '晴', humidity: 68, wind: '南风3级', visibility: 20, gradient: 'linear-gradient(135deg, #ffecd2, #fcb69f)' },
  { name: '杭州', date: '01/28', icon: '☁️', high: 26, low: 18, weather: '阴', humidity: 62, wind: '东风2级', visibility: 12, gradient: 'linear-gradient(135deg, #d299c2, #fef9d7)' },
  { name: '成都', date: '01/28', icon: '🌧️', high: 22, low: 17, weather: '小雨', humidity: 80, wind: '北风1级', visibility: 6, gradient: 'linear-gradient(135deg, #89f7fe, #66a6ff)' },
  { name: '武汉', date: '01/28', icon: '⛅', high: 27, low: 19, weather: '多云', humidity: 72, wind: '西北风3级', visibility: 10, gradient: 'linear-gradient(135deg, #fddb92, #d1fdff)' },
  { name: '西安', date: '01/28', icon: '☀️', high: 29, low: 16, weather: '晴', humidity: 35, wind: '东南风2级', visibility: 18, gradient: 'linear-gradient(135deg, #ffecd2, #fcb69f)' }
])
</script>

<style scoped>
.forecast-page {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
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

.header-actions {
  display: flex;
  gap: 0.5rem;
}

.btn-primary, .btn-secondary {
  padding: 0.5rem 1rem;
  border-radius: 0.3rem;
  font-size: 0.85rem;
  cursor: pointer;
  border: none;
  display: flex;
  align-items: center;
  gap: 0.3rem;
}

.btn-primary {
  background: #2d8bc9;
  color: #fff;
}

.btn-secondary {
  background: #fff;
  color: #666;
  border: 1px solid #ddd;
}

.forecast-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1rem;
}

.forecast-card {
  background: #fff;
  border-radius: 0.5rem;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  transition: transform 0.2s, box-shadow 0.2s;
}

.forecast-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(0,0,0,0.12);
}

.card-header {
  padding: 0.8rem 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #fff;
}

.card-city {
  font-weight: 600;
  font-size: 1rem;
}

.card-date {
  font-size: 0.8rem;
  opacity: 0.9;
}

.card-body {
  padding: 1rem;
}

.card-main {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.card-icon {
  font-size: 2.5rem;
}

.card-temp {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.temp-high {
  font-size: 1.8rem;
  font-weight: 700;
  color: #e74c3c;
}

.temp-low {
  font-size: 1.2rem;
  color: #2d8bc9;
}

.card-desc {
  text-align: center;
  color: #666;
  font-size: 0.9rem;
  margin-bottom: 0.8rem;
}

.card-details {
  display: flex;
  justify-content: space-around;
  font-size: 0.8rem;
  color: #888;
}

.card-details i {
  margin-right: 0.2rem;
  color: #2d8bc9;
}
</style>
