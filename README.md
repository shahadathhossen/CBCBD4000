# CBCBD4000: Hematology Dataset

**CBCBD4000** is a hematology dataset comprising 4,000 anonymized complete blood count (CBC) reports collected from diagnostic hospitals in Noakhali, Bangladesh, between November 2024 and April 2026.

The CBC reports were generated using **Mindray BC-5000** and **Maccura F580** hematology analyzers. The dataset is intended for machine learning-based hematological disorder detection, classification, and severity prediction.

## Dataset Overview

| Attribute | Description |
|---|---|
| Dataset Name | CBCBD4000 |
| Total Records | 4,000 |
| Data Type | Anonymized CBC reports |
| Collection Location | Noakhali, Bangladesh |
| Collection Period | November 2024 – April 2026 |
| Hematology Analyzers | Mindray BC-5000 and Maccura F580 |
| Age Range | 15–100 years |
| Age Grouping | 17 non-overlapping groups |
| Data Format | CSV |

## Features

The dataset contains 11 input features:

| Feature | Description |
|---|---|
| Age_Group | Age categorized into 5-year intervals, with the final group covering 95–100 |
| Gender | Patient gender |
| Hb | Hemoglobin |
| WBC | White Blood Cell count |
| PLATELETS | Platelet count |
| RBC | Red Blood Cell count |
| HCT | Hematocrit |
| MCV | Mean Corpuscular Volume |
| MCH | Mean Corpuscular Hemoglobin |
| MCHC | Mean Corpuscular Hemoglobin Concentration |
| RDW | Red Cell Distribution Width |

## Target Variables

The dataset includes four target variables for machine learning-based prediction:

| Target | Description |
|---|---|
| Anemia_Type | Classification of anemia types |
| Severity | Anemia severity classification |
| Platelet_Disorder | Platelet disorder classification |
| Coexistence | Coexisting hematological conditions |

## Age Groups

Age is categorized into 17 non-overlapping groups:

15–19, 20–24, 25–29, 30–34, 35–39, 40–44, 45–49, 50–54, 55–59, 60–64, 65–69, 70–74, 75–79, 80–84, 85–89, 90–94, and 95–100.

## Potential Applications

- Machine learning-based anemia classification.
- Anemia severity prediction.
- Platelet disorder detection.
- Coexisting hematological disorder prediction.
- Explainable artificial intelligence (XAI) for hematological diagnosis.
- Development of AI-assisted clinical decision-support systems.

## File Format

The dataset is provided in CSV format and can be loaded using Python and Pandas.

```python
import pandas as pd

df = pd.read_csv("CBCBD4000.csv")

print(df.head())
print(df.info())
```

## Intended Use

CBCBD4000 is intended for academic research and the development and evaluation of machine learning and explainable AI approaches for hematological disorder prediction using routine CBC parameters.

**Note:** The dataset contains anonymized patient records. Machine learning predictions developed using this dataset should be considered research outputs and not substitutes for professional medical diagnosis.
