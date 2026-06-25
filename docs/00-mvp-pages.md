# NordArcana 塔罗牌 MVP — 页面规划（Grill 讨论稿）

> **项目定位**：跨境 DTC 塔罗牌独立站 · Shopify Liquid 主题 · 面试 Demo  
> **品牌暂定名**：**NordArcana**（英文主站，氛围友好不吓人，服务塔罗新手）  
> **定位一句话**：替新手策展好上手的牌组，并提供带指南的入门套装。  
> **本文用途**：和你一起「拷打」页面范围——先想清楚卖什么、给谁看，再决定做哪些页。

---

## 一、Grill Round 0：你连商品都没想清楚

在列页面之前，先回答下面 6 题。**写不下答案的页，先别做。**

| # | 问题 | 你的答案（填这里） |
|---|------|-------------------|
| Q1 | 你卖的是**实体牌组**、**数字 PDF**、还是两者都有？ | **A · 只卖实体牌组** |
| Q2 | 一个 SKU 最常见有几种变体？（语言版 / 限量版 / 套装？） | **大部分单规格；2～3 款做语言变体（EN / Bilingual）** |
| Q3 | 客单价区间？$15 引流款 vs $60 收藏款，页面结构完全不同 | **混合：入门 $18–28 + 收藏 $45–65** |
| Q4 | 目标用户：**入门小白**、**资深读者**、还是 **送礼人群**？主打的 1 个是谁？ | **A · 入门小白**（曾选 B，已改回 A） |
| Q5 | 你的差异化一句话是什么？（「原创插画」「复古复刻」「新手友好套装」…） | **1+2：替新手策展选品 + 入门套装（牌组+指南）** |
| Q6 | MVP 要演示给面试官看，**最少几条完整路径**就算成功？（建议：浏览 → 加购 → 购物车 → Checkout 入口） | **/ → beginner-picks → product → 加购 → Drawer → /cart → Checkout** |

### 面试官会追问

- 「为什么塔罗站需要 Blog，不只做商品页？」
- 「集合页和首页 Featured Collection 有什么区别，会不会重复？」
- 「Checkout 你做不了自定义，那你的主题边界在哪？」

---

## 二、建议的商品与集合结构（讨论基准）

> 先假设一个 **可落地 MVP**，你可以改，但改动时要能说「为什么砍/加」。

### 2.1 商品类型（Product Types）

| 类型 | 示例 | MVP 是否上架 |
|------|------|-------------|
| 单牌组 Deck | Rider-Waite Mini, Celtic Cross Oracle | ✅ 至少 6–8 款 |
| 新手套装 Starter Kit | 牌组 + 指南小册子 + 绒布袋 | ✅ 1–2 款（展示 Bundle 思维） |
| 配件 Accessory | 桌布、水晶、收纳盒 | ⭕ 可选 2 款 |
| 数字产品 Digital | PDF 牌义手册 | ❌ MVP 先不做（涉及 Shopify 数字商品交付，Scope 膨胀） |

### 2.2 集合（Collections）

| Handle | 名称 | 用途 |
|--------|------|------|
| `all-decks` | All Decks | 默认全商品集合 |
| `beginner-picks` | Beginner Picks | 小白入门，首页主推 |
| `oracle-cards` | Oracle Cards | 分类展示能力 |
| `gift-sets` | Gift Sets | 送礼场景（如有套装） |
| `new-arrivals` | New Arrivals | 首页「新品」区块数据源 |

**Grill**：MVP 真的需要 5 个集合吗？

- **最少 viable**：`all-decks` + `beginner-picks` + 1 个分类（`oracle-cards`）
- 其余可 Phase 2 再加，避免空集合尴尬

**✅ 已定稿（用户选 B）**：

| Handle | 名称 | 用途 |
|--------|------|------|
| `beginner-picks` | Beginner Picks | 首页主 CTA 落地，新手策展 |
| `starter-kits` | Starter Kits | 套装（牌组 + guidebook） |
| `all-decks` | All Decks | 查看全部，兜底集合 |

---

## 三、页面总览：MVP vs 以后再说

### 图：用户主路径

```mermaid
flowchart LR
  A[首页] --> B[集合页]
  A --> C[商品页]
  B --> C
  C --> D[购物车]
  D --> E[Checkout<br/>Shopify 托管]
  A --> F[选牌指南 Blog]
  F --> C
  A --> G[About]
```

### 3.1 MVP 必做页面（主题要自己写的）

| 优先级 | 页面 | Shopify 模板 | 为什么必做 |
|--------|------|--------------|-----------|
| P0 | 首页 | `index.json` | 品牌第一印象 + section 配置能力 |
| P0 | 集合页 | `collection.json` | 分类浏览，复用 product-card |
| P0 | 商品页 | `product.json` | 变体、加购、塔罗品类核心 |
| P0 | 购物车 | `cart.json` 或 Cart Drawer | 电商链路闭环 |
| P0 | 404 | `404.json` | 小细节体现完整度 |
| P1 | 关于我们 | `page.about.json` | DTC 品牌故事，塔罗品类极重要 |
| P1 | FAQ | `page.faq.json` | 跨境：运输、退换、正品、新手问题 |
| P1 | 搜索页 | `search.json` | 商品多了以后的基础能力 |
| P1 | 密码页 | `password.json` | 开发商店预览 / 上线前展示 |

### 3.2 Shopify 自带 / 少定制的页面

| 页面 | 说明 | MVP 动作 |
|------|------|---------|
| Checkout 结账 | **不能主题深度定制**（Plus 另说） | 确保 Cart → Checkout 按钮可用即可 |
| 账户登录/注册 | `customers/` 模板 | 用 Dawn 默认或极简改样式 |
| 订单状态 | 客户账户内 | 不优先 |
| Policy 政策页 | 隐私/退款/条款 | 后台生成内容，套默认 `page.json` |

### 3.3 Phase 2（面试加分，MVP 不做也不翻车）

| 页面 | 价值 |
|------|------|
| Blog 列表 + 文章 | 内容营销、「How to Choose Your First Deck」 |
| Lookbook / Ritual Guide | 氛围图 + 品牌调性 |
| Contact 联系页 | 带表单或邮件链接 |
| 礼品留言 / 包装说明 | 定制化元素，贴近 Plus 客户需求 |

---

## 四、逐页 Grill：每个页面干什么、做什么 section

---

### 4.1 首页 `index.json` — 「3 秒内让人知道你在卖塔罗牌」

**必须回答**

- [ ] 第一屏是**大图氛围**还是**直接推畅销款**？
- [ ] 有没有明确的「新手入口」CTA？（塔罗站很常见）
- [ ] 要不要在首页放「免费选牌指南」引流 Blog？

**建议 Section 清单**

| Section | 作用 | 是否自定义 |
|---------|------|-----------|
| `hero-nordarcana` | 全屏氛围 + 主 CTA「Shop Beginner Decks」 | ✅ 自定义 |
| `featured-collection` | Beginner Picks 商品网格 | ✅ 自定义 |
| `brand-story` | 3 列 icon：Authentic / Artist-Made / Worldwide Shipping | ✅ 自定义 |
| `split-banner` | 推 Gift Sets 或 Oracle 分类 | ⭕ 可选 |
| `testimonials` | 假数据评价占位（面试说明是 demo） | ⭕ 可选 |
| `newsletter` | 邮件订阅 | 可复用 Dawn |

**Grill 题**：首页超过 5 个 section，LCP 会变差。你保留哪 3 个？

**你的决定**：

```
第一屏策略：C — 氛围 Hero + 下方 Starter Kit 区块（已定）
首页 section 最终列表（按顺序）：
1. hero-nordarcana       — 氛围图 + 「Find Your First Deck」→ Beginner Picks
2. starter-kit-featured  — 主推入门套装（牌组 + guidebook）
3. featured-collection   — Beginner Picks 商品网格 3–4 款
4. brand-trust           — Curated / Guide Included / Worldwide Shipping
5. newsletter            — 可选，时间紧可砍
```

---

### 4.2 集合页 `collection.json` — 「选牌浏览体验」

**必须回答**

- [ ] 网格几列？移动端 2 列是电商惯例
- [ ] 要不要集合头图 + 描述文案？（`collection.description`）
- [ ] 排序：价格 / 新品 / 畅销——MVP 做几种？

**建议能力**

- 商品卡片：图、标题、价格、`compare_at_price`（如有「原价」）
- 可选标签：「Beginner Friendly」「Bestseller」→ 用 **product tag** 或 **metafield**
- 分页或 Load more（二选一，别两个都做）

**Grill 题**：「Beginner Friendly」标签放 tag 还是 metafield？为什么？

**你的决定**：

```
集合数量：beginner-picks + starter-kits + all-decks（用户选 B）
商品卡片：图 + 标题 + 价格 + 标签（用户确认）
标签方案：product tag（Beginner Friendly / Guide Included）
排序方案：MVP 用 Shopify 默认（价格、新品）即可，不做自定义筛选
网格：移动端 2 列，桌面 3–4 列
集合头图：要，用 collection.description 写一句集合说明
分页：Shopify 默认分页（简单）
```

---

### 4.3 商品页 `product.json` — 「全站技术含量最高的一页」

塔罗牌商品页可能要展示的信息**比普通 T 恤多**：

| 信息块 | 来源 | MVP |
|--------|------|-----|
| 牌组尺寸（如 70×120mm） | variant metafield 或 description | ✅ |
| 牌数（78 张 / 44 张） | product metafield | ✅ |
| 语言（EN / 中英双语说明书） | variant 选项 | ✅ |
| 材质、产地 | description 或 metafield | ⭕ |
| 「适合入门」说明 | 固定文案或 metafield | ⭕ |

**建议 Section / 区块**

- 媒体画廊（多角度牌盒、抽卡示意图）
- 变体选择（语言 / 版本）
- 价格 + 加购 + **Buy it now**
- 简短牌组介绍（可折叠 accordion）
- 「What's in the box」清单
- 相关推荐（同集合 `recommendations` 或手动 collection）

**Grill 题**

1. 变体切换时，哪些字段要跟着变？（价格、库存、图？）
2. 库存为 0 时按钮文案和样式怎么处理？
3. 加购用 **Ajax** 还是 form submit？为什么面试要说 Ajax？

**你的决定**：

```
变体维度（options）：
  大部分商品：无变体，直接加购
  2–3 款商品：Option1 = Language（English / Bilingual）
加购交互：A · Ajax 加购 + Cart Drawer 滑出（已定）
变体切换时更新：价格、库存状态、按钮可点/不可点（MVP 图可不变）
库存为 0：按钮文案 Sold Out，禁用点击
商品详情区块（用户确认）：牌数 + 尺寸 + What's in the box + Why for beginners
实现方式：MVP 写在 product description；生产可改 metafield
```

---

### 4.4 购物车 — Drawer 还是独立页？

| 方案 | 优点 | 缺点 |
|------|------|------|
| **Cart Drawer** | 体验好，符合 DTC | JS 复杂度高 |
| **独立 cart.json** | 好调试，适合 MVP 先跑通 | 略显传统 |

**建议**：MVP **两个都要**——Drawer 为主，保留 `/cart` 页给直接访问和调试。

**✅ 已定稿（用户选 C）**：Cart Drawer + `/cart` 独立页，共用 Ajax 逻辑；免运费进度条 MVP 不做。

**必做功能**

- [ ] 行项目：图、标题、变体、单价、数量
- [ ] `+` / `-` 改数量（`/cart/change.js`）
- [ ] 删除
- [ ] Subtotal
- [ ] Checkout 按钮
- [ ] 空状态：「Your cart is empty」+ 回首页 CTA

**Grill 题**：购物车要不要做「还差 $X 免运费」？MVP 做还是不做？

---

### 4.5 关于页 `page.about` — 「神秘学品牌的信任感」

塔罗品类**极吃品牌叙事**。没有 About，站像杂货铺。

**建议内容块**

- 品牌起源（虚构即可，但要一致）
- 选品标准（插画质量、印刷、伦理采购…）
- 团队 / 工作室氛围图
- CTA 回 `beginner-picks`

**Grill 题**：About 页要不要做成「长滚动叙事」还是「短页 + 链接 Blog」？

**✅ 已定稿（用户选 C）**：叙事 = 帮新手少踩坑 + 全球策展好牌。

```
结构（短页滚动，3 段）：
1. 为什么做 NordArcana — 第一副牌不该难选
2. 我们怎么选牌 — 3 条策展标准（好上手 / 印刷质量 / 含指南优先）
3. CTA — Shop Beginner Picks
```

---

### 4.6 FAQ 页 — 「跨境 + 新手双重受众」

**建议问题分类**

1. **新手**：First deck 怎么选？Oracle 和 Tarot 区别？
2. **商品**：牌的光滑度、是否含 guidebook？
3. **物流**：发到 US/EU 多久？关税谁承担？（demo 可写通用文案）
4. **退换**：未拆封能否退？

**实现**：`page.faq.json` + accordion section（纯 Liquid/JS，无需 App）

**✅ 已定稿（用户选 C）**：新手 3 条 + 跨境 3 条，共 6 条 FAQ。

```
新手类：
1. Which deck should I buy first?
2. What's the difference between Tarot and Oracle cards?
3. Do your decks include a guidebook?

跨境类：
4. How long does shipping take?
5. Will I need to pay customs duties?
6. What is your return policy?
```

---

### 4.7 搜索页 `search.json`

MVP 商品 6–8 个时搜索不紧急，但**面试官问「商品到 200 个怎么办」**你要能指着这页说：

- 搜索结果区分 product / page / article
- 空结果有推荐集合

**建议**：MVP 用 Dawn 默认改样式即可，别深挖。

---

### 4.8 404 页

一行文案 + 回首页 + 推 `beginner-picks` 链接。  
小事，但能说明「页面矩阵想全了」。

**✅ 已定稿（用户确认）**：

```
标题：This page has drifted into the unknown.
CTA：Back to Home · Shop Beginner Picks
```

---

## 五、刻意不做的页面（面试时要主动说）

| 不做 | 原因 |
|------|------|
| 自定义 Checkout | 非 Plus 不可深度改，说了反而露怯 |
| 会员积分 / 订阅盒 | Scope 爆炸 |
| 在线抽牌 / 互动占卜 | 像 App 功能，偏离 Liquid MVP |
| 多语言完整 i18n | MVP 可先全 EN，README 写「Phase 2 做 Markets」 |
| 批发 B2B 门户 | 不是这个 Demo 的重点 |

**面试金句**：

> 「Checkout 我尊重平台边界，把精力放在主题前台的商品发现、加购体验和性能上；复杂互动会用 App 或 Headless 扩展，而不是硬塞进主题。」

---

## 六、MVP 页面矩阵定稿（待你签字）

把下面「待定」改成 ✅ 或 ❌，这就是你的 Scope 合同。

| 页面 | 模板文件 | 状态 | 预计自定义 Section 数 |
|------|----------|------|----------------------|
| 首页 | `index.json` | ✅ | 4（Hero + Starter Kit + Collection + Trust） |
| 集合页 | `collection.json` | ✅ | 1–2 |
| 商品页 | `product.json` | ✅ | 2–3 |
| 购物车页 | `cart.json` | ✅ | 1 |
| Cart Drawer | 全局 snippet/JS | ✅ | — |
| 关于 | `page.about.json` | ✅ | 1–2 |
| FAQ | `page.faq.json` | ✅ | 1 |
| 搜索 | `search.json` | ⏸ Dawn 默认 | 0 |
| 404 | `404.json` | ✅ | 1 |
| 密码页 | `password.json` | ✅ 开发商店默认 | 0 |
| Blog | `blog.json` / `article.json` | ❌ Phase 2 | — |

---

## 七、Grill Round Final — 口头答不上来就回来改文档

1. **你这个站 MVP 最少几个模板 JSON 文件？**（提示：不是「几个页面」那么简单）
2. **首页和集合页都会展示商品卡片，你怎么避免重复劳动？**
3. **塔罗新手套装是 1 个 Product 多 variant，还是 Bundle App？MVP 你怎么假做？**
4. **如果设计师给了 10 页 Figma，你如何用 Shopify 页面模型去对齐？**
5. **演示时只有 3 分钟，你会点哪 4 个 URL？**

---

## 八、推荐 MVP 最小页面集（我的投票）

如果你不想纠结，**先按这个砍 Scope**：

```
✅ 首页
✅ 集合页（beginner-picks + all-decks）
✅ 商品页
✅ Cart Drawer + cart 页
✅ About
✅ FAQ
✅ 404
⏸ Blog（第二周）
⏸ Search（用默认）
```

**对应面试演示路径（3 分钟）**：

```
/ → /collections/beginner-picks → /products/xxx → 加购 → 打开 Drawer → /cart → Checkout
```

---

## 九、你的回复模板（在 Cursor 里回复我，我们继续 Grill）

请按下面格式回复，下一轮我会根据你的答案 challenge：

```markdown
## Q1–Q6 答案
Q1:
Q2:
...

## 页面签字
首页：✅/❌
集合页：✅/❌
...

## 我有争议的点
（例如：我一定要做 Blog / 我一定要做在线抽牌）

## 品牌调性关键词（3 个）
```

---

*文档版本：v0.1 · NordArcana MVP · 对齐 `任务文档.md`*
