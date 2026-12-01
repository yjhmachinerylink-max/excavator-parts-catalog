# Excavator Parts Data

Open reference data for excavator (digger) parts — dimensions, fitment and interchange info.

Everything is plain CSV and Markdown, so it opens in Excel, reads well on GitHub, and can be
loaded by a script without custom tooling.

The repository is built one module at a time. Each module is added only after its source
document has been confirmed — no guessed data.

## Modules

| Folder | Contents | Rows | Status |
|---|---|---|---|
| [`pin-setting/`](pin-setting/) | Pin-on bucket mounting dimensions: pin diameters, pin centres, ear openings, bucket widths | 1,655 | Complete (2026-12-02) |
| [`track-roller/`](track-roller/) | Track roller (bottom roller) fitment and dimensions, single/double flange, with a dimension drawing and a shop link for every size | 74 | Complete (2026-12-02) |

Planned: bucket capacity and weight, bucket teeth and adapters, bushing and seal kits,
hydraulic hose and fittings.

## Sources

| Source | Description | Revision date |
|---|---|---|
| `EXCAVATOR Pin-on Bucket Mounting Dimensions & Diagram.pdf` | Worldwide pin-on bucket mounting table, 33 pages, 55 manufacturers | 2016-03-16 |
| Shop bucket workbook (2026-11-12) | The company's own list of commonly quoted machines: pin diameter, pin centres, ear opening | 2026-11-12 |
| Track roller buying guide (shop page) | Fitment and dimension chart for 74 track roller sizes, plus one product photo per SKU | 2026-12-02 |

The two sources overlap. Where they do, both values are kept and the differences are listed in
[`pin-setting/cross-check.md`](pin-setting/cross-check.md). Nothing was silently discarded:
values measured and confirmed by the owner are marked as such, and superseded figures stay in
the data with an explicit tag.

## Contact and corrections

Maintained by **YJH Machinery Link Ltd** (trading as Digger Parts Direct), New Zealand.

- Email: **YjhmachineryLink@gmail.com**
- Website: **https://diggerpartsdirect.co.nz**

Email is the fastest way to reach us. If a dimension is wrong, or you have data for a machine
that is missing here, send the make, model and the values you measured — corrections get folded
into the next revision and the old figure is kept with a note so the change stays traceable.

## Conventions

- **All dimensions in millimetres (mm).** Inch values from the original PDF are kept in the
  matching `_in` columns so the source stays traceable.
- Column names are English; every field is defined in the module README.
- A missing value is an empty cell. Nothing is filled with 0 and nothing is interpolated.
- When one machine has several rows (different generation or different linkage), the rows are
  kept separate rather than merged.
- Manufacturer and model names keep their original spelling, including typos in the source
  table, so records can be matched back to the original document.

## Disclaimer

The data comes from a third-party public table and from internal records. It is a **reference
only**. Pin and bushing fitment is safety-relevant: measure the actual machine (pin diameter,
pin centres, ear opening and ear plate thickness) before ordering or machining anything.
No liability is accepted for loss arising from direct use of this data.
