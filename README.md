# U.S. Census Data Analysis

A two-person coursework project for the Data Mining course at the University of Ioannina. We analyzed approximately 1.66 million demographic records to explore how annual income is distributed and how it relates to education, hours worked, and other demographic characteristics.

We used **pandas** as our main library for loading and cleaning data, recoding categorical variables, building contingency tables, and combining datasets. We used **Matplotlib** and **Seaborn** for visualizations and **SciPy** for statistical tests.

The notebook and analysis notes are written in Greek. You can [view the Jupyter notebook](Assignment1B.ipynb) on GitHub or download `Assignment1B.html` and open it in a web browser.

## Project files

| File | Contents and purpose |
|---|---|
| `Assignment1B.ipynb` | The Jupyter Notebook containing the Python code, tables, charts, and interpretation of the results. Open it in JupyterLab to rerun the analysis. |
| `Assignment1B.html` | The HTML export of the notebook. It displays the code, charts, and saved results in a web browser without requiring Jupyter. |
| `Census_Data.csv` | The original dataset, with fields such as age, education, employment, state, and annual income. It is loaded in Step 0 and used throughout the analysis. |
| `Attribute_Values.csv` | A lookup table that maps numeric codes to descriptive labels. It is used in Step 0 to decode variables such as state of residence and marital status. |
| `Census_Data_cleaned.csv` | A cleaned version supplied with the coursework as a reference for Step 0. The notebook performs its own preprocessing using the original CSV and the lookup table. |
| `table-5.xls` | The original FBI Excel file. In Step 6, we use it to extract the 2018 violent crime rate per 100,000 residents for each state. |
| `violent_crime_rate_2018.csv` | A CSV generated in Step 6 containing the violent crime rate for each of the 50 U.S. states. |
| `assignment1.B-gr(1).pdf` | The original assignment brief, including the analysis requirements and submission instructions. |

The CSV files can also be opened as plain text in an editor such as Notepad.

## Analysis steps

0. **Data preparation** — We loaded the input files and converted numeric demographic codes into readable categories.
1. **Income distribution** — We explored annual income using histograms, a log transformation, cumulative frequencies, and a Zipf plot.
2. **Income categories and demographics** — We used contingency tables and chi-square tests to examine whether income categories were associated with race and sex.
3. **Mean income by sex** — We compared mean annual income for men and women on the original and log-transformed scales.
4. **Hours worked and education** — We examined how hours worked and education level related to income in California.
5. **Marital status and place of birth** — We tested whether the distribution of marital status differed by place of birth.
6. **Income and violent crime** — We combined demographic data with FBI statistics to examine the relationship between median income and violent crime rates across U.S. states.

## Our research question in Step 6

**Do states with higher median annual income in the adult sample tend to have lower violent crime rates?**

We located the FBI's 2018 crime statistics, extracted the violent crime rate per 100,000 residents, and matched it with the median annual income calculated from our adult sample for each of the 50 states.

We visualized the relationship with a scatter plot and tested our hypothesis using Spearman's rank correlation. States with higher median annual income in the adult sample tended to have lower violent crime rates (**Spearman's ρ = −0.336, one-sided p = 0.0085**).

## Run locally

The notebook was developed with Python 3.10. Install the dependencies with the following command.

```bash
python -m pip install jupyterlab pandas numpy matplotlib "seaborn>=0.13" scipy "xlrd>=2.0.1"
```

Place `Census_Data.csv`, `Attribute_Values.csv`, and `table-5.xls` in the same folder as `Assignment1B.ipynb`. Open the notebook in JupyterLab and run all cells. Step 6 generates `violent_crime_rate_2018.csv`.

## Data sources

- The demographic records and attribute mappings were provided with the coursework.
- [FBI — Crime in the United States, 2018, Table 5](https://ucr.fbi.gov/crime-in-the-u.s/2018/crime-in-the-u.s.-2018/topic-pages/tables/table-5)
