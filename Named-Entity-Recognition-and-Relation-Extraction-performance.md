# Named Entity Recognition
|Entity           | Precision(%) | Recall(%)   | F1(%)             |
|-----------------|-----------|----------|------|
|        Acuteness|   82.69  | 97.73   |89.58 |
|              Age|   92.11|   95.45 |   93.75        |
|          Allergy|  100.00|   93.55 |   96.67        |
|     Allergy_Name|  100.00|   44.44 |   61.54        |
|              And|   66.28|   69.94 |   68.06        |
|        Assertion|   63.25|   65.62 |   64.42        |
|Assertion-Negation|  48.15|   61.90 |   54.17        |
|            Birth|  100.00|  100.00 |  100.00        |
|        Condition|   77.64|   80.06 |   78.83        |
|   Condition_Name|   80.32|   78.32 |   79.31        |
| Contraindication|   83.33|   78.95 |   81.08        |
|   Criteria_Count|  100.00|  100.00 |  100.00        |
|            Death|   25.00|   33.33 |   28.57        |
|             Drug|   75.37|   86.86 |   80.71        |
|        Drug_Name|   77.06|   87.25 |   81.84        |
|        Encounter|   65.85|   62.79 |   64.29        |
|   Encounter_Type|   76.92|   68.97 |   72.73        |
|    Eq_Comparison|   84.93|   85.10 |   85.01        |
|      Eq_Operator|   94.20|   96.30 |   95.24        |
|Eq_Temporal_Period|  90.44|   89.22 |   89.82        |
|Eq_Temporal_Recency| 68.97|   76.92 |   72.73        |
| Eq_Temporal_Unit|   95.71|   97.67 |   96.68        |
|          Eq_Unit|   84.08|   87.66 |   85.83        |
|         Eq_Value|   92.27|   94.92 |   93.57        |
|        Ethnicity|  100.00|   66.67 |   80.00        |
|        Exception|   78.95|   71.43 |   75.00        |
|    Family_Member|   66.67|   28.57 |   40.00        |
|     Immunization|    0.00|    0.00 |    0.00        |
|       Indication|   75.00|  100.00 |   85.71        |
|        Insurance|    0.00|    0.00 |    0.00        |
|         Language|   92.59|   96.15 |   94.34        |
|Life_Stage_And_Gender|93.88|  93.24 |   93.56        |
|         Location|   67.27|   58.73 |   62.71        |
|         Modifier|   68.09|   57.31 |   62.24        |
|         Negation|   76.87|   82.48 |   79.58        |
|      Observation|   68.04|   63.01 |   65.43        |
| Observation_Name|   72.73|   64.23 |   68.22        |
|Observation_Specimen| 66.67|   50.00 |   57.14        |
|               Or|   90.02|   94.84 |   92.36        |
|            Other|   83.93|   97.92 |   90.38        |
|         Polarity|   86.11|   82.67 |   84.35        |
|        Procedure|   69.30|   73.83 |   71.49        |
|   Procedure_Name|   73.80|   68.50 |   71.05        |
|         Provider|   60.00|   18.75 |   28.57        |
|             Risk|   93.10|   96.43 |   94.74        |
|         Severity|   86.02|   91.95 |   88.89        |
|        Stability|   82.76|   67.61 |   74.42        |
|            Study|   67.76|   83.74 |   74.91        |
|Temporal_Connection| 81.75|   78.32 |   80.00        |


# Relation Extraction
|Relation|Precision(%)|Recall(%)|F1(%)|
|---------------------------|----------|----------------|------|
|Acuteness                  |81.4      |100.0           |89.8  |
|Arg1                       |78.6      |93.2            |85.3  |
|Arg2                       |83.5      |95.4            |89.1  |
|Asserted                   |67.7      |86.6            |76.0  |
|Contraindicates            |93.3      |100.0           |96.5  |
|Criteria                   |100.0     |100.0           |100.0 |
|Dose                       |100.0     |100.0           |100.0 |
|Duration                   |40.5      |83.3            |54.5  |
|Eq-Comparison              |83.8      |96.8            |89.8  |
|Except                     |81.2      |81.2            |81.2  |
|From                       |75.0      |92.3            |82.7  |
|Has                        |43.7      |87.5            |58.3  |
|Indication-For             |40.0      |66.6            |50.0  |
|Is-Other                   |82.3      |100.0           |90.3  |
|Location                   |78.2      |100.0           |87.8  |
|Min-Value                  |100.0     |100.0           |100.0 |
|Minimum-Count              |61.9      |68.4            |65.0  |
|Modifies                   |87.9      |95.0            |91.3  |
|Name                       |81.2      |100.0           |89.6  |
|Negates                    |69.1      |94.4            |79.8  |
|Polarity                   |90.0      |96.4            |93.1  |
|Provider                   |36.8      |87.5            |51.8  |
|Refers-To                  |27.2      |60.0            |37.5  |
|Risk-For                   |100.0     |100.0           |100.0 |
|Severity                   |88.6      |95.9            |92.1  |
|Stability                  |75.0      |84.3            |79.4  |
|Stage                      |100.0     |73.3            |84.6  |
|Study-Of                   |61.1      |78.5            |68.7  |
|Temporal-Unit              |100.0     |100.0           |100.0 |
|Temporality                |79.5      |92.8            |85.7  |
|Type                       |100.0     |66.6            |80.0  |
|Abbrev-Of                  |82.9      |82.9            |82.9  |
|Caused-By                  |50.7      |86.4            |64.0  |
|Equivalent-To              |42.6      |68.6            |52.6  |
|Example-Of                 |83.3      |93.5            |88.1  |
|Found-By                   |48.8      |84.6            |61.9  |
|If-Then                    |47.6      |74.0            |57.9  |
|Treatment-For              |52.1      |78.2            |62.6  |
|Using                      |51.7      |93.5            |66.6  |
