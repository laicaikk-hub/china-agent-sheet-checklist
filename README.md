# China Shopping Agent & Public Sheet Checklist

A clean, open-source English reference for international shoppers ordering from Chinese domestic marketplaces (Taobao, 1688, Weidian) through a shopping agent. Covers how to read public listing sheets safely, how to separate listing photos from warehouse QC photos, and how to calculate volumetric parcel weight before shipping internationally.

> **Live Web Reference:** Browse a structured public listing sheet and row-reading documentation at [Kako Sheet](https://kako-sheet.com/).

---

## Why This Repo Exists

Most public shopping spreadsheets are hosted in huge, slow Google Sheets with broken links, outdated CNY prices, and no explanation of domestic vs. international costs. This repository provides a lightweight, vendor-neutral checklist so first-time buyers avoid the three most common mistakes:

1. Treating a catalog thumbnail as a warehouse Quality Control (QC) photo.
2. Ignoring centimeter size charts and domestic return windows (5–7 days).
3. Underestimating **volumetric weight** (`L × W × H ÷ 6000`) when shipping bulky cartons.

---

## Quick Reading Guides

| Topic | What You Should Verify | Reference Page |
| :--- | :--- | :--- |
| **Reading a Sheet Row** | Item title, garment type, CNY reference price, and cleared listing status | [How to Read a Kakobuy Spreadsheet Row](https://kako-sheet.com/how-to-read.html) |
| **Pre-Paste Link Check** | Confirming live seller stock, variant options, and domestic freight before paying | [Before You Paste a Link](https://kako-sheet.com/before-you-paste.html) |
| **Catalog vs. Warehouse Photos** | Why seller/card images cannot replace actual warehouse inspection photos | [Spreadsheet Photos Are Not QC Photos](https://kako-sheet.com/shop-photo-or-qc.html) |
| **Category Organization** | Scanning cleared folders (jackets, hoodies, pants, bags, accessories) cleanly | [Public Listing Sheet Folders](https://kako-sheet.com/folders.html) |

---

## Volumetric Weight Formula (Quick Reference)

International carriers charge whichever is higher between **actual scale weight** and **volumetric weight**:

```text
Volumetric Weight (kg) = (Length cm × Width cm × Height cm) ÷ Carrier Divisor
```

* Express couriers (DHL / FedEx / UPS): typically `/5000`
* Standard Air / Tax-Free lines: typically `/6000`
* Economy volumetric lines: typically `/7000` or `/8000`

**Rule of thumb:** If volumetric weight exceeds actual weight by more than 15%, request **rehearsal packaging** and remove unnecessary retail shoeboxes or vacuum-seal soft outerwear before paying the final shipping invoice.

---

## Full Pre-Order & Warehouse QC Checklist

See [`qc-and-shipping-checklist.md`](./qc-and-shipping-checklist.md) for the printable 12-point inspection checklist covering apparel measurements, footwear insoles, hardware checks, and parcel consolidation timing.

---

## License

MIT — free to fork, share, and adapt for personal cross-border shopping workflows.
