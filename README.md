# Excavator Parts Data / 挖机配件资料库

Open reference data for excavator (digger) parts — dimensions, fitment and interchange info,
kept as plain CSV/Markdown so it can be read in Excel, on GitHub, or by a script.

挖掘机（挖机）配件公开资料库：尺寸、机型适配、互换信息。全部用 CSV / Markdown 存放，
Excel 能直接打开，脚本也能直接读。

> 一个模块一个模块地补，每天加一部分。当前进度见下表。
> Built one module at a time — see the table below for what is available today.

## Modules / 模块

| Folder | 内容 | Rows | Status |
|---|---|---|---|
| [`pin-setting/`](pin-setting/) | Pin-on 挖斗安装尺寸：销轴直径、销轴中心距、斗耳间距、铲斗宽度 | 1,655 | ✅ 已完成 (2026-12-02) |

Planned / 计划中：bucket capacity & weight、bucket tooth & adapter、bushing & seal kits、hydraulic hose & fittings。
（每一项等确认来源后再加，不猜数据。/ Each module is added only after its source is confirmed — no guessed data.）

## Sources / 数据来源

| 来源 | 说明 | 修订日期 |
|---|---|---|
| `EXCAVATOR Pin-on Bucket Mounting Dimensions & Diagram.pdf` | 全球 Pin-on 挖斗安装尺寸表，33 页，55 个厂商 | 2016-03-16 |
| `常用挖斗数据20261112.xlsx` | 自用常用机型清单（销轴直径 / 中心距 / 斗耳间距） | 2026-11-12 |

两个来源有重叠机型，重叠部分做了交叉核对，差异全部列在
[`pin-setting/cross-check.md`](pin-setting/cross-check.md)，没有擅自取舍。

## Conventions / 约定

- **单位一律毫米（mm）**，PDF 原表的英寸值原样保留在对应 `_in` 列。
- 字段名英文，`README` 里给中文对照。
- 缺失就是空单元格，**不填 0、不做推算**。
- 同一机型有多条记录时（不同代次 / 不同 linkage），保留多条，不合并。
- 厂商名、型号名保留原始写法（含原表拼写错误），便于对照原件。

## Disclaimer / 免责

数据来自第三方公开表格与内部记录，**仅作参考**。挖斗销孔配合属安全相关尺寸，
下单或加工前**必须按实机复测**（销轴直径、中心距、斗耳间距、耳板厚度四项）。
因直接采用本仓库数据造成的损失，本仓库不承担责任。

Reference only. Pin/bushing fitment is safety-relevant — always measure the actual machine
before ordering or machining.
