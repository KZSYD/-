# 铃铛的车库 — 实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**目标：** 搭建"铃铛的车库"静态车型百科网站，包含首页品牌列表、品牌车型列表、车型详情页三个页面

**架构：** 纯静态 HTML + CSS + JavaScript，数据用 XMLHttpRequest 加载 JSON 文件，通过 URL 查询参数实现页面间路由

**技术栈：** HTML5、CSS3、原生 JavaScript、JSON

---

### 文件结构总览

```
F:/7.网站/
├── index.html              # 首页 - 品牌卡片列表
├── brand.html              # 品牌车型列表页 (?brand=toyota)
├── car.html                # 车型详情页 (?id=camry-2023)
├── css/
│   └── style.css           # 全局样式
├── js/
│   ├── data.js             # 数据加载模块（加载 JSON，提供全局数据访问）
│   └── main.js             # 页面渲染逻辑（按页面类型渲染不同内容）
├── data/
│   ├── brands.json         # 品牌数据（用户编辑）
│   └── cars.json           # 车型数据（用户编辑）
└── images/
    ├── brands/             # 品牌 Logo 占位
    └── cars/               # 车型图片占位
```

---

### Task 1: 创建示例数据文件

**文件：**
- 创建: `F:/7.网站/data/brands.json`
- 创建: `F:/7.网站/data/cars.json`

- [ ] **Step 1: 编写 brands.json**

```json
[
  {
    "id": "toyota",
    "name": "丰田",
    "name_en": "Toyota",
    "logo": "images/brands/toyota.png",
    "country": "日本",
    "description": "丰田汽车公司成立于1937年，是全球最大的汽车制造商之一，以可靠性和创新技术闻名。"
  },
  {
    "id": "bmw",
    "name": "宝马",
    "name_en": "BMW",
    "logo": "images/brands/bmw.png",
    "country": "德国",
    "description": "宝马集团成立于1916年，是德国豪华汽车和摩托车制造商，以驾驶乐趣和运动性能著称。"
  },
  {
    "id": "mercedes",
    "name": "梅赛德斯-奔驰",
    "name_en": "Mercedes-Benz",
    "logo": "images/brands/mercedes.png",
    "country": "德国",
    "description": "梅赛德斯-奔驰成立于1926年，是全球最著名的豪华汽车品牌之一，以创新技术和优雅设计引领行业。"
  },
  {
    "id": "volkswagen",
    "name": "大众",
    "name_en": "Volkswagen",
    "logo": "images/brands/volkswagen.png",
    "country": "德国",
    "description": "大众汽车成立于1937年，是全球最大的汽车制造商之一，以高品质的国民汽车理念闻名。"
  }
]
```

- [ ] **Step 2: 编写 cars.json**

```json
[
  {
    "id": "camry-2023",
    "brand_id": "toyota",
    "name": "凯美瑞",
    "name_en": "Camry",
    "year": 2023,
    "type": "轿车",
    "images": ["images/cars/camry-01.jpg", "images/cars/camry-02.jpg"],
    "specs": {
      "engine": "2.5L 直列4缸",
      "power": "206马力",
      "transmission": "8速自动",
      "drive": "前轮驱动",
      "fuel": "汽油"
    },
    "description": "丰田凯美瑞是一款中型轿车，以其可靠性、舒适性和燃油经济性在全球市场上享有盛誉。"
  },
  {
    "id": "corolla-2023",
    "brand_id": "toyota",
    "name": "卡罗拉",
    "name_en": "Corolla",
    "year": 2023,
    "type": "轿车",
    "images": ["images/cars/corolla-01.jpg"],
    "specs": {
      "engine": "1.8L 直列4缸",
      "power": "139马力",
      "transmission": "CVT无级变速",
      "drive": "前轮驱动",
      "fuel": "汽油"
    },
    "description": "丰田卡罗拉是全球最畅销的车型之一，以经济实用、耐用可靠著称。"
  },
  {
    "id": "rav4-2023",
    "brand_id": "toyota",
    "name": "RAV4",
    "name_en": "RAV4",
    "year": 2023,
    "type": "SUV",
    "images": ["images/cars/rav4-01.jpg"],
    "specs": {
      "engine": "2.5L 直列4缸",
      "power": "203马力",
      "transmission": "8速自动",
      "drive": "四轮驱动",
      "fuel": "汽油"
    },
    "description": "丰田RAV4是紧凑型SUV市场的开创者，兼具城市驾驶舒适性和轻越野能力。"
  },
  {
    "id": "3-series-2023",
    "brand_id": "bmw",
    "name": "3系",
    "name_en": "3 Series",
    "year": 2023,
    "type": "轿车",
    "images": ["images/cars/3-series-01.jpg"],
    "specs": {
      "engine": "2.0T 直列4缸涡轮增压",
      "power": "245马力",
      "transmission": "8速自动",
      "drive": "后轮驱动",
      "fuel": "汽油"
    },
    "description": "宝马3系是豪华中型轿车的标杆，以出色的操控性能和运动驾驶体验闻名。"
  },
  {
    "id": "c-class-2023",
    "brand_id": "mercedes",
    "name": "C级",
    "name_en": "C-Class",
    "year": 2023,
    "type": "轿车",
    "images": ["images/cars/c-class-01.jpg"],
    "specs": {
      "engine": "1.5T 直列4缸涡轮增压",
      "power": "204马力",
      "transmission": "9速自动",
      "drive": "后轮驱动",
      "fuel": "汽油"
    },
    "description": "梅赛德斯-奔驰C级将豪华感与科技感完美融合，是豪华中型轿车市场的重要车型。"
  },
  {
    "id": "golf-2023",
    "brand_id": "volkswagen",
    "name": "高尔夫",
    "name_en": "Golf",
    "year": 2023,
    "type": "掀背车",
    "images": ["images/cars/golf-01.jpg"],
    "specs": {
      "engine": "1.4T 直列4缸涡轮增压",
      "power": "150马力",
      "transmission": "7速双离合",
      "drive": "前轮驱动",
      "fuel": "汽油"
    },
    "description": "大众高尔夫是两厢掀背车的经典代表，以精致做工和均衡性能深受全球消费者喜爱。"
  }
]
```

---

### Task 2: 创建全局样式

**文件：**
- 创建: `F:/7.网站/css/style.css`

- [ ] **Step 1: 编写 CSS**

```css
/* ===== 全局重置 ===== */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
  background: #f5f5f7;
  color: #1d1d1f;
  line-height: 1.6;
}

a {
  text-decoration: none;
  color: inherit;
}

/* ===== 头部 ===== */
.header {
  background: #1a1a2e;
  color: #fff;
  padding: 20px 0;
  text-align: center;
}

.header h1 {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 1px;
}

.header .subtitle {
  font-size: 14px;
  color: #a0a0b0;
  margin-top: 4px;
}

/* ===== 容器 ===== */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px 16px;
}

/* ===== 面包屑导航 ===== */
.breadcrumb {
  font-size: 14px;
  color: #666;
  margin-bottom: 20px;
}

.breadcrumb a {
  color: #0066cc;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

/* ===== 品牌卡片网格 ===== */
.brand-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}

.brand-card {
  background: #fff;
  border-radius: 12px;
  padding: 24px 16px;
  text-align: center;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
}

.brand-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.brand-card .brand-logo {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: #f0f0f0;
  margin: 0 auto 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  color: #999;
  overflow: hidden;
}

.brand-card .brand-logo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.brand-card .brand-name {
  font-size: 16px;
  font-weight: 600;
}

.brand-card .brand-name-en {
  font-size: 13px;
  color: #999;
  margin-top: 2px;
}

/* ===== 品牌头部 ===== */
.brand-header {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 24px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  display: flex;
  align-items: center;
  gap: 20px;
}

.brand-header .brand-logo-large {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  overflow: hidden;
  flex-shrink: 0;
}

.brand-header .brand-logo-large img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.brand-header .brand-info h2 {
  font-size: 24px;
  font-weight: 700;
}

.brand-header .brand-info .brand-meta {
  font-size: 14px;
  color: #999;
  margin-top: 2px;
}

.brand-header .brand-info .brand-desc {
  font-size: 14px;
  color: #666;
  margin-top: 8px;
  line-height: 1.6;
}

/* ===== 车型卡片网格 ===== */
.car-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
}

.car-card {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
}

.car-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.car-card .car-image {
  height: 180px;
  background: #e8e8ed;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #999;
  font-size: 14px;
  overflow: hidden;
}

.car-card .car-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.car-card .car-info {
  padding: 14px;
}

.car-card .car-info .car-name {
  font-size: 16px;
  font-weight: 600;
}

.car-card .car-info .car-name-en {
  font-size: 13px;
  color: #999;
}

.car-card .car-info .car-meta {
  font-size: 13px;
  color: #666;
  margin-top: 6px;
}

/* ===== 详情页 ===== */
.detail-header {
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  margin-bottom: 24px;
}

.detail-header .car-image-large {
  width: 100%;
  height: 360px;
  background: #e8e8ed;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #999;
  font-size: 16px;
  overflow: hidden;
}

.detail-header .car-image-large img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.detail-header .car-title-section {
  padding: 20px 24px;
}

.detail-header .car-title-section h2 {
  font-size: 26px;
  font-weight: 700;
}

.detail-header .car-title-section .car-subtitle {
  font-size: 15px;
  color: #999;
  margin-top: 4px;
}

/* ===== 规格表格 ===== */
.specs-section {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  margin-bottom: 24px;
}

.specs-section h3 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 16px;
  padding-bottom: 8px;
  border-bottom: 1px solid #eee;
}

.specs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 12px;
}

.spec-item {
  padding: 12px 16px;
  background: #f5f5f7;
  border-radius: 8px;
}

.spec-item .spec-label {
  font-size: 12px;
  color: #999;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.spec-item .spec-value {
  font-size: 15px;
  font-weight: 500;
  margin-top: 4px;
}

/* ===== 描述 ===== */
.description-section {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
}

.description-section h3 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 12px;
}

.description-section p {
  font-size: 15px;
  color: #444;
  line-height: 1.8;
}

/* ===== 加载 & 错误 ===== */
.loading {
  text-align: center;
  padding: 60px 20px;
  color: #999;
  font-size: 16px;
}

.error {
  text-align: center;
  padding: 60px 20px;
  color: #e74c3c;
  font-size: 16px;
}

/* ===== 响应式 ===== */
@media (max-width: 600px) {
  .brand-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .car-grid {
    grid-template-columns: 1fr;
  }
  .brand-header {
    flex-direction: column;
    text-align: center;
  }
  .detail-header .car-image-large {
    height: 220px;
  }
}
```

---

### Task 3: 创建数据加载模块

**文件：**
- 创建: `F:/7.网站/js/data.js`

- [ ] **Step 1: 编写 data.js**

```javascript
/**
 * 数据加载模块 - 负责加载 JSON 数据并提供全局访问
 */

// 全局数据缓存
let brandsData = [];
let carsData = [];

/**
 * 加载 JSON 数据
 * @param {string} url - JSON 文件路径
 * @returns {Promise<Array>} 解析后的数据数组
 */
function loadJSON(url) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open('GET', url, true);
    xhr.onload = function () {
      if (xhr.status === 200 || xhr.status === 0) {
        try {
          resolve(JSON.parse(xhr.responseText));
        } catch (e) {
          reject(new Error('JSON 解析失败: ' + url));
        }
      } else {
        reject(new Error('加载失败: ' + url));
      }
    };
    xhr.onerror = function () {
      reject(new Error('网络错误: ' + url));
    };
    xhr.send();
  });
}

/**
 * 加载所有数据
 * @returns {Promise<{brands: Array, cars: Array}>}
 */
function loadAllData() {
  return Promise.all([
    loadJSON('data/brands.json'),
    loadJSON('data/cars.json')
  ]).then(([brands, cars]) => {
    brandsData = brands;
    carsData = cars;
    return { brands: brandsData, cars: carsData };
  });
}

/**
 * 根据品牌 ID 获取品牌信息
 * @param {string} brandId
 * @returns {object|undefined}
 */
function getBrandById(brandId) {
  return brandsData.find(function (b) { return b.id === brandId; });
}

/**
 * 根据品牌 ID 获取该品牌所有车型
 * @param {string} brandId
 * @returns {Array}
 */
function getCarsByBrand(brandId) {
  return carsData.filter(function (c) { return c.brand_id === brandId; });
}

/**
 * 根据车型 ID 获取车型信息
 * @param {string} carId
 * @returns {object|undefined}
 */
function getCarById(carId) {
  return carsData.find(function (c) { return c.id === carId; });
}

/**
 * 获取所有品牌列表
 * @returns {Array}
 */
function getAllBrands() {
  return brandsData;
}

/**
 * 获取某个品牌的所有车型数量
 * @param {string} brandId
 * @returns {number}
 */
function getCarCountByBrand(brandId) {
  return getCarsByBrand(brandId).length;
}
```

---

### Task 4: 创建品牌列表页（首页）

**文件：**
- 创建: `F:/7.网站/index.html`

- [ ] **Step 1: 编写 index.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>铃铛的车库 - 车型百科</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <div class="header">
    <h1>🔔 铃铛的车库</h1>
    <p class="subtitle">探索你喜爱的汽车品牌与车型</p>
  </div>

  <div class="container">
    <div id="brand-list"></div>
  </div>

  <script src="js/data.js"></script>
  <script>
    // 首页：加载所有品牌并渲染
    loadAllData().then(function () {
      var brands = getAllBrands();
      var html = '<div class="brand-grid">';

      for (var i = 0; i < brands.length; i++) {
        var b = brands[i];
        html += '<a href="brand.html?brand=' + b.id + '" class="brand-card">';
        html += '  <div class="brand-logo">';
        if (b.logo) {
          html += '    <img src="' + b.logo + '" alt="' + b.name + '" onerror="this.style.display=\'none\'">';
        }
        html += '  </div>';
        html += '  <div class="brand-name">' + b.name + '</div>';
        html += '  <div class="brand-name-en">' + b.name_en + '</div>';
        html += '</a>';
      }

      html += '</div>';
      document.getElementById('brand-list').innerHTML = html;
    }).catch(function (err) {
      document.getElementById('brand-list').innerHTML = '<div class="error">数据加载失败，请确保 data/ 目录下的 JSON 文件存在。</div>';
    });
  </script>
</body>
</html>
```

---

### Task 5: 创建品牌车型列表页

**文件：**
- 创建: `F:/7.网站/brand.html`

- [ ] **Step 1: 编写 brand.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>品牌车型 - 铃铛的车库</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <div class="header">
    <h1>🔔 铃铛的车库</h1>
    <p class="subtitle">探索你喜爱的汽车品牌与车型</p>
  </div>

  <div class="container">
    <div class="breadcrumb">
      <a href="index.html">首页</a> &gt; <span id="breadcrumb-brand">品牌</span>
    </div>
    <div id="brand-header"></div>
    <div id="car-list"></div>
  </div>

  <script src="js/data.js"></script>
  <script>
    // 从 URL 获取品牌 ID
    var params = new URLSearchParams(window.location.search);
    var brandId = params.get('brand');

    if (!brandId) {
      document.getElementById('car-list').innerHTML = '<div class="error">缺少品牌参数</div>';
    } else {
      loadAllData().then(function () {
        var brand = getBrandById(brandId);

        if (!brand) {
          document.getElementById('car-list').innerHTML = '<div class="error">未找到该品牌</div>';
          return;
        }

        // 面包屑
        document.getElementById('breadcrumb-brand').textContent = brand.name;

        // 品牌头部
        var headerHtml = '<div class="brand-header">';
        headerHtml += '  <div class="brand-logo-large">';
        if (brand.logo) {
          headerHtml += '    <img src="' + brand.logo + '" alt="' + brand.name + '" onerror="this.style.display=\'none\'">';
        }
        headerHtml += '  </div>';
        headerHtml += '  <div class="brand-info">';
        headerHtml += '    <h2>' + brand.name + ' <span style="font-weight:400;font-size:18px;color:#999;">' + brand.name_en + '</span></h2>';
        headerHtml += '    <div class="brand-meta">' + (brand.country || '') + ' · ' + getCarCountByBrand(brandId) + ' 款车型</div>';
        if (brand.description) {
          headerHtml += '    <div class="brand-desc">' + brand.description + '</div>';
        }
        headerHtml += '  </div>';
        headerHtml += '</div>';
        document.getElementById('brand-header').innerHTML = headerHtml;

        // 车型列表
        var cars = getCarsByBrand(brandId);
        var carHtml = '<div class="car-grid">';

        for (var i = 0; i < cars.length; i++) {
          var c = cars[i];
          carHtml += '<a href="car.html?id=' + c.id + '" class="car-card">';

          if (c.images && c.images.length > 0) {
            carHtml += '  <div class="car-image"><img src="' + c.images[0] + '" alt="' + c.name + '" onerror="this.style.display=\'none\'"></div>';
          } else {
            carHtml += '  <div class="car-image">暂无图片</div>';
          }

          carHtml += '  <div class="car-info">';
          carHtml += '    <div class="car-name">' + c.name + '</div>';
          carHtml += '    <div class="car-name-en">' + c.name_en + '</div>';
          carHtml += '    <div class="car-meta">' + c.year + ' · ' + (c.type || '') + '</div>';
          carHtml += '  </div>';
          carHtml += '</a>';
        }

        carHtml += '</div>';
        document.getElementById('car-list').innerHTML = carHtml;
      }).catch(function (err) {
        document.getElementById('car-list').innerHTML = '<div class="error">数据加载失败</div>';
      });
    }
  </script>
</body>
</html>
```

---

### Task 6: 创建车型详情页

**文件：**
- 创建: `F:/7.网站/car.html`

- [ ] **Step 1: 编写 car.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>车型详情 - 铃铛的车库</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <div class="header">
    <h1>🔔 铃铛的车库</h1>
    <p class="subtitle">探索你喜爱的汽车品牌与车型</p>
  </div>

  <div class="container">
    <div class="breadcrumb">
      <a href="index.html">首页</a> &gt; <a href="#" id="breadcrumb-brand-link">品牌</a> &gt; <span id="breadcrumb-car">车型</span>
    </div>
    <div id="car-detail"></div>
  </div>

  <script src="js/data.js"></script>
  <script>
    var params = new URLSearchParams(window.location.search);
    var carId = params.get('id');

    if (!carId) {
      document.getElementById('car-detail').innerHTML = '<div class="error">缺少车型参数</div>';
    } else {
      loadAllData().then(function () {
        var car = getCarById(carId);

        if (!car) {
          document.getElementById('car-detail').innerHTML = '<div class="error">未找到该车型</div>';
          return;
        }

        var brand = getBrandById(car.brand_id);

        // 面包屑
        if (brand) {
          document.getElementById('breadcrumb-brand-link').href = 'brand.html?brand=' + brand.id;
          document.getElementById('breadcrumb-brand-link').textContent = brand.name;
        }
        document.getElementById('breadcrumb-car').textContent = car.name;

        // 构建详情 HTML
        var html = '';

        // 图片区域
        html += '<div class="detail-header">';
        if (car.images && car.images.length > 0) {
          html += '  <div class="car-image-large"><img src="' + car.images[0] + '" alt="' + car.name + '" onerror="this.style.display=\'none\'"></div>';
        } else {
          html += '  <div class="car-image-large">暂无图片</div>';
        }
        html += '  <div class="car-title-section">';
        html += '    <h2>' + car.name + ' ' + car.year + '</h2>';
        html += '    <div class="car-subtitle">' + (brand ? brand.name + ' ' : '') + car.name_en + ' · ' + (car.type || '') + '</div>';
        html += '  </div>';
        html += '</div>';

        // 规格参数
        html += '<div class="specs-section">';
        html += '  <h3>技术参数</h3>';
        html += '  <div class="specs-grid">';

        if (car.specs) {
          for (var key in car.specs) {
            if (car.specs.hasOwnProperty(key)) {
              var label = key;
              // 将英文键名转为中文
              var labelMap = {
                'engine': '发动机',
                'power': '马力',
                'transmission': '变速箱',
                'drive': '驱动方式',
                'fuel': '燃油类型',
                'displacement': '排量',
                'acceleration': '0-100加速',
                'topspeed': '最高时速',
                'fuel_consumption': '油耗',
                'price': '指导价'
              };
              var displayLabel = labelMap[key] || key;
              html += '<div class="spec-item">';
              html += '  <div class="spec-label">' + displayLabel + '</div>';
              html += '  <div class="spec-value">' + car.specs[key] + '</div>';
              html += '</div>';
            }
          }
        }

        html += '  </div>';
        html += '</div>';

        // 车型描述
        if (car.description) {
          html += '<div class="description-section">';
          html += '  <h3>车型简介</h3>';
          html += '  <p>' + car.description + '</p>';
          html += '</div>';
        }

        document.getElementById('car-detail').innerHTML = html;
      }).catch(function (err) {
        document.getElementById('car-detail').innerHTML = '<div class="error">数据加载失败</div>';
      });
    }
  </script>
</body>
</html>
```

---

### Task 7: 创建占位图片

**文件：**
- 创建占位图片目录结构

- [ ] **Step 1: 创建目录**

```bash
mkdir -p "F:/7.网站/images/brands"
mkdir -p "F:/7.网站/images/cars"
```

---

### Task 8: 验证网站运行

- [ ] **Step 1: 在浏览器中打开 index.html**
  - 打开 `F:/7.网站/index.html`，确认品牌列表正常显示
  - 点击品牌卡片，确认能跳转到 brand.html?brand=xxx
  - 在品牌页确认车型列表正常显示
  - 点击车型卡片，确认能跳转到 car.html?id=xxx
  - 确认详情页的技术参数和描述正常显示

- [ ] **Step 2: 检查错误处理**
  - 访问 `brand.html` 无参数 → 应显示"缺少品牌参数"
  - 访问 `brand.html?brand=nonexist` → 应显示"未找到该品牌"
  - 删除 JSON 文件后访问 → 应显示错误提示
