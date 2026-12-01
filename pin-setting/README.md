# Pin-on 挖斗安装尺寸 / Pin-on Bucket Mounting Dimensions

挖斗挂到斗杆（stick）和小臂连杆（link）上的四个关键尺寸，以及斗耳宽度和铲斗宽度。
All values in **mm** unless the column name ends with `_in`.

## 先看懂这张图 / How the dimensions are named

```
        斗杆 stick                    连杆 link
           │                            │
      Pin R ●                          ● Pin F
           │                            │
     ┌─────┴────────────────────────────┴─────┐
     │   B-B R                     B-B F      │   ← 斗耳间距（内宽）
     │◄───────►                   ◄──────►    │
     │                                        │
     └─────────────────── C-C ────────────────┘   ← 两销轴中心距
```

- **Pin R**：斗杆侧销轴直径 / stick-side pin diameter
- **Pin F**：连杆侧销轴直径 / link-side pin diameter
- **B-B R**：斗杆侧两耳板内宽 / bucket ear opening, stick side
- **B-B F**：连杆侧两耳板内宽（"斗耳间距"）/ bucket ear opening, link side
- **C-C**：两销轴中心距 / pin centre to pin centre
- **Stick Width / Link Width**：斗杆、连杆本身的宽度；原表并不每行都填

> 买销轴看 `pin_r_mm`；做斗耳看 `bb_f_mm` 和 `cc_mm`。三个必须一起对，只对一个装不上。
> Pin diameter buys the pin; B-B F and C-C cut the ears. All three must match together.

## 文件 / Files

| 文件 | 行数 | 说明 |
|---|---|---|
| `pin-on-bucket-dimensions.csv` | 1,554 | PDF 原表全量，19 列含英寸换算值与 PDF 页码 |
| `nz-common-buckets.csv` | 101 | 《常用挖斗数据 2026-11-12》清洗结果，一行一台机型 |
| `pin-settings-master.csv` | 1,655 | 上面两份合并成一张表，`source` 列区分出处 |
| `cross-check.md` | — | 两个来源重叠机型的逐条比对与差异清单 |

## 字段 / Columns

### `pin-on-bucket-dimensions.csv`（PDF 原表）

| 列 | 中文 | 说明 |
|---|---|---|
| `manufacturer` | 厂商 | 保留原表写法，含拼写错误（如 `Takecuhi`） |
| `model` | 型号 | 原表写法，可能含 `w/ B Link` 等连杆说明 |
| `bucket_family` | 斗型族 | 原表的 Bucket Family 列，多数为空 |
| `pin_r_mm` / `pin_r_in` | 斗杆侧销轴直径 | 原表的源数据为粗体、换算值为常规字重 |
| `stick_width_mm` / `_in` | 斗杆宽度 | 仅约 20% 的行有值 |
| `bb_r_mm` / `_in` | 斗杆侧斗耳内宽 | |
| `pin_f_mm` / `pin_f_in` | 连杆侧销轴直径 | |
| `link_width_mm` / `_in` | 连杆宽度 | 仅约 20% 的行有值 |
| `bb_f_mm` / `_in` | 连杆侧斗耳内宽 | 即"斗耳间距" |
| `cc_mm` / `_in` | 销轴中心距 | 少数行为 `485/512`、`370 top hole` 等两值/注释写法，原样保留 |
| `tip_radius_mm` / `_in` | 斗尖回转半径 | 仅 9% 的行有值 |
| `page` | PDF 页码 | 可回原件核对 |

### `nz-common-buckets.csv`（常用机型）

| 列 | 中文 | 说明 |
|---|---|---|
| `manufacturer` | 厂商 | **按型号重新判定过**。原表把 `PCxx`（小松）归在 Kubota 组、`SKxx`（神钢）归在 Sumitomo 组，已纠正 |
| `model` | 型号 | 去掉厂商前缀与 `or similar` 等修饰 |
| `pin_mm` | 销轴直径 | 对应 PDF 的 `pin_r_mm` |
| `pin_centers_mm` | 销轴中心距 | 对应 PDF 的 `cc_mm` |
| `link_width_mm` | 斗耳间距 | 对应 PDF 的 `bb_f_mm`（**不是** PDF 的 `link_width_mm`） |
| `source_row` | 原表行号 | 指 xlsx「挖斗」表行号，可回溯 |
| `note` | 备注 | 参数不全、源表前后矛盾等 |

### `pin-settings-master.csv`（合并表）

列名统一为 PDF 的口径，`source` 为 `pdf-2016` 或 `nz-list-2026-11`，
`cross_check` 为 `match` / `conflict` / `match+multi` / 空。
按 `manufacturer` + `model` 排序，两家来源的同一机型会相邻出现。

**注意**：合并表是"并排"，不是"取其一"。出现 `conflict` 时两个值都在，取舍写在 `cross-check.md`。

## 数据质量 / Data quality

- PDF 1,554 行中 1,477 行（95%）有销轴直径；其余 77 行原件本身就缺，未补。
- 「挖斗」表 101 行中 94 行三个关键尺寸齐全；7 行只有型号没数据。
- 两边都能对上的 48 个机型里，35 个三项一致（±3 mm），**13 个存在超差**——全部列在 `cross-check.md`，
  其中最大差异是 Sumitomo SH120 中心距（PDF 385 / 常用表 355，差 30 mm）。
- 常用表内部也有矛盾（Nante NT18D 的 120 与 118、Kubota U35 的 171 与 186），已在 `note` 列标注，
  并用 `Sheet1` 作第三方佐证保留其一。

## 怎么用 / Quick use

```python
import pandas as pd
df = pd.read_csv("pin-setting/pin-settings-master.csv")
df[(df.model.str.contains("PC60", case=False)) & (df.source == "pdf-2016")]
```

按尺寸反查机型（客户拿销轴来配）：

```python
df[(df.pin_r_mm == 45) & (df.cc_mm.between(300, 310))]
```
