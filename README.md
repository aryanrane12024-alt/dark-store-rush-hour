# Dark Store Rush Hour: Shelf Layout Optimization

In quick-commerce dark stores, placing fast-moving SKUs closest to the packing counter minimizes walking distance—but concentrates pickers into the same narrow aisles. This time step simulation tests three shelf slotting strategies across 500 daily orders and 4 pickers to find which layout actually minimizes late deliveries with a 10 minute packing target.

---

## Simulation Demo

https://github.com/user-attachments/assets/c099dd5d-374b-48ba-9623-3f88f2eccbdd


The video shows one of the 10 simulated days. The results below are averages.
---

## Shelf Layout Strategies Tested

* **Plan A — By Category (Baseline):** One product category per aisle (200 SKUs across 10 aisles), mirroring a traditional supermarket layout.
* **Plan B — Best Sellers Near Counter:** Slots top-selling items and their frequent co-purchase pairs closest to the packing station `(0, 0)` to minimize travel distance.
* **Plan C — Best Sellers Spread Out:** Places top-selling items at the front entrance of all 10 aisles to distribute picker traffic evenly across the floor.

---

## 10-Day Simulation Results (Average per Shift)

All shelf plans learn SKU demand from 3,000 historical orders (`history`) and are evaluated on 500 unseen orders (`today`) across 10 simulated shifts.

| Metric                       | Plan A: By Category | Plan B: Near Counter | Plan C: Spread Out |
|------------------------------|---------------------|----------------------|--------------------|
| **Late Orders (out of 500)** | 223.0               | 62.4                 | **48.5**           |
| **Crowded Aisle Minutes**    | 169.2               | 199.4                | **101.1**          |
| **Average Minutes to Pack**  | 11.6                | 5.0                  | **4.4**            |
| **Distance Walked (km)**     | 47.5                | **34.5**             | 36.2               |
| **Picker Working Cost (₹)**  | 2,756.1             | 2,353.2              | **2,310.4**        |

### Key Takeaway
**Shortest walking distance does not equal the fastest store.** Plan B reduces total walking to **34.5 km**, but causes **199.4 minutes** of aisle congestion as pickers bottleneck near the counter. Spreading best sellers across all 10 aisle fronts (**Plan C**) cuts aisle crowding nearly in half (**101.1 min**) and reduces late orders by **22.3% vs. Plan B** and **78.3% vs. Plan A**.

---

## Power BI Executive Dashboard

<img width="1542" height="866" alt="dashboard_preview" src="https://github.com/user-attachments/assets/5c9eb601-5acd-43b9-84ac-ac296c51c0b5" />



---

## Model Assumptions & Rules

* **Simulated Store Footprint:** 10 aisles × 20 shelf slots (200 SKUs), 3 m aisle spacing, and a single packing counter at `(0, 0)`.
* **Order & Labor Parameters:** 500 orders arriving over a 9-hour shift (peaking mid-shift), 4 pickers walking at `1.0 m/s`, `8 s` pick time per item, `30 s` packing time per order, and a `10-minute` late-order threshold.
* **Congestion Penalty:** Whenever two or more pickers occupy the same aisle simultaneously, pickers walk and pick at half speed.
* **Scope Simplifications:** Assumes no stockouts, replenishment wave delays, batch multi-order picking, or picker fatigue/breaks.

---

## What I Would Test Next

1. **Multi-Order Batch Picking:** Allowing a picker to collect 2–3 small orders in a single aisle loop.
2. **One-Way Aisle Routing:** Enforcing unidirectional traffic flow in high-velocity aisles to test whether congestion drops without changing shelf slots.
3. **Dynamic Peak Staffing:** Adding a 5th picker strictly during the 2-hour mid-shift rush window to measure SLA recovery vs. labor cost.

---

## Repository Files

* `dark_store_rush_hour.ipynb` — Python time step simulation & animation generator (Google Colab ready)
* `dark_store_rush.mp4` — Side-by-side rush-hour simulation playback
* `results.csv` — Raw 10-day output metrics across all three shelf plans
* `dark_store_dashboard.pbix` — Interactive Power BI Desktop report



