# Architecture & Decision Logic

ShortSnap is built as a self-contained single-file web application (`index.html`) using semantic HTML, CSS variables/HUD grid layout, and vanilla JavaScript.

## Core Data Model
- **Item Streams (`ITEMS`):** Plastic (`Bottle / Jar`), Textile (`Garment / Rag`), Fiber (`Box / Carton`), E-Waste (`Cable / Gear`), and Organic (`Food / Scraps`), each with baseline mass (`kg`) and estimated CO2 impact (`kg`).
- **Condition States (`CONDS`):**
  - `[CLEAN] Usable` (`95/100` Circular Index)
  - `[WORN] Damaged` (`75/100` Circular Index)
  - `[MIXED] Dirty / Oily` (`55/100` Circular Index)
- **Decision Matrix (`RULES`):** Maps each `(item, condition)` pair to a primary action (`REUSE FIRST`, `DONATE OR SWAP`, `E-WASTE DROP-OFF`, `COMPOST ORGANIC SCRAPS`, etc.), an **Optimal Route** explanation, a **Mis-Sort Risk** warning, and concise action steps.

## Telemetry & State
- **Execution Log:** Records sorted items in reverse chronological order and increments `Sorted Units`, `Waste Diverted`, and `CO2 Prevented`.
- **Bilingual Engine (`HI / EN`):** Switches interface labels, descriptions, recommendations, and warnings between English and Hindi without page reload.
