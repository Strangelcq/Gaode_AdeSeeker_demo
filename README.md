# Gaode_AdeSeeker_demo
Gaode_AdeSeeker
# AED急救地图 - 生命救援导航

一个基于高德地图的AED（自动体外除颤器）查询和导航Web应用，旨在解决黄金4分钟内的急救设备查找问题。

## 功能特性

### 核心功能
- 🗺️ **地图展示** - 基于高德地图的AED点位可视化
- 🔍 **智能搜索** - 支持地点和AED设备搜索
- 📍 **精准定位** - 一键定位当前位置
- 🧭 **步行导航** - 集成高德地图步行导航
- 📊 **实时统计** - 附近AED数量和可用状态

### 筛选功能
- 全部设备
- 可用设备
- 24小时开放
- 地铁站/商场/医院/学校等场景筛选

### AED详情
- 📋 设备详细信息（地址、电话、开放时间）
- ✅ 设备状态显示（可用/不可用/未知）
- 📝 用户反馈系统（设备可用性、位置准确性）
- 📖 AED使用指南

### 场景化功能
- 🌙 夜间模式
- 🚨 紧急呼叫120
- 📱 移动端适配

## 项目结构

```
Gaode_AdeSeeker/
├── index.html          # 主页面（单页应用）
├── README.md           # 项目说明
└── assets/             # 静态资源（可选）
```

## 快速开始

### 1. 配置高德地图Key

在 [index.html](index.html#L793) 中找到以下代码：

```html
<script src="https://webapi.amap.com/maps?v=2.0&key=YOUR_AMAP_KEY"></script>
```

将 `YOUR_AMAP_KEY` 替换为你自己的高德地图Key。

#### 获取Key的步骤：
1. 访问 [高德地图开放平台](https://lbs.amap.com/)
2. 注册/登录开发者账号
3. 进入「控制台」→「应用管理」→「我的应用」
4. 创建新应用，添加Key（选择Web端JS API）
5. 复制Key并替换到代码中

### 2. 运行项目

由于项目使用纯前端技术，可以直接在浏览器中打开：

```bash
# 方式1：直接打开文件
双击 index.html

# 方式2：使用本地服务器（推荐）
# Python 3
python -m http.server 8080

# Node.js
npx serve .

# VS Code Live Server插件
```

访问 `http://localhost:8080` 即可查看应用。

## 数据说明

当前版本使用模拟数据展示功能。生产环境建议接入以下数据源：

### 推荐数据源
1. **高德地图POI数据** - 搜索AED相关POI
2. **政府开放数据** - 各地卫健委发布的AED配置信息
3. **用户贡献** - 允许用户提交新的AED位置
4. **第三方API** - 如"救命地图"等公益项目接口

### 数据字段说明
```javascript
{
    id: Number,           // 设备唯一标识
    name: String,         // 设备名称
    address: String,      // 详细地址
    longitude: Number,    // 经度
    latitude: Number,     // 纬度
    status: String,       // 状态：available/unavailable/unknown
    locationType: String, // 场所类型
    distance: Number,     // 距离（米）
    openTime: String,     // 开放时间
    phone: String,        // 联系电话
    lastCheck: String,    // 最后检查时间
    description: String   // 位置描述
}
```

## 差异化优势

相比现有地图软件的AED查询功能，本项目的优势：

### 1. 数据准确性
- ✅ 用户反馈机制，实时更新设备状态
- ✅ 定期数据核验提醒
- ✅ 多源数据交叉验证

### 2. 功能针对性
- ✅ 按场景筛选（校园、社区、地铁等）
- ✅ 设备可用性状态显示
- ✅ 详细的取用说明

### 3. 用户体验
- ✅ 醒目的AED专用图标
- ✅ 一键紧急呼叫120
- ✅ 内置AED使用指南
- ✅ 夜间模式支持

## 后续优化方向

### 短期优化
- [ ] 接入真实AED数据源
- [ ] 添加路径规划（避开施工区域等）
- [ ] 设备状态实时更新
- [ ] 添加更多城市数据

### 中长期规划
- [ ] 用户系统（收藏、历史记录）
- [ ] AED设备管理后台
- [ ] 急救知识科普模块
- [ ] 与急救中心联动
- [ ] 小程序/APP版本

## 技术栈

- **前端框架**: Vue 3 (Composition API)
- **UI组件库**: Element Plus
- **地图服务**: 高德地图 JS API 2.0
- **样式**: 原生CSS + CSS变量

## 浏览器兼容性

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 开源协议

MIT License

## 联系我们

如有建议或合作意向，欢迎联系！

---

**⚠️ 重要提示**: 本应用仅供紧急情况参考，实际使用时请以现场情况为准，并及时拨打120急救电话。
