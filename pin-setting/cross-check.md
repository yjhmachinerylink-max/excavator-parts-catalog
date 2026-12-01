# Cross-check between the two sources

Every machine model that appears in both the 2016 PDF mounting table and the shop's own
common-bucket workbook dated 2026-11-12 is compared field by field.

Tolerance: pin diameter, pin centres and ear opening are treated as agreeing when they differ
by 3 mm or less (rounding and measuring tolerance between the two sources).

| Item | Count |
|---|---|
| Rows in the PDF table | 1554 |
| Rows in the shop list (after cleaning and de-duplication) | 101 |
| Models found in both sources | 48 |
| Agree within 3 mm | 35 |
| Owner-confirmed, confirming value wins | 2 |
| Still out of tolerance, needs checking | 11 |

## Confirmed by the owner

These values were checked against real machines by the shop owner and override both sources.
The superseded figures are kept in the repo for traceability but must not be used.

| Make | Model | Final value (Pin Ø / C-C / B-B F) | PDF value | Note |
|---|---|---|---|---|
| Komatsu | PC20 | 30 / 200 / 130 mm | 35 / 180 / 145 mm (p17) | Owner-confirmed 2026-12-02 |
| Sumitomo | SH120 | 65 / 375 / 255 mm | 65 / 385 / 255 mm (p26) | Owner-confirmed 2026-12-02 |

> **Sumitomo SH120** — the PDF lists SH120, SH120-2 and SH120CT-2 at 385 mm, and SH120-3 at
> 355 mm. The 355 mm in the old shop list most likely came from SH120-3. The owner measured
> the SH120 at **375 mm**, so SH120 = 375 mm here and the PDF 385 mm rows are tagged
> `superseded-by-owner` in `pin-settings-master.csv`. For a real SH120-3, use the PDF 355 mm.
>
> **Komatsu PC20** — the PDF lists PC 20 and PC 20-6 at 35 / 180 / 145 mm; the 30 mm pin and
> 200 mm centres in the shop list match the PC 20MRX rows (which the PDF gives 125 mm ears,
> 5 mm narrower). The owner confirmed **30 / 200 / 130 mm**, which is what this repo uses.

## Needs checking on the machine

`PDF` is the 2016 table, `Shop list` is what the shop's own spreadsheet records.
`PDF page` lets you go back to the original document.

| Make | Model | Field | PDF (mm) | Shop list (mm) | Diff (mm) | PDF page |
|---|---|---|---|---|---|---|
| Caterpillar | CAT308 | Pin diameter (Pin Ø) | 45 | 50 | +5 | p3 |
| Caterpillar |  | Ear opening (B-B F) | 186 | 201 | +15 | p3 |
| Caterpillar | CAT320 | Pin centres (C-C) | 445 | 440 | -5 | p3 |
| Caterpillar |  | Ear opening (B-B F) | 311 | 325 | +14 | p3 |
| Hyundai | R55-7 | Ear opening (B-B F) | 167 | 163 | -4 | p11 |
| Hitachi | EX60 | Pin centres (C-C) | 310 | 303 | -7 | p9 |
| Hitachi |  | Ear opening (B-B F) | 180 | 185 | +5 | p9 |
| Komatsu | PC40 | Pin centres (C-C) | 240 | 226 | -14 | p17 |
| Komatsu | PC60 | Pin centres (C-C) | 312 | 303 | -9 | p18 |
| Komatsu | PC120 | Pin centres (C-C) | 374 | 370 | -4 | p18 |
| Kobelco | SK60 | Pin centres (C-C) | 290 | 285 | -5 | p15 |
| Kobelco | SK200 | Ear opening (B-B F) | 327 | 320 | -7 | p16 |
| Yanmar | B7 | Pin centres (C-C) | 105 | 110 | +5 | p31 |
| Yanmar | B27 | Ear opening (B-B F) | 141 | 145 | +4 | p31 |

Most gaps are 4-15 mm and may come from different machine generations or different linkage
set-ups, or from a transcription error on one side. **Measure the machine before ordering;**
do not take either figure on trust for these models.

## Conflicts inside the shop list itself

The workbook disagrees with itself in a few places. These are flagged in the `note` column of
`nz-common-buckets.csv`:

1. **Nante NT18D** — sheet `Bucket` (first sheet) row 40 records 120 mm centres, row 179 records
   sheet `Sheet1` also records 118 mm. 118 mm is kept; 120 mm is doubtful.
2. **Kubota U35** — sheet `Bucket` (first sheet) row 50 records 171 mm centres / 135 mm ears, sheet `Sheet1`
   records 186 mm / 136 mm. A 15 mm gap, unresolved.
3. **JCB 8018CTS** — the source writes the ear opening as `95-07`; 95 mm is used and the `07`
   looks like a typo.

## Models with no dimensions at all

7 rows in `nz-common-buckets.csv` carry a model name only (Hitachi EX200, IHI 11G, IHI 30G, Kubota KX030 3 ton, Kubota KX161 5ton, Kubota KH60, ZoomLion ZE27GU). They need measuring or a
manufacturer specification sheet before they can be used.

## Known issues in the PDF source (kept as-is, not edited)

- Some rows are only half filled in (for example the second Caterpillar 305CR row has widths and
  centres but no pin diameter): 77 of 1554 rows have no Pin R diameter.
- Manufacturer names contain typos (`Takecuhi` for Takeuchi, `IHI (Cheiftain)`), and model
  names are inconsistent about spaces and capitals (`CX 47` and `CX47` both occur).
- The same make and model can appear several times (168 groups, 350 rows) because the table
  lists different linkages and generations separately (`320 w/ B Link`, `320 w/ C Link`).
  These have deliberately not been merged.
- The table was last revised on 2016-03-16, so machines released after that are not covered.
