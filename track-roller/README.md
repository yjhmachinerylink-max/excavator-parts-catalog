# Track Rollers (Bottom Rollers)

Fitment and dimensional data for **74 track roller sizes** covering 13 excavator brands.
Every size has a **dimension drawing** and a **link to the part** in the shop.

Track rollers are the small wheels that carry the machine's weight along the track chain. Buying
the wrong one is almost always a dimension problem, not a machine problem — so this table lists
the measurements that decide whether a roller will fit, drawn to the published figures rather
than photographed.

All dimensions in **millimetres**, weight in **kg**. No prices and no stock levels are published
here by design; the shop link is where current price, availability and real product photos live.

## How the dimensions are measured

![Track roller dimensions D1, D2, L1, L2, B1, B2](images/roller-dimensions.png)

| Field | Meaning | What it decides |
|---|---|---|
| `d1_body_mm` | Body diameter (D1) | Roller sits at the right height under the track frame |
| `d2_flange_mm` | Flange diameter (D2) | Flange must clear the track link; wrong size chews the chain |
| `l1_body_mm` | Body length including both flanges (L1) | Running width of the roller drum |
| `l2_overall_mm` | Overall length including the axle stubs (L2) | Must fit between the track frame brackets |
| `b1_long_side_mm` | Long side centre-to-centre (B1) | Mounting hole spacing, long side |
| `b2_short_side_mm` | Short side centre-to-centre (B2) | Mounting hole spacing, short side |
| `b3_hole_thread` | Hole / thread size (B3) | Bolt or stud size, e.g. `M14`, `18`, `M10` |
| `holes` | Number of mounting holes | Usually 2 or 4 |
| `weight_kg` | Unit weight | Freight and lifting |

`flange` is `Single`, `Double` or `—`. A **single flange** roller has one retaining flange and
suits most excavators; a **double flange** roller has flanges on both sides and is used where the
track has to be held from both sides. Where the source lists no flange, the field shows `—`
rather than a guess.

## Drawings

Each row points at `drawings/<sku>.svg` — a clean vector drawing built from that row's own
dimensions, in two views:

- **SIDE VIEW** — L1 (drum incl. flanges), L2 (overall incl. axle stubs), D1 (body Ø), D2 (flange Ø)
- **MOUNTING VIEW** — B1 and B2 hole centres, hole count and thread size

The drawings are generated from the published numbers, so a drawing can never disagree with its
row. They are **not to scale between views** (each view is scaled to fit); read the numbers, not
the proportions. Vector means they stay sharp at any zoom and print cleanly at A4.

## Buy the part / see real photos

Every row carries `product_url`, which opens the part in the shop. That page has the current
price, availability, and the actual product photographs — this repository deliberately carries
none of those, so the data never goes stale when pricing or stock moves.

## Files

| File | Contents |
|---|---|
| `track-roller-fitment.csv` | 74 sizes — machine, SKU, flange type, all dimensions, drawing path, shop link |
| `drawings/*.svg` | One dimension drawing per SKU, named after the SKU (e.g. `tr-pc100-3.svg`) |
| `images/roller-dimensions.png` | The D1/D2/L1/L2/B1/B2 reference diagram shown above |

## Coverage by brand

| Brand | Sizes | Brand | Sizes |
|---|---|---|---|
| Komatsu | 16 | Caterpillar | 9 |
| Kubota | 10 | Kobelco | 7 |
| Hitachi | 9 | Yanmar | 6 |
| Takeuchi | 4 | Sumitomo | 3 |
| Volvo | 3 | IHI | 3 |
| Doosan | 2 | Hyundai | 1 |
| Other (Sunward) | 1 | **Total** | **74** |

## How to use it

1. Find the machine in the `machine` column — one row may cover several models that share the
   same roller (e.g. `Komatsu PC100-3 / PC120-5`).
2. Open the drawing and check the four critical dimensions: `d1_body_mm`, `d2_flange_mm`,
   `b1_long_side_mm`, `l2_overall_mm`.
3. Measure the roller you are replacing with a caliper. Flange diameter and hole spacing are
   where most wrong orders come from.
4. `flange` tells you single or double; the SKU often carries it too (`SF` = single flange,
   `DF` = double flange).

`machine` is the fitment as published by the supplier. Where a model appears in more than one
row, the rollers are different sizes — never assume two rows are interchangeable.

## Contact and corrections

Maintained by **YJH Machinery Link Ltd** (trading as Digger Parts Direct), New Zealand.

- Email: **YjhmachineryLink@gmail.com**
- Website: **https://diggerpartsdirect.co.nz**

If a dimension is wrong, or you have a roller that is missing here, send the make, model, SKU
and the values you measured. Corrections are folded into the next revision and the previous
figure is kept with a note so the change stays traceable.
