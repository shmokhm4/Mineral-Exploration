# AI Mineral Exploration: Gold/Copper Ranking

An educational machine learning project that ranks exploration cells across the Arabian Shield by their gold and copper potential, to help answer one question: **where should Maaden drill first?**

> [!IMPORTANT]
> **This project is in progress.** Results are preliminary and may change.

> [!NOTE]
> All data and results are **synthetic**. They do not represent real Maaden exploration data.

## About the program

We built this project as trainees in the AI Diploma at the [Energy & Water Academy (EWA)](https://ewa.edu.sa/aboutus/), sponsored by Maaden.

EWA is a non-profit training academy in Rabigh, Saudi Arabia. It runs the Diploma in Data Science and AI [in collaboration with DataVolt and Innovatics](https://www.arabnews.com/node/2618063/saudi-arabia). The program combines classroom learning with hands-on projects, and this repository follows one of them from the business problem through to deep learning.

## Status

| Phase | Status |
|---|---|
| 1. Business understanding | Done |
| 2. Data understanding | Done |
| 3. Data preparation | Done |
| 4. Machine learning | Done |
| 5. Deep learning | In progress |
| Final evaluation and deployment | Planned |

## The problem

Only 1.7% of the cells in the dataset are mineralized, and only 0.42% are worth mining. The models rank every cell so that geologists can review a short list first. They support the drilling decision; they do not make it.

The project uses two targets, and the results below keep them separate:

| Target | Meaning | Positives in the 2024 test set |
|---|---|---|
| **Mineralized** | A mineralized intercept was recorded | 2,710 of 161,655 (1.7%) |
| **Economic** | The cell is worth mining | 645 of 161,655 (0.4%) |

## Results so far

All figures are for the 2024 test set, which was not used for training.

### Classification

The goal was to find at least 80% of the positives while cutting the search area by at least 65%. All four models met it.

| Target | Model | Positives found | Cells to review | PR-AUC |
|---|---|---|---|---|
| Economic | XGBoost | **535 of 645 (82.9%)** | 904 (0.56%) | 0.789 |
| Economic | MLP ensemble | 526 of 645 (81.6%) | **856 (0.53%)** | **0.806** |
| Mineralized | XGBoost | **80.9%** | **22,686 (14.0%)** | **0.465** |
| Mineralized | Tabular ResNet | 80.2% | 23,594 (14.6%) | 0.458 |

For economic targets, the estimated drilling cost per target found falls from SAR 83.6M to SAR 0.89M with XGBoost and SAR 0.85M with the MLP ensemble.

### Other approaches

| Approach | Question | Result |
|---|---|---|
| Anomaly detection | Where does the ground look unusual? | Reviewing the top 35% of records, a tuned variational autoencoder found 88.1% of mineralized records. Ranking by sulphur alone found 85.5%. |
| Association rules | Which signs appear together? | Ten Apriori rules flag 6.7% of cells, with a 9.6% hit rate against 1.7% on average. Sulphur alone reaches 13.2% at the same coverage, so the rules are better for explaining than for ranking. |
| Regression | How fractured is the ground? | R² of 0.89 with XGBoost and 0.94 with an MLP, but probably due to leakage (see below). |

## Limitations

- **The rankings depend heavily on sulphur (`S_Pct`).** It has not been confirmed that sulphur is measured before drilling. If it is not, the main results are inflated.
- **The regression result probably reflects leakage.** The deep learning model relies almost entirely on structural domain and lineament density, which likely come from the same fault map as the target. Without them, R² is estimated to fall to about 0.
- **The results have not been tested on real data.** Performance and cost savings on synthetic data may not carry over to the field.

## Data

- 1,000,000 grid-cell records from 36 campaigns (2016–2024) across 5 mineral belts
- 82 model inputs covering geochemistry, geology, structure, geophysics and location
- Fields known only after drilling, such as grades and drill depth, are excluded
- Split by year, so models are always tested on later campaigns:

| Train | Validation | Test |
|---|---|---|
| 2016–2022 (689,485) | 2023 (148,860) | 2024 (161,655) |

## Repository structure

The project follows CRISP-DM.

| Phase | Contents |
|---|---|
| [1. Business understanding](01-business-understanding/) | Problem, objectives and success measures |
| [2. Data understanding](02-data-understanding/) | Data quality and exploratory analysis |
| [3. Data preparation](03-data-preparation/) | Cleaning, feature engineering, leakage control and data split |
| [4. Machine learning](04-machine-learning/) | Classification, regression, anomaly detection and association rules |
| [5. Deep learning](05-deep-learning/) | Notebooks and reports |

## Team

**Maaden Team 1:** Sarah Alwithinani (DS Lead), Rawan Alkhaldi, Hytham Almarie, Shumukh Alotaibi, Sarah Alshaikh, Najlaa Gari, Ibrahim Asiri, Nada Alharbi, Majd Albuqami, Abdulrahman Alkhaldi
