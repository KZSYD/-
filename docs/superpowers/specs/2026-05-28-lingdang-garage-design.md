# 铃铛的车库 — 车型百科网站设计文档

## 概述

"铃铛的车库"是一个面向汽车爱好者的静态车型百科网站，涵盖2000年至今的现代车型，提供品牌浏览、车型列表、车型详情等功能。

## 技术架构

- **技术栈**：纯静态 HTML + CSS + JavaScript
- **数据格式**：JSON 文件管理品牌和车型数据
- **部署方式**：GitHub Pages 或任何静态托管服务
- **视觉风格**：简洁现代风格，白色背景，卡片式布局

## 文件结构

```
铃铛的车库/
├── index.html              # 首页 - 品牌列表
├── brand.html              # 品牌车型列表页
├── car.html                # 车型详情页
├── css/
│   └── style.css           # 全局样式
├── js/
│   ├── data.js             # 数据加载模块
│   └── main.js             # 页面逻辑
├── data/
│   ├── brands.json         # 品牌数据
│   └── cars.json           # 车型数据
└── images/
    ├── brands/             # 品牌 Logo
    └── cars/               # 车型图片
```

## 数据结构

### 品牌数据 (data/brands.json)

```json
[
  {
    "id": "toyota",
    "name": "丰田",
    "name_en": "Toyota",
    "logo": "images/brands/toyota.png",
    "country": "日本",
    "description": "品牌描述文字"
  }
]
```

### 车型数据 (data/cars.json)

```json
[
  {
    "id": "camry-2023",
    "brand_id": "toyota",
    "name": "凯美瑞",
    "name_en": "Camry",
    "year": "2023",
    "type": "轿车",
    "images": ["images/cars/camry-01.jpg", "images/cars/camry-02.jpg"],
    "specs": {
      "engine": "2.5L 直列4缸",
      "power": "206马力",
      "transmission": "8速自动",
      "drive": "前轮驱动",
      "fuel": "汽油"
    },
    "description": "车型详细介绍文字"
  }
]
```

## 页面设计

### 首页 (index.html)
- 网站标题 "🔔 铃铛的车库"
- 品牌卡片网格展示，每个卡片显示品牌 Logo、中文名、英文名
- 点击卡片进入该品牌的车型列表页

### 品牌页 (brand.html)
- 品牌头部信息（Logo + 名称 + 国家 + 简介）
- 该品牌所有车型的卡片列表
- 每个车型卡片显示图片、名称、类型
- 点击车型卡片进入详情页

### 详情页 (car.html)
- 车型大图展示
- 车型基本信息（名称、年份、类型）
- 技术参数表格（发动机、马力、变速箱、驱动方式、燃油类型等）
- 车型描述文字

## 图片管理

- 品牌 Logo 存放在 `images/brands/` 目录
- 车型图片存放在 `images/cars/` 目录
- 图片需要用户自行收集整理

## 使用方式

1. 用户在 `data/brands.json` 中填写品牌数据
2. 用户在 `data/cars.json` 中填写车型数据
3. 将品牌 Logo 和车型图片放入对应目录
4. 打开 `index.html` 即可浏览
