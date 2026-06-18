# 🏠 Airbnb Data Cleaning & Exploratory Data Analysis

> Transforming a messy 100K+ row Airbnb dataset into analysis-ready insights — because raw data is chaos, and we don't do chaos here.

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [EDA Highlights](#-eda-highlights)
- [Key Insights](#-key-insights)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)


## 🚀 Project Overview

This project builds a complete **data cleaning and EDA pipeline** on the Airbnb Open Dataset. The goal is to take a raw, unclean dataset and systematically transform it into a reliable, analysis-ready format — then extract meaningful patterns about listing prices, room types, and neighbourhood distributions.


## 📂 Dataset

| Property | Detail |
|---|---|
| **Source** | Airbnb Open Data |
| **Rows** | ~102,599 |
| **Columns** | 26 |
| **File** | `Airbnb_Open_Data.csv` |

**Key columns used:**

| Column | Description |
|---|---|
| `id` | Unique listing ID |
| `host_id` / `host_name` | Host identifier and name |
| `neighbourhood_group` | Broad area (e.g., Manhattan, Brooklyn) |
| `neighbourhood` | Specific locality |
| `latitude` / `longitude` | Geographic coordinates |
| `room_type` | Entire home/apt, Private room, Shared room |
| `price` | Cost per night (raw: contains `$` symbols) |
| `service_fee` | Additional fee (raw: contains `$` symbols) |
| `minimum_nights` | Minimum booking duration |
| `number_of_reviews` | Total reviews received |
| `last_review` | Date of the most recent review |
| `construction_year` | Year of property construction |


## 🛠 Project Workflow

### 1. 🔍 Data Inspection

- Loaded dataset with Pandas
- Explored structure using `.info()`, `.describe()`, `.shape`, `.dtypes`
- Identified missing values (`df.isnull().sum()`) and duplicate rows

### 2. 🧹 Data Cleaning

**Handling Missing Values**
- Dropped columns where more than 50% of values were null (`dropna(thresh=...)`)
- Filled remaining numerical nulls with the **median**
- Filled categorical nulls with the **mode**

**Removing Duplicates**
- Detected and dropped all exact duplicate rows

**Type Conversion**
- Stripped `$` and `,` from `price` and `service_fee` → converted to `float`
- Converted `last_review` to `datetime` using `pd.to_datetime(..., errors='coerce')`
- Cast `construction_year` to `int`

**Standardising Categories**
- Lowercased all `neighbourhood_group` values
- Fixed known typos: `'brookln'` → `'brooklyn'`, `'manhatan'` → `'manhattan'`

### 3. 📉 Outlier Treatment

- Visualised numerical columns using boxplots
- Applied **IQR method** to remove unrealistic price entries:
  ```
  lower_limit = Q1 - 1.5 × IQR
  upper_limit = Q3 + 1.5 × IQR
  ```
- Filtered the dataframe to retain only values within these bounds

### 4. 📊 Exploratory Data Analysis (EDA)

| Analysis | Chart Type |
|---|---|
| Price distribution | Histogram + KDE |
| Average price by room type | Bar plot |
| Total listings by room type | Horizontal bar / Pie chart |
| Correlation between numerical features | Heatmap |
| Listings by neighbourhood group | Bar chart |
| Price spread across room types | Boxplot |


## 📈 EDA Highlights

**Price Distribution**
```python
sns.histplot(df['price'], bins=20, kde=True, color='skyblue')
```

**Room Type vs Price**
```python
sns.boxplot(x=df['room_type'], y=df['price'])
```

**Correlation Heatmap**
```python
sns.heatmap(df.corr(numeric_only=True), annot=True, cmap='coolwarm')
```


## 💡 Key Insights

- 💸 **Airbnb prices are heavily right-skewed** — a few very expensive listings inflate the mean; median is a better central measure
- 🏡 **Entire homes/apartments command higher prices** on average compared to private and shared rooms
- 📍 **Manhattan dominates** listing counts across neighbourhood groups
- 📊 **Price distributions across room types are similar** after outlier removal
- ⚠️ **Outliers significantly distort analysis** — IQR-based removal is essential before any modelling

---

## 🧰 Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data loading, cleaning, manipulation |
| NumPy | Numerical operations |
| Matplotlib | Base visualisations |
| Seaborn | Statistical plots |
| Google Colab | Development environment |



Project done by shruti nair




