
# Final Bioinformatics Report
## Breast Cancer Gene Expression Data Analysis

**Internship:** SWYNEX Technologies  
**Task:** Task 4 – Final Bioinformatics Report  
**Dataset:** GSE2034 – Breast Cancer Relapse-Free Survival  
**Organism:** Homo sapiens

---

## 1. Research Question

Can gene expression data from breast cancer patients be explored and visualized to understand patterns in gene expression and investigate the dataset's relevance to distant metastasis?

## 2. Introduction

Bioinformatics combines biology, computer science, and data analysis to understand biological information.

Gene expression analysis helps researchers study how genes behave under different biological conditions. In breast cancer research, gene expression data can provide insights into patterns associated with disease progression and metastasis.

This project uses the GSE2034 dataset obtained from the NCBI Gene Expression Omnibus (GEO). The project focuses on data inspection, cleaning, basic statistical analysis, and visualization using Python.

## 3. Objectives

- To obtain and understand a biological gene expression dataset.
- To inspect the dataset structure and quality.
- To identify missing values and duplicate records.
- To perform basic data cleaning using Python.
- To calculate descriptive statistics.
- To visualize gene expression distributions.
- To interpret the results and understand the limitations of exploratory analysis.

## 4. Dataset Description

The dataset used in this project is GSE2034, titled Breast Cancer Relapse-Free Survival.

**Dataset details:**

- Source: NCBI Gene Expression Omnibus (GEO)
- GEO Accession: GSE2034
- Organism: Homo sapiens
- Platform: Affymetrix Human Genome U133A
- Number of samples: 286
- Number of probes: 22,283
- Samples without distant relapse: 180
- Samples with distant metastasis: 106

The dataset contains gene expression measurements from breast cancer samples.

## 5. Tools and Technologies

The following tools and libraries were used:

- Python – Programming and data analysis.
- Pandas – Data manipulation and cleaning.
- NumPy – Numerical operations.
- Matplotlib – Data visualization.
- Jupyter Notebook – Interactive coding and analysis.
- NCBI GEO – Biological dataset source.

## 6. Methodology

The project was completed through the following stages.

### 6.1 Dataset Loading

The GSE2034 gene expression dataset was loaded into Python using Pandas.

The original dataset contained 22,283 rows and 287 columns, including one probe identification column and 286 sample columns.

### 6.2 Data Inspection

The dataset was examined to understand its structure, dimensions, and data types.

The following checks were performed:

- Dataset dimensions.
- Column information.
- Missing values.
- Duplicate rows.
- Numerical data types.

### 6.3 Data Cleaning

The following preprocessing steps were performed:

1. A copy of the original dataframe was created.
2. The ID_REF probe identification column was separated from the numerical expression data.
3. The remaining sample columns were converted into numerical data types.
4. Missing values were checked.
5. Duplicate rows were checked.
6. The cleaned dataset was saved as `GSE2034_Cleaned.csv`.

No duplicate rows or missing values were detected in the inspected data. Therefore, no rows needed to be removed.

The resulting numerical expression matrix contained 22,283 rows and 286 sample columns.

### 6.4 Statistical Analysis

Basic descriptive statistics were calculated to understand the distribution of gene expression values.

The overall statistics included:

| Statistic | Value |
|---|---:|
| Mean | 964.58 |
| Median | 239.10 |
| Standard Deviation | 3317.33 |
| Minimum | 0.10 |
| Maximum | 157291.80 |

The mean being considerably higher than the median indicates a right-skewed distribution with some very high expression values.

### 6.5 Data Visualization

Three visualizations were generated using Matplotlib.

**A. Histogram**

The histogram was used to examine the distribution of gene expression values.

Observation: The distribution showed right-skewness with a long tail, indicating that some expression values were considerably higher than others.

![Gene Expression Histogram](SWYNEX_Histogram.png)

**B. Boxplot**

A boxplot was generated using the first ten numerical samples on a logarithmic scale.

Observation: The samples showed relatively similar medians but differences in interquartile ranges. Several high-value outliers were also observed.

These outliers were retained during the exploratory analysis.

![Gene Expression Boxplot](SWYNEX_Boxplot.png)

**C. Bar Chart**

A bar chart was generated to compare the mean expression values of the first ten samples.

Observation: GSM36780 showed the highest mean expression, while GSM36785 showed the lowest mean expression among the ten samples examined.

These differences describe sample-level expression summaries and do not establish individual gene associations with metastasis.

![Mean Expression Bar Chart](SWYNEX_BarChart.png)

## 7. Results and Discussion

The exploratory analysis provided the following findings:

- The dataset contained 286 samples and 22,283 gene expression probes.
- No missing values were detected in the numerical expression matrix.
- No duplicate rows were detected.
- The mean expression value was higher than the median, suggesting a right-skewed distribution.
- The boxplot revealed variation in expression distributions and several high-value outliers.
- The bar chart showed differences in average expression across the first ten samples.

The visualizations helped understand the overall structure and variability of the gene expression dataset.

However, these results represent exploratory data analysis rather than a complete statistical or predictive investigation of breast cancer metastasis.

## 8. Limitations

The project has several limitations:

1. The analysis was limited to basic data cleaning, descriptive statistics, and visualization.
2. Only the first ten samples were included in the sample-level boxplot and bar chart.
3. The analysis did not perform differential gene expression testing.
4. No machine learning model was developed.
5. Statistical significance of gene expression differences was not established.
6. The analysis does not demonstrate that specific genes cause or predict distant metastasis.
7. Further biological validation and statistical investigation would be required to establish meaningful gene-disease associations.

## 9. Conclusion

This project provided practical experience in applying Python-based data analysis techniques to a real-world biological dataset.

The GSE2034 breast cancer gene expression dataset was inspected, cleaned, and explored using Pandas, NumPy, and Matplotlib.

The analysis helped identify the dataset's structure, evaluate data quality, calculate descriptive statistics, and visualize gene expression distributions.

Through this project, I gained experience in biological data handling, preprocessing, exploratory data analysis, and scientific interpretation.

The project also demonstrated how computational tools can support the exploration of biological datasets and provide a foundation for more advanced bioinformatics research.

## 10. References

1. NCBI Gene Expression Omnibus (GEO). GSE2034 – Breast Cancer Relapse-Free Survival.  
   https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE2034

2. Python Documentation.  
   https://docs.python.org/3/

3. Pandas Documentation.  
   https://pandas.pydata.org/docs/

4. NumPy Documentation.  
   https://numpy.org/doc/

5. Matplotlib Documentation.  
   https://matplotlib.org/stable/

**Note:** NCBI GEO was the dataset source used in the previous tasks. The remaining links are official documentation references for the tools used.
---

**Project completed as part of the SWYNEX Technologies internship.**
