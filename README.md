# 🌤️ 云端天气站 (Weather Station)

一个基于 Vue 3 + Vite 构建的多城市天气展示单页面应用。

## 功能特性

- ✅ **单页面展示** - 8个城市天气数据同时呈现，无需切换
- ✅ **完整天气数据** - 温度、湿度、风速、气压、紫外线、空气质量等
- ✅ **未来预报** - 每城市显示4天天气预报
- ✅ **响应式设计** - 适配桌面端和移动端
- ✅ **深色主题** - 现代感UI设计，视觉效果饱满

## 页面展示数据

| 类别 | 数据项 |
|------|--------|
| 基础信息 | 城市名、当前日期、气温、天气描述 |
| 高亮数据 | 湿度、风速、风向 |
| 详细数据 | 体感温度、能见度、气压、降水概率、紫外线指数、空气质量等级 |
| 日照信息 | 日出/日落时间 |
| 未来预报 | 4天天气预报（最高温、最低温、天气状况） |

## 支持城市

北京、上海、广州、深圳、杭州、成都、武汉、西安

## 项目创建步骤

### 1. 初始化项目

```bash
# 创建项目目录
mkdir weather-app
cd weather-app

# 初始化 npm 项目
npm init -y
```

### 2. 安装依赖

```bash
# 安装 Vue 3
npm install vue@^3.4.21

# 安装 Vite 和 Vue 插件 (开发依赖)
npm install -D vite@^5.1.6 @vitejs/plugin-vue@^5.0.4
```

### 3. 创建项目文件

```
weather-app/
├── index.html          # 入口 HTML
├── package.json        # 项目配置
├── vite.config.js      # Vite 配置
└── src/
    ├── main.js         # Vue 入口文件
    └── App.vue          # 主组件
```

### 4. 配置 Vite

创建 `vite.config.js`:

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    host: '0.0.0.0',
    port: 5173
  }
})
```

### 5. 创建入口文件

`index.html`:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>天气小站 | 动态城市天气</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

`src/main.js`:

```javascript
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

### 6. 重构原有代码

将原 `weather.html` 重构为 Vue 单文件组件：

- 使用 `<script setup>` 语法
- 将全局样式迁移到 `<style scoped>`
- 将模拟数据集中管理
- 使用 emoji 作为天气图标，避免图片加载问题

### 7. 运行项目

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

### 8. 构建生产版本

```bash
# 构建
npm run build

# 预览生产构建
npm run preview
```

## 运行环境要求

### 前端环境（当前项目）

| 环境 | 版本要求 | 说明 |
|------|---------|------|
| **Node.js** | `>= 18.0.0`（推荐 20.x LTS） | JavaScript 运行时 |
| **npm** | `>= 9.0.0` | 随 Node.js 一同安装 |
| **Vue** | `3.4.x`（^3.4.21） | 渐进式前端框架 |
| **Vite** | `5.x`（^5.1.6） | 前端构建工具 |

### 后端环境（扩展建议）

如需接入真实天气 API 或构建后端服务，推荐以下版本：

| 环境 | 版本要求 | 说明 |
|------|---------|------|
| **JDK** | `17`（推荐 Amazon Corretto 17 / OpenJDK 17） | Java 开发工具包，LTS 长期支持版本 |
| **Maven** | `3.8.x` 或 `3.9.x` | Java 项目构建管理工具 |
| **MySQL** | `8.0.x`（推荐 8.0.33+） | 关系型数据库，用于存储城市数据、天气缓存等 |

> **注意**：当前项目为纯前端单页面应用，无需 JDK / Maven / MySQL 即可运行。上述后端版本仅作为项目后续扩展为全栈应用时的推荐配置。

## 技术栈

- **框架**: Vue 3 (Composition API + `<script setup>`)
- **构建工具**: Vite 5
- **图标**: Font Awesome 6 + Emoji
- **样式**: CSS3 (Flexbox + Grid)

## 项目结构

```
weather-app/
├── index.html          # 应用入口
├── package.json        # 依赖配置
├── vite.config.js      # Vite 配置
├── src/
│   ├── main.js         # Vue 初始化
│   └── App.vue         # 主组件 (所有业务逻辑)
```

## 开发说明

当前数据为模拟数据，可通过修改 `allWeatherData` 对象接入真实天气API（如和风天气、心知天气等）。

## 浏览器兼容

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## 版本兼容总览

| 组件 | 适配版本 | 备注 |
|------|---------|------|
| JDK | 17 | 后端扩展推荐 |
| MySQL | 8.0.x（8.0.33+） | 后端扩展推荐 |
| Maven | 3.8.x / 3.9.x | 后端扩展推荐 |
| Node.js | 18.x / 20.x LTS | 前端运行必需 |
| Vue | 3.4.x | 前端核心框架 |
| Vite | 5.x | 前端构建工具 |

---

*⚡ 数据为模拟优质天气数据 · 支持真实API接入*
