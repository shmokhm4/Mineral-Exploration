# Phase 4 – AI Solution (Modeling)

> [!NOTE]
> This is an educational project. All data and results are **synthetic** and do not represent real Maaden exploration data.

📄 **Presentation:** [Phase4_AI-Solution-ML_Presentation.pdf](Phase4_AI-Solution-ML_Presentation.pdf)

## 4 AI Solutions, Each Answers a Different Question
| Solution | Question | Champion | Result |
|----------|----------|----------|--------|
| Classification | Is this a mineralized area? | XGBoost | Found **535 of 645** mineralized areas (**83%**) by picking under 1% of the map |
| Regression | How cracked is the ground here? | XGBoost | Explains **89%** of fault density |
| Anomaly Detection | Where does the ground look different? | PCA Reconstruction | **27.6%** of its shortlist was mineralized, vs 1.7% at random |
| Association Rules | What signs point to gold/copper? | Apriori | Very high sulphur + very low copper → **13.1%** mineralized, vs 1.7% normally |

## Highlights
- **Classification goal met:** 83% detected (goal ≥ 80%)
- **Sulphur** is the feature that moves the ranking most
- **99% less drilling cost** per mineralized area found: SAR 891K with AI vs SAR 83.6M today

## Value for Maaden
Efficient gold/copper identification = **fewer cells drilled + less money spent**
