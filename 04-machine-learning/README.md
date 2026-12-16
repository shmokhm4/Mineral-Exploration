# Phase 4 – Machine Learning Solutions

> [!NOTE]
> This is an educational project. All data and results are **synthetic** and do not represent real Maaden exploration data.

📄 **Presentation:** [Phase4_AI-Solution-ML_Presentation.pdf](Phase4_AI-Solution-ML_Presentation.pdf)

## 4 ML Solutions, Each Answers a Different Question
| Solution | Question | ML Champion | Result |
|----------|----------|-------------|--------|
| Classification | Is this a mineralized area? | XGBoost (PR-AUC 0.787) | Found **535 of 645** mineralized areas (**83%**) by picking under 1% of the map |
| Regression | How cracked is the ground here? | XGBoost | Explains **89%** of fault density |
| Anomaly Detection | Where does the ground look different? | PCA Reconstruction | **27.6%** of its shortlist was mineralized, vs 1.7% at random |
| Association Rules | What signs point to gold/copper? | Apriori | Very high sulphur + very low copper → **13.1%** mineralized, vs 1.7% normally |

## Highlights
- **Classification goal met:** 83% detected (goal ≥ 80%)
- **Sulphur** is the feature that moves the ranking most
- **99% less drilling cost** per mineralized area found: SAR 891K with ML vs SAR 83.6M today

## Limitations
- **Anomaly detection** found almost the same share as sulphur alone (33.0% vs 32.4%), so it isn't a clear win, and unusual ground isn't always mineralized
- **Regression** depends heavily on ground type (93% of the answer); it is weakest in crushed rock

## Value for Maaden
Efficient gold/copper identification = **fewer cells drilled + less money spent**