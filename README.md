# Airbnb Data Wrangling Project
### *Task 1 for ApexPlanet Data Analytics Internship*

## Objective
Perform data cleaning and preparation on Airbnb listings dataset to make it analysis-ready.

## Dataset
Airbnb Listings dataset (Maven Analytics)

## Steps Performed
- Data exploration
- Handling missing values
- Removing duplicates
- Cleaning price column
- Date conversion
- Feature engineering
- Outlier removal

## Tools Used
- Python
- Pandas
- Matplotlib

## Key Insights
- Majority listings fall under Standard pricing
- Entire homes dominate the dataset
- Significant missing values in some columns handled

## Output
Cleaned dataset ready for further analysis

[![Price Distrubtion](img/price_distribution.png)]


[![Rooom Type Distribution](img/room_type_distibution.png)]

## How to Reproduce
Prerequisites
- Python 3.10+
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (recommended package manager)

Data

Download the data used for this project [here, click me.](https://mavenanalytics.io/data-playground/airbnb-listings-reviews)

Project data structure

task1_airbnb_wrangling

│── data/

   ├── listings.csv

   └── cleaned_airbnb_listings.csv

```
# 1. Clone
git clone https://github.com/impriyanshusah/Airbnb-Listings-Data-Wrangling-Preparation.git
cd Airbnb-Listings-Data-Wrangling-Preparation

# 2. Install dependencies & create virtual environment
uv sync

# 3. Start Jupyter
uv run jupyter lab    # or directly open jupyter notebook in VS Code 

# 4. Open
notebooks/airbnb_wrangling.ipynb
```