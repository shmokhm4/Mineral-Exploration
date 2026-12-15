# Phase 2 – Data Understanding & Visualization

> [!NOTE]
> This is an educational project. All data and results are **synthetic** and do not represent real Maaden exploration data.

📄 **Presentation:** [Phase2_Data-Understanding_Presentation.pdf](Phase2_Data-Understanding_Presentation.pdf)

## The Data
- **1,000,000** grid-cell records from **36** campaigns (2016–2024) across **5** mineral belts
- Mineralization is rare: **17 in 1,000** cells (1.7%), steady every year

## Data Health (Before Cleaning)
| Issue | Count | Action |
|-------|-------|--------|
| Rows with missing values | 43% | Filled, not deleted |
| Impossible values | 3,000 | Removed |
| Spelling mismatches | 73,028 | Fixed |
| Leakage fields (known only after drilling) | 6 | Excluded |

## Key Findings
- **Geochemistry** is the strongest signal, about 3× the next data theme
- **Closer to a fault = more mineralization:** 2.6% hit rate near faults vs 0.9% far away
- Strong alteration within 250 m of a fault: **4.2%** hit rate
- **94.6%** of strong anomalies alone did not lead to a hit, so never drill on the anomaly alone
