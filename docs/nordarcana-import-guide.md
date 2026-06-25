# NordArcana 商品导入指南

## 文件

- **商品 CSV**：`docs/nordarcana_products_import.csv`（8 款商品，可直接导入）
- **参考导出**：`docs/products_export.csv`（Shopify 示例数据，可删可不删）

---

## 导入前建议

### 1. 是否删除旧的滑雪板示例商品？

| 做法 | 说明 |
|------|------|
| **推荐：先删掉** | Products → 全选示例商品 → Delete，后台更干净 |
| 保留 | 导入后会有滑雪板 + 塔罗牌混在一起，不影响开发但略乱 |

### 2. CSV 不含集合（Collections）

Shopify 商品 CSV **不能直接指定集合**，导入后需手动建集合并添加商品（约 5 分钟）。

---

## 导入步骤

1. 后台左侧 **Products**
2. 右上角 **Import**
3. 选择 `nordarcana_products_import.csv`
4. 勾选 **Upload products**（首次导入）
5. 点 **Upload and preview** → 检查无误 → **Import products**
6. 等待完成（图片从 Unsplash 拉取，可能需要 1～2 分钟）

---

## 导入后：创建 3 个集合

> **填写说明**：Title 和 Description 在创建页主表单填写；Handle 由系统根据 Title 自动生成，一般不用改。  
> Collection type 选 **Manual**，Theme template 保持 **Default collection**。

### Collection 1：Beginner Picks

- **Title**：`Beginner Picks`
- **Handle**：`beginner-picks`（自动生成，无需手填）
- **Description**（复制到 Description 富文本框）：

```
Curated tarot and oracle decks hand-picked for first-time readers. Easy imagery, helpful guidebooks, and no overwhelming symbolism — start your journey here.
```

- **添加商品**：
  - Rider-Waite Mini
  - Sunlit Oracle Deck
  - Moon Phase Tarot
  - Wild Forest Oracle
  - Complete Beginner Bundle

### Collection 2：Starter Kits

- **Title**：`Starter Kits`
- **Handle**：`starter-kits`（自动生成，无需手填）
- **Description**：

```
Everything you need for your first reading in one box. Each kit includes a deck, beginner guidebook, and storage bag — open the box and start reading today.
```

- **添加商品**：
  - First Reading Starter Kit
  - Complete Beginner Bundle

### Collection 3：All Decks

- **Title**：`All Decks`
- **Handle**：`all-decks`（自动生成，无需手填）
- **Description**：

```
Browse our full collection of tarot and oracle decks — from beginner-friendly picks to premium limited editions.
```

- **添加商品**：全部 8 款
  - Rider-Waite Mini
  - Sunlit Oracle Deck
  - Moon Phase Tarot
  - First Reading Starter Kit
  - Complete Beginner Bundle
  - Wild Forest Oracle
  - Arcana Noir Limited
  - Celestial Tarot Deluxe

路径：**Products → Collections → Create collection → Manual** → 选手动挑选商品 → **Save**。

---

## 商品清单速查

| Handle | 名称 | 价格 | Tags | 变体 |
|--------|------|------|------|------|
| `rider-waite-mini` | Rider-Waite Mini | $22 | beginner-friendly | 无 |
| `sunlit-oracle-deck` | Sunlit Oracle Deck | $24 / $26 | beginner-friendly | Language |
| `moon-phase-tarot` | Moon Phase Tarot | $28 | beginner-friendly | 无 |
| `first-reading-starter-kit` | First Reading Starter Kit | $35 | guide-included, beginner-friendly | 无 |
| `complete-beginner-bundle` | Complete Beginner Bundle | $42 | guide-included, beginner-friendly | 无 |
| `wild-forest-oracle` | Wild Forest Oracle | $26 | beginner-friendly | 无 |
| `arcana-noir-limited` | Arcana Noir Limited | $58 | premium, limited-edition | 无 |
| `celestial-tarot-deluxe` | Celestial Tarot Deluxe | $65 / $68 | premium | Language |

---

## 常见问题

**Q：图片没显示？**  
A：Unsplash 图片需联网下载。导入后等几分钟刷新；仍无图可在商品页手动 Upload image。

**Q：Tags 怎么用？**  
A：主题代码里用 `product.tags contains 'beginner-friendly'` 显示徽章。

**Q：变体商品怎么验证？**  
A：打开 Sunlit Oracle Deck 或 Celestial Tarot Deluxe，应能看到 Language：English / Bilingual。

---

## 下一步

集合建好后 → 初始化主题 `shopify theme init` → 开始写 Liquid 代码。
