# NordArcana — 技术实现文档

> **前置阅读**：`docs/00-mvp-pages.md`（页面与产品规划已定稿）  
> **本文回答**：从哪入手、按什么顺序写、每个阶段动哪些文件。

---

## 一、从哪入手？（一句话）

**先搭环境 + 初始化主题 + 在后台录入商品数据，再写代码。**

不要一上来就写 Hero section。没有开发商店和商品数据，页面全是空的，调样式很痛苦。

### 你的第一步（今天就做）

```
1. 注册 Shopify Partners → 创建开发商店
2. 安装 Shopify CLI
3. shopify theme init nordarcana-theme
4. shopify theme dev → 确认本地能预览
5. 在开发商店后台录入 6～8 个商品 + 3 个集合
```

**第 1 天结束标志**：浏览器里能看到默认主题，后台有商品，点进商品页有图有价。

---

## 二、整体架构（先建立脑图）

```mermaid
flowchart TB
  subgraph 你写的代码["你写的（Liquid 主题）"]
    L[layout/theme.liquid]
    T[templates/*.json]
    S[sections/*.liquid]
    SN[snippets/*.liquid]
    A[assets/*.css / *.js]
  end

  subgraph Shopify托管["Shopify 托管（你不写）"]
    P[商品 / 集合 / 库存]
    C[Cart API]
    CH[Checkout 结账]
  end

  Browser --> L
  T --> S
  S --> SN
  S --> A
  S -->|Liquid 对象 product/collection/cart| P
  A -->|fetch /cart/add.js| C
  C --> CH
```

### 职责边界（面试必讲）

| 你负责 | Shopify 负责 |
|--------|-------------|
| 页面结构、样式、交互 | 商品数据、库存、订单 |
| Ajax 加购、Cart Drawer | Checkout 结账流程 |
| section schema（商家可配置） | 支付、物流、税费 |

---

## 三、环境准备 Checklist

### 3.1 账号与工具

- [ ] [Shopify Partners](https://partners.shopify.com/) 账号
- [ ] 1 个 **Development Store**（开发商店）
- [ ] Node.js **18+**（`node -v` 检查）
- [ ] Git

### 3.2 安装 Shopify CLI

```bash
cd nordarcana-theme          # 项目根目录
npm install
npx shopify version
```

### 3.3 启动开发

```bash
cd nordarcana-theme
npm run dev
# 或：npx shopify theme dev --store nordarcana.myshopify.com
```

CLI 会打开浏览器授权，之后本地改代码 → 热更新到预览店。

### 3.4 项目目录

```
nordarcana-theme/                # ← 项目根目录（用 Cursor 打开这个文件夹）
├── docs/                          # 规划文档、CSV
│   ├── 00-mvp-pages.md
│   ├── 01-technical-implementation.md
│   └── nordarcana-import-guide.md
├── package.json
├── node_modules/
├── layout/
│   └── theme.liquid               # 全站外壳，Cart Drawer 挂这里
├── templates/
│   ├── index.json                 # 首页
│   ├── collection.json            # 集合页
│   ├── product.json               # 商品页
│   ├── cart.json                  # 购物车页
│   ├── page.about.json            # About（需新建）
│   ├── page.faq.json              # FAQ（需新建）
│   └── 404.json                   # 404
├── sections/                      # 可配置区块
├── snippets/                      # 复用片段
├── assets/                        # CSS / JS
├── config/
└── locales/
```

---

## 四、实施顺序（为什么这样排）

按 **依赖关系** 从底向上，不要跳步。

```
阶段 0  环境 + 后台数据
   ↓
阶段 1  全局骨架（layout / header / footer / CSS 变量）
   ↓
阶段 2  复用组件（product-card snippet）
   ↓
阶段 3  首页 sections
   ↓
阶段 4  集合页
   ↓
阶段 5  商品页 + 变体 JS
   ↓
阶段 6  Ajax Cart + Cart Drawer + cart 页
   ↓
阶段 7  About / FAQ / 404
   ↓
阶段 8  性能优化 + README
```

| 阶段 | 原因 |
|------|------|
| 数据先于代码 | 没有商品，所有页面无法验证 |
| 骨架先于页面 | header/footer/字体/color 全站统一 |
| snippet 先于首页/集合 | `product-card` 两处复用，避免重复 |
| 商品页先于购物车 | 加购逻辑在商品页触发 |
| 购物车是独立里程碑 | Ajax API 是面试重点，单独攻克 |
| 内容页最后 | About/FAQ 不阻塞主链路演示 |

---

## 五、阶段 0：后台数据（代码写之前完成）

### 5.1 创建 3 个集合

| Handle | 名称 | 放入商品 |
|--------|------|---------|
| `beginner-picks` | Beginner Picks | 3～4 款入门牌 |
| `starter-kits` | Starter Kits | 1～2 款套装 |
| `all-decks` | All Decks | 全部 6～8 款 |

### 5.2 录入 6～8 个商品（虚构即可）

**示例商品清单**

| 商品名 | 价格 | Tags | 变体 | 所属集合 |
|--------|------|------|------|---------|
| Rider-Waite Mini | $22 | `beginner-friendly` | 无 | beginner-picks, all-decks |
| Sunlit Oracle Deck | $24 | `beginner-friendly` | Language: EN / Bilingual | beginner-picks, all-decks |
| Moon Phase Tarot | $28 | `beginner-friendly` | 无 | beginner-picks, all-decks |
| First Reading Starter Kit | $35 | `guide-included` | 无 | starter-kits, all-decks |
| Complete Beginner Bundle | $42 | `guide-included`, `beginner-friendly` | 无 | starter-kits, all-decks |
| Arcana Noir Limited | $58 | — | 无 | all-decks |
| Celestial Tarot Deluxe | $65 | — | Language: EN / Bilingual | all-decks |

### 5.3 商品描述模板（MVP 直接写 description）

每款商品 description 里按规划写 4 块（HTML 即可）：

```html
<p><strong>Cards:</strong> 78 cards</p>
<p><strong>Size:</strong> 70 × 120 mm</p>
<h3>What's in the box</h3>
<ul>
  <li>78-card deck</li>
  <li>Quick-start guidebook</li>
  <li>Cotton storage bag</li>
</ul>
<p><em>Why for beginners: Easy-to-read imagery, perfect for your first deck.</em></p>
```

### 5.4 创建静态页面

后台 **Online Store → Pages** 新建：

| 标题 | Handle | 用途 |
|------|--------|------|
| About | `about` | 关于我们 |
| FAQ | `faq` | 常见问题 |

后面用 `page.about.json` / `page.faq.json` 绑定模板。

### 5.5 图片

- 每款商品至少 **1 张主图**（可用免费图：Unsplash / 占位图）
- 首页 Hero 需要 **1 张氛围横图**
- MVP 不追求精美，**有图即可**

---

## 六、阶段 1：全局骨架

### 6.1 要改的文件

| 文件 | 做什么 |
|------|--------|
| `layout/theme.liquid` | 引入全局 CSS/JS；渲染 `{% sections 'header-group' %}`；**底部挂 cart-drawer snippet** |
| `sections/header.liquid` | Logo、导航（Shop / About / FAQ）、购物车 icon + 数量 |
| `sections/footer.liquid` | 版权、链接、简单 newsletter 占位 |
| `snippets/css-variables.liquid` 或 `assets/base.css` | 品牌色、字体、间距 token |
| `assets/global.js` | 全局工具函数（后面 cart 也用） |

### 6.2 品牌设计 token（建议值）

```css
:root {
  --color-bg: #faf8f5;        /* 暖白 */
  --color-text: #1a1a2e;      /* 深墨 */
  --color-accent: #4a3f6b;    /* 神秘紫 */
  --color-accent-light: #7b6b9a;
  --font-heading: 'Georgia', serif;
  --font-body: system-ui, sans-serif;
}
```

### 6.3 导航结构

```
Shop → /collections/beginner-picks
Starter Kits → /collections/starter-kits
About → /pages/about
FAQ → /pages/faq
```

### 6.4 本阶段验收

- [ ] 全站 header/footer 统一
- [ ] 导航链接都能点开
- [ ] 购物车 icon 显示（数量可先写死 `0`）

---

## 七、阶段 2：核心复用组件

### 7.1 `snippets/product-card.liquid`

**被谁用**：首页 Featured Collection、集合页网格。

**入参**（render 时传入）：

```liquid
{% render 'product-card', product: product, show_badge: true %}
```

**显示**：图、标题、价格、tags 徽章（`beginner-friendly` → "Beginner Friendly"）。

### 7.2 标签渲染逻辑

```liquid
{% if product.tags contains 'beginner-friendly' %}
  <span class="badge">Beginner Friendly</span>
{% endif %}
{% if product.tags contains 'guide-included' %}
  <span class="badge">Guide Included</span>
{% endif %}
```

### 7.3 本阶段验收

- [ ] 在任意页面用 `{% for product in collections['beginner-picks'].products %}` 能渲染卡片列表

---

## 八、阶段 3：首页 `templates/index.json`

按 `00-mvp-pages.md` 已定顺序建 4 个自定义 section：

| 顺序 | Section 文件 | 功能 |
|------|-------------|------|
| 1 | `sections/hero-nordarcana.liquid` | 氛围图 + 标题 + CTA → beginner-picks |
| 2 | `sections/starter-kit-featured.liquid` | 手动选 1 个 product 展示套装 |
| 3 | `sections/featured-collection.liquid` | 选 collection，循环 product-card |
| 4 | `sections/brand-trust.liquid` | 3 列：Curated / Guide Included / Worldwide Shipping |

每个 section 必须有 **`{% schema %}`**，否则主题编辑器里不可配置。

### schema 最小示例（hero）

```json
{
  "name": "Hero NordArcana",
  "settings": [
    { "type": "image_picker", "id": "image", "label": "Background image" },
    { "type": "text", "id": "heading", "label": "Heading", "default": "Find Your First Deck" },
    { "type": "text", "id": "subheading", "label": "Subheading" },
    { "type": "url", "id": "button_link", "label": "Button link" },
    { "type": "text", "id": "button_label", "label": "Button label", "default": "Shop Beginner Picks" }
  ],
  "presets": [{ "name": "Hero NordArcana" }]
}
```

### 本阶段验收

- [ ] 首页 4 个区块在主题编辑器可配置
- [ ] CTA 能跳到 `beginner-picks`
- [ ] Starter Kit 区块展示指定商品

---

## 九、阶段 4：集合页 `templates/collection.json`

### 9.1 要做什么

| 功能 | 实现 |
|------|------|
| 集合标题 + 描述 | `collection.title` / `collection.description` |
| 商品网格 | 循环 `collection.products`，render `product-card` |
| 响应式 | 手机 2 列，桌面 3～4 列 |
| 排序 | 用 Shopify 原生 `collection.sort_by`（MVP 不自定义筛选） |
| 分页 | `{% paginate collection.products by 12 %}` |

### 9.2 本阶段验收

- [ ] 3 个集合页都能浏览
- [ ] 卡片标签正确显示
- [ ] 点击卡片进入商品页

---

## 十、阶段 5：商品页 `templates/product.json`

### 10.1 页面结构

```
sections/main-product.liquid
├── 媒体区（product.media）
├── 标题 + 价格
├── 变体选择器（<select> 或 button group）
├── Add to Cart 按钮
├── Buy it now（可选）
└── 描述区（product.description → 4 块信息）
```

### 10.2 变体 JS：`assets/product-form.js`

**监听变体变化 → 更新：**

- 价格显示
- `variant.id`（加购要用）
- 库存：售罄时按钮 `disabled`，文案 `Sold Out`

**关键**：把选中 variant id 写入 form 的 `<input name="id">`。

### 10.3 本阶段验收

- [ ] 无变体商品：直接加购
- [ ] 有 Language 变体：切换后价格更新
- [ ] 售罄状态按钮正确

> 此阶段加购可先用 **form submit** 跑通，阶段 6 再改 Ajax。

---

## 十一、阶段 6：购物车（面试核心）

### 11.1 涉及的 API

| 端点 | 方法 | 用途 |
|------|------|------|
| `/cart/add.js` | POST | 加购 |
| `/cart.js` | GET | 获取整车数据 |
| `/cart/change.js` | POST | 改数量 |
| `/cart/update.js` | POST | 批量更新 |

### 11.2 要新建的文件

| 文件 | 职责 |
|------|------|
| `assets/cart.js` | `addToCart` / `getCart` / `changeQuantity` / `openDrawer` |
| `snippets/cart-drawer.liquid` | 抽屉 HTML 骨架 + 空状态 |
| `snippets/cart-items.liquid` | 行项目列表（Drawer 和 cart 页复用） |
| `sections/main-cart.liquid` | `/cart` 独立页 |

### 11.3 Ajax 加购流程

```
用户点击 Add to Cart
  → JS 阻止 form 默认提交
  → POST /cart/add.js { id: variantId, quantity: 1 }
  → 成功：GET /cart.js 刷新抽屉内容 + 更新 header 数量 + 打开 Drawer
  → 失败：显示 error message
```

### 11.4 `layout/theme.liquid` 挂载

```liquid
{% render 'cart-drawer' %}
<script src="{{ 'cart.js' | asset_url }}" defer></script>
```

### 11.5 本阶段验收

- [ ] 商品页 Ajax 加购不刷新
- [ ] Drawer 滑出，显示商品
- [ ] `+` / `-` 改数量
- [ ] `/cart` 页同样功能
- [ ] Checkout 按钮能进入 Shopify 结账
- [ ] 演示路径完整：`/ → collection → product → drawer → cart → checkout`

---

## 十二、阶段 7：内容页

### 12.1 About — `templates/page.about.json`

- 1 个 section：`sections/page-about.liquid`
- 3 段叙事 + 1 个 CTA 按钮

### 12.2 FAQ — `templates/page.faq.json`

- 1 个 section：`sections/page-faq.liquid`
- 6 条问答，手风琴 `<details>/<summary>` 即可（MVP 无需 JS）

### 12.3 404 — `templates/404.json`

- 改 `sections/main-404.liquid` 文案 + 两个链接

### 12.4 本阶段验收

- [ ] `/pages/about`、`/pages/faq` 可访问
- [ ] 故意输错 URL 看到自定义 404

---

## 十三、阶段 8：收尾

### 13.1 性能优化（选 3 项）

- [ ] 商品图 `loading="lazy"` + `image_url` 宽度限制
- [ ] `preconnect` 到 `cdn.shopify.com`
- [ ] 非关键 JS `defer`
- [ ] Lighthouse 截图存 `docs/lighthouse/`

### 13.2 文档

- [ ] 主题根目录 `README.md`：启动方式、功能清单、演示链接
- [ ] 注明：个人学习 demo，非商业项目

### 13.3 Git

```bash
git init
git add .
git commit -m "feat: NordArcana Shopify theme MVP"
```

---

## 十四、文件创建总表（方便逐项打勾）

### 必须新建

| 文件 | 阶段 |
|------|------|
| `sections/hero-nordarcana.liquid` | 3 |
| `sections/starter-kit-featured.liquid` | 3 |
| `sections/featured-collection.liquid` | 3 |
| `sections/brand-trust.liquid` | 3 |
| `snippets/product-card.liquid` | 2 |
| `sections/main-product.liquid` | 5 |
| `assets/product-form.js` | 5 |
| `assets/cart.js` | 6 |
| `snippets/cart-drawer.liquid` | 6 |
| `snippets/cart-items.liquid` | 6 |
| `sections/main-cart.liquid` | 6 |
| `sections/page-about.liquid` | 7 |
| `templates/page.about.json` | 7 |
| `sections/page-faq.liquid` | 7 |
| `templates/page.faq.json` | 7 |

### 大幅改动

| 文件 | 阶段 |
|------|------|
| `layout/theme.liquid` | 1, 6 |
| `sections/header.liquid` | 1, 6 |
| `templates/index.json` | 3 |
| `templates/collection.json` | 4 |
| `templates/product.json` | 5 |
| `templates/cart.json` | 6 |
| `templates/404.json` | 7 |

---

## 十五、推荐时间线

| 天 | 任务 | 结束标志 |
|----|------|---------|
| Day 1 | 阶段 0 + 1 | 环境 OK，header/footer 能看 |
| Day 2 | 阶段 2 + 3 | 首页完成 |
| Day 3 | 阶段 4 + 5 | 集合页 + 商品页（form 加购） |
| Day 4 | 阶段 6 | Ajax Cart + Drawer 全流程 |
| Day 5 | 阶段 7 + 8 | 内容页 + 优化 + README |

---

## 十六、你现在该做什么

打开终端，**按顺序执行**：

```bash
# 1. 进入项目根目录
cd nordarcana-theme

# 2. 安装依赖（若未安装）
npm install

# 3. 启动开发
npm run dev
```

同时去 Partners 后台 **录入商品数据**（阶段 0，已完成可跳过）。

---

## 十七、常见问题

**Q：用 Dawn 二开还是从 skeleton 开始？**  
A：MVP 用 `shopify theme init` 的 skeleton 更轻；想快可看默认样式用 Dawn。面试 demo 更建议 skeleton + 自己写，能讲清每一行。

**Q：Liquid 和 JS 怎么分工？**  
A：Liquid 渲染首屏 HTML（SEO、无 JS 也能看）；JS 管变体切换、Ajax 加购、Drawer。

**Q：卡住了先 debug 哪？**  
A：商品页 → 看 variant id；加购 → 看 Network `/cart/add.js`；Drawer → 看 `/cart.js` 返回。

---

*文档版本：v1.0 · 对齐 `00-mvp-pages.md` · 项目：NordArcana*
