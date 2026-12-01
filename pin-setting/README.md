# Pin-on Bucket Mounting Dimensions

The four dimensions that decide whether a bucket fits the stick and the link of an excavator,
plus the ear openings and bucket widths. **All values are millimetres** unless the column name
ends in `_in`.

## What the dimensions mean

```
        stick side                  link side
             │                          │
        Pin R ●                        ● Pin F
             │                          │
       ┌─────┴──────────────────────────┴─────┐
       │   B-B R                   B-B F      │   ear opening (inside width)
       │◄───────►                 ◄──────►    │
       │                                      │
       └────────────────── C-C ───────────────┘   pin centre to pin centre
```

- **Pin R** — pin diameter on the stick side
- **Pin F** — pin diameter on the link side
- **B-B R** — inside width between the bucket ears, stick side
- **B-B F** — inside width between the bucket ears, link side (the "ear opening")
- **C-C** — distance between the two pin centres
- **Stick Width / Link Width** — width of the stick and of the link themselves; the source table
  only fills these in for some rows

Buying a pin starts from `pin_r_mm`. Cutting new ears needs `bb_f_mm` and `cc_mm` as well.
All three have to match together — matching only one will not fit.

## Files

| File | Rows | Contents |
|---|---|---|
| `pin-on-bucket-dimensions.csv` | 1,554 | Full PDF table, 19 columns including the original inch conversions and the PDF page number |
| `nz-common-buckets.csv` | 101 | The shop's commonly quoted machines, cleaned to one row per machine |
| `pin-settings-master.csv` | 1,655 | Both of the above in one table, with a `source` column |
| `cross-check.md` | — | Field-by-field comparison of the models both sources cover, including every difference |

## Columns

### `pin-on-bucket-dimensions.csv` (from the PDF)

| Column | Meaning | Notes |
|---|---|---|
| `manufacturer` | Manufacturer | Original spelling, typos included (`Takecuhi`) |
| `model` | Model | Original spelling; may contain linkage notes such as `w/ B Link` |
| `bucket_family` | Bucket family | The PDF's Bucket Family column; usually blank |
| `pin_r_mm` / `pin_r_in` | Stick-side pin diameter | Bold figures in the source are the measured values, the rest are conversions |
| `stick_width_mm` / `_in` | Stick width | Filled for roughly 20% of rows |
| `bb_r_mm` / `_in` | Stick-side ear opening | |
| `pin_f_mm` / `pin_f_in` | Link-side pin diameter | |
| `link_width_mm` / `_in` | Link width | Filled for roughly 20% of rows |
| `bb_f_mm` / `_in` | Link-side ear opening | The "ear opening" used when cutting bucket ears |
| `cc_mm` / `_in` | Pin centres | A few rows hold two values or a note (`485/512`, `370 top hole`); kept verbatim |
| `tip_radius_mm` / `_in` | Bucket tip radius | Filled for roughly 9% of rows |
| `page` | PDF page | For going back to the original document |

### `nz-common-buckets.csv` (shop list)

| Column | Meaning | Notes |
|---|---|---|
| `manufacturer` | Manufacturer | **Reassigned from the model name.** The source grouped `PCxx` (Komatsu) under Kubota and `SKxx` (Kobelco) under Sumitomo; corrected here |
| `model` | Model | Manufacturer prefix and qualifiers such as `or similar` removed |
| `pin_mm` | Pin diameter | Same meaning as `pin_r_mm` in the PDF table |
| `pin_centers_mm` | Pin centres | Same meaning as `cc_mm` |
| `link_width_mm` | Ear opening | Same meaning as `bb_f_mm` — **not** the PDF's `link_width_mm` column |
| `source_row` | Source row | Row number in the workbook's first sheet, for tracing |
| `note` | Note | Missing dimensions, contradictions inside the source, owner confirmations |

### `pin-settings-master.csv` (combined)

Column names follow the PDF's terminology. `source` is `pdf-2016` or `nz-list-2026-11`.

`cross_check` values:

| Value | Meaning |
|---|---|
| `match` | Both sources agree within 3 mm |
| `conflict` | Both sources disagree by more than 3 mm; still needs checking on the machine |
| `match+multi` | Agrees, but several PDF rows exist for the same model |
| `owner-confirmed` | Measured and confirmed by the owner; this is the value to use |
| `superseded-by-owner` | PDF figure replaced by an owner-confirmed value; do not use |
| *(empty)* | Only one source covers the model |

Rows are sorted by manufacturer and model, so the two sources sit next to each other for the
same machine. The combined table lists sources **side by side**; it does not pick a winner.
Where a `conflict` exists, both values are present and the resolution is recorded in
`cross-check.md`.

## Data quality

- 1,477 of the 1,554 PDF rows (95%) carry a pin diameter; the remaining 77 are incomplete in the
  original document and were not invented.
- 94 of the 101 shop-list rows have all three key dimensions; the other 7 have a model name only.
- Of the 48 models covered by both sources, 35 agree within 3 mm and 2 have been confirmed by the
  owner. The remaining 11 are out of tolerance and listed in `cross-check.md`.
- The shop workbook also contradicts itself in three places (Nante NT18D, Kubota U35, JCB
  8018CTS). Each is flagged in the `note` column together with the value that was kept.

## Quick use

```python
import pandas as pd
df = pd.read_csv("pin-setting/pin-settings-master.csv")

# every recorded variant of one model
df[(df.model.str.contains("PC60", case=False)) & (df.source == "pdf-2016")]

# reverse lookup: which machines take a 45 mm pin with 300-310 mm centres
df[(df.pin_r_mm == 45) & (df.cc_mm.between(300, 310))]
```
