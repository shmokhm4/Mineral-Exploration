# Phase 3 – Data Preparation

> [!NOTE]
> This is an educational project. All data and results are **synthetic** and do not represent real Maaden exploration data.

📄 **Presentation:** [Phase3_Data-Preparation_Presentation.pdf](Phase3_Data-Preparation_Presentation.pdf)

## Data Cleaning
| Problem | Before | After |
|---------|--------|-------|
| Rows with missing values | 43.2% | Resolved (Train-only mean/median) |
| Invalid values | 3,000 | 0 |
| Category spellings | 79 | 26 |
| Repeated cell IDs | 34,598 | Flagged |

Real extreme values were **kept**, because they may carry the mineralization signal.

## Feature Preparation
`Clean → Transform → Engineer → Normalize → Encode`
- **5 engineered features**, e.g. `Structural_Proximity_Index`, `Alteration_Structure_Interaction`
- **5 categorical variables** turned into 37 numeric features

## Leakage Control
Anything known only **after drilling** (grades, intercept thickness, drill depth) was removed from the model inputs.

## Time-Aware Split
| Train | Validation | Test |
|-------|------------|------|
| 2016–2022 · 689K | 2023 · 149K | 2024 · 162K |

## Final Dataset
**1,000,000 rows × 89 columns**, with **82** used as model inputs. Target: mineralized (1.70%) / not mineralized.
