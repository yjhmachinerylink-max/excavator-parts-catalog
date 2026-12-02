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

Each row points at `drawings/<sku>-chart.jpg` — the **manufacturer's own specification drawing**
for that size, taken from the product gallery of the shop listing. Nothing here is redrawn or
approximated: what you see is the drawing the factory issues, with its real tolerances.

Most charts show two views plus a specification table:

- **Section / side view** — L1 (body incl. flanges), L2 (full length), D1 (body Ø), D2 (flange Ø)
- **End view** — B1 and B2 hole centres, B3 hole diameter, hole count

Two things to watch for:

- **B1/B2 labelling varies between factories.** Some charts call B1 the long side and B2 the
  short side; others do the opposite. Both are printed on the chart — match by the printed value
  and the spacing you measured, not by the letter.
- Chart annotations are in the factory's original language (often Chinese). They are technical
  notes such as hardening depth and assembly instructions, kept exactly as issued.

`—` in the Links column means **no chart is published for that size** (`TR-PC40SF`, `TR-DH55DF`).
Rather than draw a substitute, the field is left empty — the shop link still shows real photos.

## Buy the part / see real photos

Every row carries `product_url`, which opens the part in the shop. That page has the current
price, availability, and the actual product photographs — this repository deliberately carries
none of those, so the data never goes stale when pricing or stock moves.

> GitHub displays `.csv` files as plain text, so the URL column is not clickable there.
> Use the table below instead: each SKU links to its drawing and to its shop page.

## Full fitment table

Click **Drawing** to open that size's dimension drawing, **Buy** to open the part in the shop.

<!-- FITMENT-TABLE:START -->
| Brand | Machine / fitment | SKU | Flange | D1 | D2 | L1 | L2 | B1 | B2 | B3 | Holes | kg | Links |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---|
| Komatsu | komatsu d21A | `TR-Kom-D21A-DF` | Double | 133 | 153 | 240 | 260 | — | — | 15.5 | ? | 18 | [Chart](drawings/tr-kom-d21a-df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-double-flange-for-komatsu-d21a/) |
| Komatsu | komatsu d31p-17 | `TR-Kom-D31P-17-SF` | Single | 170 | 196 | 240 | 292 | 102 | — | 17 | 2 | 28 | [Chart](drawings/tr-kom-d31p-17-sf-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-komatsu-d31p-17/) |
| Komatsu | Komatsu PC100-3 | `TR-PC100-3` | — | 130 | 158 | 177 | 278 | 238 | 102 | 18 | 4 | 12 | [Chart](drawings/tr-pc100-3-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc100-3/) |
| Komatsu | Komatsu PC100-3 / PC120-5 | `TR-PC100-5` | — | 134 | 164 | 165 | 280 | 250 | 102 | 17.4 | 4 | 12 | [Chart](drawings/tr-pc100-5-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc100-5-pc120/) |
| Komatsu | Komatsu PC18 Single Flange | `TR-PC18SF` | Single | 82 | 97 | 88 | 113 | 110 | 88 | M10 | 4 | 3.5 | [Chart](drawings/tr-pc18sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc18-single-flange-part-no22j-30-15700/) |
| Komatsu | Komatsu PC200-5/PC200-6/PC200-7/PC200-8 （SK200) | `TR-PC200` | — | 150 | 185 | 221 | 353 | 310 | 110 | 20 | 4 | 20 | [Chart](drawings/tr-pc200-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc200-5-pc200-6-pc200-7-pc200-8/) |
| Komatsu | Komatsu PC30 Double Flange | `TR-PC30DF` | Double | 86 | 106 | 112 | 175 | 160 | — | M14 | 2 | 4.5 | [Chart](drawings/tr-pc30df-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc30-double-flange-86106112-160m14/) |
| Komatsu | Komatsu PC30 Single Flange /EX30 SF | `TR-PC30SF` | Single | 86 | 107 | 160 | 175 | 160 | — | M14 | 2 | 4.5 | [Chart](drawings/tr-pc30sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc30-single-flange-ex30-sf86107112-160m14/) |
| Komatsu | Komatsu PC40 -3 | `TR-PC40-B2-100` | Double | 94 | 113 | 115 | 168 | 161 | 101 | M14 | 4 | 6.5 | [Chart](drawings/tr-pc40-b2-100-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/double-flange-track-roller-for-komatsu-pc40-3/) |
| Komatsu | Komatsu PC40-3 | `TR-PC40-clamp-90` | Double | 91 | 110 | 160 | 172 | 90 | — | M14 | 2 | 6.5 | [Chart](drawings/tr-pc40-clamp-90-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/double-flange-track-roller-for-komatsu-pc40/) |
| Komatsu | Komatsu PC40/PC50 | `TR-PC40SF` | Single | 98 | 120 | 118 | 176 | 161 | — | M16 | 2 | 4.5 | — · [Buy](https://diggerpartsdirect.co.nz/product/single-side-track-roller-for-komatsu-pc40-pc50-8610780-160m14/) |
| Komatsu | Komatsu PC40/PC50/PC55 | `TR-PC40DF` | Double | 96 | 120 | 122 | 173 | 161 | — | M14 | 2 | 6.5 | [Chart](drawings/tr-pc40df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc40-pc50-pc55-double-side/) |
| Komatsu | Komatsu PC55 | `TR-PC55SF` | Single | 98 | 119 | 110 | 175 | 162 | — | M14 | 2 | — | [Chart](drawings/tr-pc55sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/single-side-track-roller-for-komatsu-pc55/) |
| Komatsu | Komatsu PC60-5 / PC60-6 Double Flange | `TR-PC60-5` | Double | 130 | 155 | 140 | 242 | 204 | 90 | 16 | 4 | — | [Chart](drawings/tr-pc60-5-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc60-5-pc60-6-double-flange/) |
| Komatsu | Komatsu PC60-7 double flange | `TR-PC60-7DF` | Double | 125 | 185 | 174 | 269 | 234 | 90 | 16 | 4 | — | [Chart](drawings/tr-pc60-7df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc60-7-double-flange/) |
| Komatsu | Komatsu PC60-7 single flange | `TR-PC60-7SF` | Single | 120 | 150 | 130 | 240 | 204 | 90 | 16 | 4 | — | [Chart](drawings/tr-pc60-7sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-komatsu-pc60-7-single-flange/) |
| Kubota | Kubota KH61//U50 double flange | `TR-KU-KH61` | Double | 85 | 135 | 183 | 215 | 199 | — | M16 | 2 | 4.5 | [Chart](drawings/tr-ku-kh61-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-kh61-or-u50-double-flange/) |
| Kubota | Kubota KH90 double flange | `TR-KU-KH90` | Double | 90 | 118 | 110 | 190 | 162 | 75 | 13 | 4 | 6.5 | [Chart](drawings/tr-ku-kh90-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-kh90-double-flange/) |
| Kubota | Kubota KX135 double flange (same as TR-KU-KX91DF) | `TR-KU-KX135` | Double | 85 | 120 | 145 | 190 | 170 | — | M12 | 2 | 6.5 | [Chart](drawings/tr-ku-kx135-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-kx91-kx135-double-flange/) |
| Kubota | Kubota KX41-3 same as TR-KU-KX91 | `TR-KU-KX41` | — | 80 | 108 | 100 | 152 | 130 | — | M10 | 2 | 6.5 | [Chart](drawings/tr-ku-kx41-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-kx41-single-flange/) |
| Kubota | Kubota KX91 / KX135 double flange | `TR-KU-KX91DF` | Double | 90 | 120 | 154 | 190 | 170 | — | M10 | 2 | 6.5 | [Chart](drawings/tr-ku-kx91df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-kx91-kx135-double-flange-part-no-rd118-21700-rb511-21705-d190-d2120-l1154-l2190-b1170-b2nil-b3m10/) |
| Kubota | Kubota KX91 / KX135 KX15 Single flange same as U35 same as TR-KU-KX41 | `TR-KU-KX91SF` | Single | 80 | 109 | 102 | 152 | 135 | — | M12 | 2 | 6.5 | [Chart](drawings/tr-ku-kx91sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-kx91-single-flange/) |
| Kubota | Kubota U17 single flange | `TR-KU-U17` | Single | 80 | 108 | 71 | 150 | 136 | — | M12 | 2 | 3.5 | [Chart](drawings/tr-ku-u17-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-u17-single-flange/) |
| Kubota | Kubota U20 KX36-2 KX41-2 KX41-2S single flenge | `TR-KU-U20SF` | Single | 75 | 110 | 105 | 182 | 165 | — | M12 | 2 | 5 | [Chart](drawings/tr-ku-u20sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-u20-kx36-2-kx41-2-kx41-2s-single-flenge-part-no-1207028/) |
| Kubota | Kubota U20 U20-3 double flenge | `TR-KU-U20DF` | Double | 67 | 109 | 133 | 166 | 150 | — | M12 | 2 | 3.5 | [Chart](drawings/tr-ku-u20df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-u20-double-flange/) |
| Kubota | Kubota U35 double flange same as KX91DF/KX135 (same as kx91DF/kx135/KX30) | `TR-KU-U35` | Double | 82 | 130 | 146 | 191 | 175 | — | 12 | 2 | 6.5 | [Chart](drawings/tr-ku-u35-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kubota-u35-double-flange/) |
| Hitachi | Hitachi EX120-5/EX100 | `TR-EX120` | — | 130 | 160 | 186 | 287 | 250 | 89 | 17.5 | 4 | 12 | [Chart](drawings/tr-ex120-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex120-5-ex100/) |
| Hitachi | Hitachi EX200-2 / EX200-6 / ZAX200LC-3 | `TR-EX200-2` | — | 150 | 185 | 242 | 332 | 290 | 102 | 19.5 | 4 | 20 | [Chart](drawings/tr-ex200-2-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex200-2-ex200-6-zax200lc-3/) |
| Hitachi | Hitachi EX30 / Komatsu PC30 Single Flange same as TR-PC30SF | `TR-EX30S` | Single | 86 | 107 | 112 | 175 | 160 | — | M14 | 2 | 3.5 | [Chart](drawings/tr-ex30s-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex30-komatsu-pc30-single-flange/) |
| Hitachi | Hitachi EX40 same as TR-EX55S | `TR-EX40S` | — | 94 | 120 | 144 | 200 | 192 | — | M16 | 2 | 4.5 | [Chart](drawings/tr-ex40s-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex4098120140-190m16/) |
| Hitachi | Hitachi EX400 | `TR-EX400` | — | 200 | 240 | 278 | 442 | 400 | 125 | 23.5 | 4 | 45 | [Chart](drawings/tr-ex400-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex400/) |
| Hitachi | Hitachi EX55 same as TR-EX40S | `TR-EX55SF` | — | 94 | 120 | 144 | 200 | 192 | — | M16 | 2 | 6.5 | [Chart](drawings/tr-ex55sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex5596120142-190m18/) |
| Hitachi | Hitachi EX60-2 double Flange | `TR-EX60-2DF` | Double | 120 | 145 | 152 | 248 | 216 | 82 | 15 | 4 | 10 | [Chart](drawings/tr-ex60-2df-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex60-2-double-flange/) |
| Hitachi | Hitachi EX60/EX70 double Flange | `TR-EX70DF` | Double | 110 | 135 | 145 | 226 | 198 | 82 | 15 | 4 | 6.5 | [Chart](drawings/tr-ex70df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-ex60-ex70-double-flange/) |
| Hitachi | Hitachi UH057 / EX60-1 | `TR-EX60-1` | — | 106 | 144 | 154 | 248 | 216 | 82 | M16 | 4 | 6.5 | [Chart](drawings/tr-ex60-1-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hitachi-uh057-ex60-1/) |
| Caterpillar | CAT 301.5 same as TR-KU-KX41 | `TR-CAT301.5` | Single | 80 | 98 | 102 | 153 | 135 | — | M12 | 2 | 3.5 | [Chart](drawings/tr-cat301.5-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-cat-301-5/) |
| Caterpillar | CAT 303 / CR 302.5 / 303.5 | `TR-CAT303SF` | Single | 96 | 116 | 106 | 140 | 140 | 51 | 13 | 4 | 3.5 | [Chart](drawings/tr-cat303sf-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-cat-303/) |
| Caterpillar | CAT 312B / 120B/ 312 | `TR-CAT312` | — | 130 | 168 | 186 | 303 | 265 | 80 | 17.5 | 4 | 15 | [Chart](drawings/tr-cat312-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-cat-312b-120b-312/) |
| Caterpillar | CAT 320 / 320B/ 320C/320D/200B | `TR-CAT320` | — | 150 | 185 | 218 | 336 | 296 | 98 | 22 | 4 | 20 | [Chart](drawings/tr-cat320-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-cat-320-320b-320c-320d-200b/) |
| Caterpillar | CAT 325 double flange | `TR-CAT325` | Double | 162 | 195 | 240 | 382 | 340 | 106 | 21.5 | 4 | 30 | [Chart](drawings/tr-cat325-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-cat-325/) |
| Caterpillar | CAT 55/305/305.5/304/306 | `TR-CAT55` | — | 99 | 128 | 112 | 192 | 150 | 50 | 13 | 4 | 6.5 | [Chart](drawings/tr-cat55-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-cat-55-305-5-304-306/) |
| Caterpillar | CAT E305E2 single flange | `TR-CATE305E2` | Single | 98 | 128 | 125 | 173 | 163 | — | 14 | 2 | 6.5 | [Chart](drawings/tr-cate305e2-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-cat-e305e2/) |
| Caterpillar | CAT E70B / E307 | `TR-CAT70B` | — | 110 | 135 | 136 | 239 | 207 | 59 | 13.8 | 4 | 6.5 | [Chart](drawings/tr-cat70b-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-cat-e70b-e307110138106-60-20814/) |
| Caterpillar | CAT.304E2 / E303MR | `TR-CAT302.5` | Single | 86 | 113 | 112 | 179 | 164 | — | M16 | 2 | 3.5 | [Chart](drawings/tr-cat302.5-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-cat-302-5/) |
| Kobelco | Kobelco SK100 | `TR-SK100` | — | 120 | 145 | 140 | 239 | 199 | 70 | 15 | 4 | 12 | [Chart](drawings/tr-sk100-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sk120-5-sk100/) |
| Kobelco | Kobelco SK15 double flange | `TR-SK15` | Double | 74 | 113 | 110 | 136 | 60 | — | M10 | 2 | 3.5 | [Chart](drawings/tr-sk15-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sk15-double-flange/) |
| Kobelco | Kobelco SK20 (same as TR-SK20) | `TR-SR20` | — | 80 | 128 | 138 | 158 | 167 | — | 12 | 2 | 3.5 | [Chart](drawings/tr-sr20-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sr20/) |
| Kobelco | Kobelco SK200-3, SK200-5, SK200-6 same as PC200 | `TR-SK200-6` | — | 150 | 185 | 230 | 356 | 310 | 110 | 19.5 | 4 | 20 | [Chart](drawings/tr-sk200-6-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sk200-3sk200-5-sk200-6156188174-11031019/) |
| Kobelco | Kobelco SK30 / SK35 double flange | `TR-SK30A` | Double | 89 | 143 | 146 | 179 | 179 | — | 12.5 | 2 | 4.5 | [Chart](drawings/tr-sk30a-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sk30-sk35-double-flange89143146179-17912-5/) |
| Kobelco | Kobelco SK45 double Flange | `TR-SK45DF` | Double | 95 | 151 | 170 | 200 | 80 | — | 15 | 2 | 6.5 | [Chart](drawings/tr-sk45df-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sk45/) |
| Kobelco | Kobelco SK60 | `TR-SK60` | — | 120 | 145 | 140 | 239 | 199 | 70 | 15 | 4 | 8 | [Chart](drawings/tr-sk60-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-kobelco-sk60/) |
| Yanmar | Yanmar B27 double flange | `TR-Yan-B27` | Double | 85 | 128 | 134 | 164 | 164 | — | M16 | 2 | 4.5 | [Chart](drawings/tr-yan-b27-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-yanmar-b27-double-flange/) |
| Yanmar | Yanmar SV100 | `TR-Yan-SV100` | — | 120 | 136 | 170 | 252 | 235 | — | 16 | 2 | 10 | [Chart](drawings/tr-yan-sv100-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-yanmar-sv100/) |
| Yanmar | Yanmar vio20-3 | `TR-Yan-Vio20-3` | — | 72 | 110 | 111 | 126 | 126 | — | 10.5 | 2 | 3.5 | [Chart](drawings/tr-yan-vio20-3-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-yanmar-vio20-3/) |
| Yanmar | Yanmar Vio35/Vio30/Vio36 | `TR-Yan-Vio35` | Double | 84 | 140 | 130 | 165 | 165 | — | M16 | 2 | 4.5 | [Chart](drawings/tr-yan-vio35-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-double-flange-for-yanmar-vio35-vio30/) |
| Yanmar | Yanmar vio55 type A | `TR-Yan-Vio55-A` | — | 110 | 157 | 160 | 175 | 165 | — | 13.5 | 2 | 6.5 | [Chart](drawings/tr-yan-vio55-a-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-yanmar-vio5511016080-14/) |
| Yanmar | Yanmar vio55 type B | `TR-Yan-Vio55-B` | — | 110 | 158 | 180 | 207 | 185 | — | 14 | 2 | 6.5 | [Chart](drawings/tr-yan-vio55-b-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-yanmar-vio55-type-b/) |
| Takeuchi | takeuchi TB145 double flenge | `TR-TA-TB145` | Double | 110 | 137 | 130 | 207 | 175 | 85 | 13 | 4 | 6.5 | [Chart](drawings/tr-ta-tb145-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-takeuchi-tb145-double-flenge/) |
| Takeuchi | takeuchi TB16 double flenge | `TR-TA-TB16` | Double | 88 | 108 | 94 | 125 | 125 | — | M12 | 2 | 3.5 | [Chart](drawings/tr-ta-tb16-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-takeuchi-tb16-double-flenge/) |
| Takeuchi | takeuchi TB35 double flenge | `TR-TA-TB35` | Double | 91 | 114 | 110 | 177 | 159 | — | M14 | 2 | 4.5 | [Chart](drawings/tr-ta-tb35-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-takeuchi-tb35-double-flange/) |
| Takeuchi | takeuchi TB45 double flenge 6 install holes | `TR-TA-TB45` | Double | 91 | 111 | 101 | 170 | 160 | — | M14 | 6 * | 6.5 | [Chart](drawings/tr-ta-tb45-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-takeuchi-tb45-double-flange/) |
| Sumitomo | Sumitomo SH100 / SH120-3 | `TR-SH100` | — | 138 | 168 | 186 | 296 | 261 | 89 | 17.8 | 4 | 12 | [Chart](drawings/tr-sh100-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-sumitomo-sh100-sh120a3/) |
| Sumitomo | Sumitomo SH120A3 | `TR-SH120` | — | 138 | 168 | 186 | 334 | 298 | 89 | 18 | 4 | 13 | [Chart](drawings/tr-sh120-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-sumitomo-sh120-3/) |
| Sumitomo | Sumitomo SH200 part no: KRA10360 / KRA1189 | `TR-SH200` | — | 155 | 190 | 224 | 358 | 320 | 110 | 19.5 | 4 | — | [Chart](drawings/tr-sh200-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-sumitomo-sh200-part-no-kra10360-kra1189/) |
| Volvo | Volvo EC18 single flange / Terex TC19 digger | `TR-EC18` | Single | 80 | 98 | 81 | 141 | 131 | — | M10 | 2 | 3.5 | [Chart](drawings/tr-ec18-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-volvo-ec18-single-flange-terex-tc19-digger/) |
| Volvo | Volvo EC210/EC240 Double flange | `TR-EC210DF` | Double | 150 | 186 | 224 | 356 | 320 | 110 | 19 | 4 | 25 | [Chart](drawings/tr-ec210df-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-volvo-ec210-df/) |
| Volvo | Volvo EC250 Double flange 37KG | `TR-EC250` | Double | 150 | 185 | 220 | 358 | 320 | 110 | 20 | 4 | 37 | [Chart](drawings/tr-ec250-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-volvo-ec250-double-flange-33kg/) |
| IHI | IHI 18J/15J | `TR-IHI-18J` | Single | 88 | 116 | 88 | 125 | 125 | — | M12 | 2 | 3.5 | [Chart](drawings/tr-ihi-18j-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-ihi-18j/) |
| IHI | IHI 30NX | `TR-IHI-30NX` | — | 90 | 113 | 114 | 170 | 170 | — | M16 | 2 | 4.5 | [Chart](drawings/tr-ihi-30nx-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-ihi-30nx/) |
| IHI | IHI 35NX | `TR-IHI-35NX` | Single | 85 | 104 | 117 | 168 | 168 | — | 14 | 2 | 5.5 | [Chart](drawings/tr-ihi-35nx-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-single-flange-for-ihi-35nx/) |
| Doosan | Doosan DH55/ DH50/ DH60 double flange | `TR-DH55DF` | Double | 108 | 130 | 136 | 250 | 218 | 80 | 14 | 4 | 6.5 | — · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-doosan-dh55-dh50-dh60-double-flange110130108-80-220m12/) |
| Doosan | Doosan DH80 DH85 | `TR-DH80-a` | — | 126 | 150 | 143 | 263 | 229 | 89 | 16 | 4 | 7 | [Chart](drawings/tr-dh80-a-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-doosan-dh80-dh85128152108-90-23016/) |
| Hyundai | Hyundai R35Z | `TR-HY-R35Z` | — | 105 | 130 | 110 | 190 | 180 | — | 16 | 2 | 4.5 | [Chart](drawings/tr-hy-r35z-chart.jpg) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-hyundai-r35z-single-flange/) |
| Other | Sunward SWE50-7/SWE40UB | `TR-SWE50-7` | — | 95 | 115 | 120 | 155 | 155 | — | 14 | 2 | 6.5 | [Chart](drawings/tr-swe50-7-chart.png) · [Buy](https://diggerpartsdirect.co.nz/product/track-roller-for-sunward-swe50-7/) |
<!-- FITMENT-TABLE:END -->

`—` = not published by the source · `?` = unknown in the source · `6 *` = source marks six holes
with an asterisk, meaning not confirmed.


## Files

| File | Contents |
|---|---|
| `track-roller-fitment.csv` | 74 sizes — machine, SKU, flange type, all dimensions, drawing path, shop link |
| `drawings/*-chart.jpg` | The manufacturer's specification drawing per size, named after the SKU (e.g. `tr-pc100-3-chart.jpg`) |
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
