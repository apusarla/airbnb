
# 🏠 Airbnb Edinburgh — Data Science & Exploratory Data Analysis

> Exploring accommodation pricing, neighbourhood trends and listing availability in Edinburgh through data science and statistical analysis.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Data Science](https://img.shields.io/badge/Data_Science-7C3AED?style=for-the-badge)
![CRISP-DM](https://img.shields.io/badge/Methodology-CRISP_DM-0D9488?style=for-the-badge)
![Udacity](https://img.shields.io/badge/Udacity-Data_Science-02B3E4?style=for-the-badge&logo=udacity&logoColor=white)
![Status](https://img.shields.io/badge/Status-Educational_Research-0369A1?style=for-the-badge)

---

## 📖 Project Overview

This data science project explores Airbnb accommodation
listings in Edinburgh, Scotland, using historical listing,
calendar and review datasets.

The project was completed as part of the **Udacity Data
Science Nanodegree** and follows the Cross-Industry
Standard Process for Data Mining (CRISP-DM) methodology.

The analysis focuses on understanding accommodation
pricing patterns, seasonal trends, neighbourhood-level
differences and listing availability.

The project demonstrates the application of data science
to real-world accommodation and tourism-related questions.

### 📝 Published Article

The findings were also published in a Medium data science
article:

[![Medium](https://img.shields.io/badge/Medium-Read_My_Article-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@a.pusarla/find-cheapest-accommodation-in-edinburgh-via-airbnb-418d085e4794)

**Find Cheapest Accommodation in Edinburgh via Airbnb**

---

## 🎯 Business Questions

The project investigates three principal questions.

<table>
  <tr>
    <td align="center">
      <h3>📅 Seasonal Pricing</h3>
      <p>How do accommodation prices vary throughout the calendar year?</p>
    </td>
    <td align="center">
      <h3>📍 Neighbourhood Analysis</h3>
      <p>Which Edinburgh neighbourhoods have comparatively lower listed nightly prices?</p>
    </td>
    <td align="center">
      <h3>🏠 Listing Availability</h3>
      <p>What does historical calendar data reveal about accommodation availability?</p>
    </td>
  </tr>
</table>

---

## 🚀 Key Data Science Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Exploratory Data Analysis</h3>
      <ul>
        <li>Historical accommodation data exploration</li>
        <li>Pricing distribution analysis</li>
        <li>Seasonal trend identification</li>
        <li>Comparative neighbourhood analysis</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Data Preparation</h3>
      <ul>
        <li>CSV dataset ingestion</li>
        <li>Data cleaning and transformation</li>
        <li>Tabular data manipulation</li>
        <li>Preparation of analytical datasets</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📈 Data Visualisation</h3>
      <ul>
        <li>Accommodation pricing trends</li>
        <li>Neighbourhood comparisons</li>
        <li>Calendar availability analysis</li>
        <li>Statistical visualisation</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>💡 Business Insights</h3>
      <ul>
        <li>Comparatively affordable travel periods</li>
        <li>Lower-priced neighbourhood identification</li>
        <li>Accommodation market exploration</li>
        <li>Communication of analytical findings</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏗️ Data Science Methodology — CRISP-DM

The project follows the Cross-Industry Standard Process
for Data Mining, a structured methodology for conducting
data science and analytical projects.

```mermaid
flowchart TD
    A[Business Understanding]
    A --> B[Data Understanding]
    B --> C[Data Preparation]
    C --> D[Modelling and Analysis]
    D --> E[Evaluation]
    E --> F[Communication of Findings]
    E -. Iterative Refinement .-> C
    F --> G[Published Data Science Article]
```

| Phase | Project Application |
|---|---|
| Business Understanding | Define accommodation pricing and availability questions |
| Data Understanding | Explore Airbnb listing, calendar and review datasets |
| Data Preparation | Prepare datasets for meaningful analysis |
| Modelling and Analysis | Investigate pricing, neighbourhoods and availability |
| Evaluation | Interpret findings and assess analytical limitations |
| Communication | Present insights through a notebook and published article |

The workflow is adapted to the exploratory nature of
this project rather than a production model deployment.

---

## 🛠️ Technology Stack

| Engineering Domain | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas |
| Statistical Visualisation | Seaborn |
| Data Visualisation | Matplotlib |
| Machine Learning Library | Scikit-learn |
| Interactive Development | Jupyter Notebook |
| Dataset Format | CSV |
| Data Source | Inside Airbnb |
| Analytical Methodology | CRISP-DM |
| Research Domain | Accommodation Pricing and Tourism Analytics |
| Results Communication | Medium |

---

## 📁 Repository Structure

```text
airbnb/
│
├── airbnb-edinburgh.ipynb
└── README.md
```

### Repository Contents

| File | Description |
|---|---|
| [airbnb-edinburgh.ipynb](airbnb-edinburgh.ipynb) | Main data science notebook containing exploration and analysis |
| README.md | Project documentation, methodology and findings |

### Required External Datasets

The notebook expects the following files in the
repository root:

```text
airbnb/
│
├── calendar.csv
├── listings.csv
├── reviews.csv
├── airbnb-edinburgh.ipynb
└── README.md
```

The three CSV datasets are not currently included
in the repository and must be obtained separately.

---

## 🗄️ Dataset Overview

The project uses historical Airbnb data obtained
through Inside Airbnb.

[Inside Airbnb — Get the Data](https://insideairbnb.com/get-the-data/)

| Dataset | Analytical Purpose |
|---|---|
| calendar.csv | Historical calendar prices and listing availability |
| listings.csv | Accommodation listings and neighbourhood information |
| reviews.csv | Listing review information |

### Data Preparation Instructions

1. Visit the Inside Airbnb data portal.
2. Locate an available Edinburgh dataset snapshot.
3. Download the corresponding calendar, listings and review datasets.
4. Extract compressed files where necessary.
5. Rename the files to match the notebook requirements.
6. Place the three CSV files in the repository root.
7. Record the dataset source and snapshot date.

Use datasets from the same snapshot wherever possible.

The original analysis is historical. A more recent
dataset may produce different results.

---

## 🔄 Data Analysis Workflow

```mermaid
flowchart TD
    A[Inside Airbnb Datasets]

    A --> B[Calendar Data]
    A --> C[Listings Data]
    A --> D[Review Data]

    B --> E[Data Preparation]
    C --> E
    D --> E

    E --> F[Exploratory Data Analysis]

    F --> G[Seasonal Pricing Analysis]
    F --> H[Neighbourhood Price Analysis]
    F --> I[Listing Availability Analysis]

    G --> J[Data Visualisation]
    H --> J
    I --> J

    J --> K[Business Insights]
    K --> L[Published Medium Article]
```

The diagram illustrates the conceptual analytical
workflow from dataset ingestion to communication
of findings.

---

## 📊 Key Research Findings

The following findings relate to the historical
dataset snapshot analysed in the notebook.

### 📅 Seasonal Accommodation Pricing

April through July were identified as comparatively
cheaper months for accommodation within the analysed
dataset.

This finding demonstrates how historical calendar
data can be used to explore seasonal pricing patterns.

It should not be interpreted as a guarantee of
current or future accommodation prices.

---

### 📍 Comparatively Lower-Priced Neighbourhoods

The analysis identified several Edinburgh neighbourhoods
with comparatively lower listed nightly prices.

| Neighbourhood |
|---|
| Niddrie |
| Hyvots and Gilmerton |
| Moredun and Craigour |
| Clovenstone and Wester Hailes |
| Gilmerton South and the Murrays |

These neighbourhoods are presented as historical
analytical findings, not as a current ranking or
travel recommendation.

---

### 🏠 Listing Availability

The notebook calculated an average calendar
availability of approximately **28.7%**.

![Availability](https://img.shields.io/badge/Historical_Average_Availability-28.7%25-0D9488?style=for-the-badge)

This represents the average availability measure
calculated from the historical calendar dataset.

> **Important distinction:** Calendar availability
> is not the same as occupancy. Unavailable dates
> may reflect reservations, host-blocked dates or
> other restrictions. The analysis does not establish
> an occupancy rate of 28.7%.

---

## ⚙️ Prerequisites

Before running the notebook, ensure the following
requirements are available.

| Requirement | Purpose |
|---|---|
| Python 3 | Programming environment |
| Jupyter Notebook | Interactive notebook execution |
| Pandas | Data manipulation and analysis |
| Seaborn | Statistical visualisation |
| Matplotlib | Data visualisation |
| Scikit-learn | Machine learning and analytical utilities |

### Environment Compatibility

This is a historical data science project.

Exact Python and dependency versions are not pinned
in a requirements file or dependency lockfile.

Some notebook cells may require compatibility
updates when using newer library versions.

---

## 🚀 Getting Started

### Step 1 — Clone the Repository

```bash
git clone https://github.com/apusarla/airbnb.git
cd airbnb
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 3 — Activate the Virtual Environment

#### Windows PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

#### macOS / Linux

```bash
source .venv/bin/activate
```

### Step 4 — Install Dependencies

```bash
python -m pip install jupyter pandas seaborn matplotlib scikit-learn
```

These are the identified dependencies rather than
a verified, version-pinned environment.

Compatibility testing may be required.

### Step 5 — Prepare the Datasets

Download and extract the Edinburgh datasets from
Inside Airbnb.

Ensure the following files exist in the repository root:

- calendar.csv
- listings.csv
- reviews.csv

### Step 6 — Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 7 — Execute the Analysis

Open:

`airbnb-edinburgh.ipynb`

Review and execute the notebook cells sequentially
to explore the datasets, visualisations and findings.

---

## 📈 Analytical Techniques

| Analytical Area | Application |
|---|---|
| Exploratory Data Analysis | Understand dataset characteristics |
| Descriptive Statistics | Summarise accommodation pricing and availability |
| Temporal Analysis | Investigate monthly and seasonal trends |
| Comparative Analysis | Compare neighbourhood-level listed prices |
| Data Aggregation | Calculate grouped analytical summaries |
| Availability Analysis | Explore historical calendar availability |
| Data Visualisation | Communicate patterns and relationships |
| Business Interpretation | Translate analysis into meaningful insights |

---

## 💡 Business Applications

The analytical approach explored in this project
is relevant to several business and research areas.

- Tourism and hospitality analytics.
- Accommodation pricing research.
- Seasonal market analysis.
- Geographical market segmentation.
- Consumer behaviour research.
- Historical availability analysis.
- Data-driven business intelligence.
- Exploratory real estate market research.

These are potential applications of the methodology,
not claims of commercial deployment.

---

## ⚠️ Limitations & Responsible Interpretation

| Limitation | Consideration |
|---|---|
| Historical Dataset | Findings relate to a specific historical snapshot |
| Data Quality | Missing or inaccurate observations may affect results |
| Seasonal Variability | Pricing patterns can change across different years |
| Availability Measurement | Calendar availability does not establish occupancy |
| Neighbourhood Differences | Listed prices may reflect property characteristics |
| Dependency Compatibility | Historical notebook APIs may require updates |
| Reproducibility | Original snapshot and package versions are not pinned |
| Current Market Conditions | Historical findings do not establish current prices |

This project is intended for educational and
research purposes.

It is not a real-time booking service, property
valuation platform or investment decision tool.

Accommodation prices and availability can change
over time.

---

## 🗺️ Potential Future Enhancements

The following are proposed improvements rather than
currently implemented capabilities.

- Establish a reproducible Python dependency configuration.
- Record dataset snapshot dates and provenance.
- Automate historical dataset ingestion.
- Introduce additional data quality validation.
- Develop interactive analytical dashboards.
- Add geographical pricing visualisations.
- Explore multi-year accommodation pricing trends.
- Investigate property characteristics and pricing relationships.
- Explore predictive accommodation pricing models.
- Evaluate model performance using appropriate validation.
- Develop automated notebook execution workflows.
- Explore data pipeline automation and MLOps practices.

---

## 📝 Published Research & Communication

The findings from this project were communicated
through a published Medium article.

### Find Cheapest Accommodation in Edinburgh via Airbnb

The article presents insights from the data science
analysis, focusing on accommodation affordability,
neighbourhood pricing and historical listing availability.

[![Read Article](https://img.shields.io/badge/Read_on-Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@a.pusarla/find-cheapest-accommodation-in-edinburgh-via-airbnb-418d085e4794)

This project demonstrates both technical analysis
and the communication of findings to a broader audience.

---

## 🎯 Professional Learning Focus

This project demonstrates practical exploration of:

- Data Science
- Python Programming
- Exploratory Data Analysis
- Statistical Analysis
- Data Cleaning and Preparation
- Data Visualisation
- Business Analytics
- Financial and Market Data Exploration
- Research Methodology
- CRISP-DM
- Analytical Storytelling
- Technical Writing and Communication

---

## 📚 References & Credits

### Professional Education

This project was completed as part of the:

[Udacity Data Science Nanodegree](https://www.udacity.com/course/data-scientist-nanodegree--nd025)

The project was inspired by the programme's
Airbnb data-analysis exercises and blog-post assignment.

### Data Source

[Inside Airbnb](https://insideairbnb.com/get-the-data/)

Review the applicable dataset terms and attribution
requirements before redistributing source data.

### Technical Resources

- [Python Documentation](https://docs.python.org/3/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Jupyter Documentation](https://docs.jupyter.org/)

---

## 👨‍💻 Author

**Anand Pusarla**

Senior DevOps, Cloud & Platform Engineer | SRE |
Agentic AI | Generative AI | Data Science

20+ years of enterprise IT and software engineering experience.

### Relevant Professional Development

- Udacity Data Science Nanodegree project
- Executive Programme in Algorithmic Trading (EPAT®)
- Agentic AI Certificate Program — Johns Hopkins University
- RAG & Agentic AI — IBM
- Master of Computer Applications (MCA)

[![GitHub](https://img.shields.io/badge/GitHub-apusarla-181717?style=for-the-badge&logo=github)](https://github.com/apusarla)
[![Medium](https://img.shields.io/badge/Medium-a.pusarla-000000?style=for-the-badge&logo=medium)](https://medium.com/@a.pusarla)

---

<p align="center">
  <b>Data Science • Business Analytics • Data Visualisation</b>
</p>

<p align="center">
  Transforming historical data into meaningful insights.
</p>
