# Horizon Studio Movie Dataset - EDA

Comprehensive exploratory data analysis (EDA) of Horizon Studio movie dataset, uncovering patterns in revenue, ratings, genres, production companies, and more.

**DataQuest COMSATS 2025 Hackathon Project - 3rd Runner up** 🏅

## Contributors

**Team: The Outliers** (DataQuest COMSATS 2025)
- (https://github.com/ScriptSorcerer23)
- (https://github.com/smk-rizvi)

**Hackathon**: DataQuest COMSATS 2025
**Achievement**: 3rd Runner up 🏅


## Overview

This project analyzes a comprehensive movie dataset from Horizon Studio to identify key patterns, trends, and insights that drive movie performance. Through detailed exploratory data analysis, we uncover relationships between budget, revenue, ratings, genres, and other factors.

## Key Questions Explored

- 💰 **Budget vs Revenue**: How does a movie's budget impact its revenue? Are there notable outliers?
- ⭐ **Rating Impact**: Is there a relationship between movie ratings and revenue?
- 🎭 **Genre Performance**: Which genres generate the highest revenue?
- ⏱️ **Runtime Effects**: How does runtime impact movie performance and ROI?
- 🏢 **Production Companies**: Which production companies produce the most successful movies?
- 📅 **Release Timing**: Are movies released in certain months more popular?
- 🌍 **Language Ratings**: Do certain original languages consistently get higher ratings?
- 💵 **Budget vs Reception**: Does a higher production budget always guarantee better audience reception?

## Dataset

The analysis uses two datasets from Horizon Studio:
- `Horizon_Studio_Stats_A.csv` - Primary dataset with movie information
- `Horizon_Studio_Stats_B.csv` - Supplementary dataset

### Data Features Analyzed

- Revenue & Budget analysis
- Return on Investment (ROI) calculations
- Vote average (ratings)
- Genres, production companies, and original languages
- Release dates and seasonality patterns
- Runtime and popularity metrics

## Key Findings

The EDA reveals critical insights about movie performance:

1. **Revenue drivers** - Budget is a strong predictor of revenue, but exceptions exist
2. **Genre trends** - Certain genres consistently outperform others
3. **Rating paradox** - High budgets don't always guarantee high ratings
4. **Seasonal patterns** - Release timing impacts movie popularity
5. **Company performance** - Top production companies show consistent quality

## Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **SciPy** - Statistical analysis
- **Jupyter Notebook** - Interactive analysis

## Project Structure

```
horizon-studio-moviedataset-eda/
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Git ignore rules
├── data/
│   ├── Horizon_Studio_Stats_A.csv     # Primary dataset
│   ├── Horizon_Studio_Stats_B.csv     # Secondary dataset
│   └── case-study.pdf                 # Problem statement
├── notebooks/
│   └── Horizon_Studio_EDA.ipynb       # Main analysis notebook
└── results/
    └── (Generated charts and findings)
```

## Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip or conda package manager
- Jupyter Notebook

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/horizon-studio-moviedataset-eda.git
   cd horizon-studio-moviedataset-eda
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Open and run** `notebooks/Horizon_Studio_EDA.ipynb`

## Notebook Structure

The analysis is organized into clear phases:

### Phase 1: Data Cleaning & Preparation
- Import and explore datasets
- Handle missing values
- Remove duplicates
- Data type conversions
- Feature engineering (ROI, Revenue per Minute, Release Month)

### Phase 2: EDA - Exploratory Data Analysis
- Descriptive statistics
- Genre distribution analysis
- Correlation analysis
- Budget vs Revenue relationship
- Rating vs Revenue analysis
- Genre revenue rankings
- Runtime impact analysis
- Production company performance
- Release month popularity patterns
- Language rating analysis
- Budget vs audience reception

## How to Use

1. **Explore the data**: Run cells in order to understand the dataset structure
2. **View visualizations**: Charts and plots are generated throughout the notebook
3. **Modify analysis**: Feel free to adjust filters, create new visualizations, or explore additional relationships
4. **Export findings**: Save interesting visualizations for presentations

## Insights & Recommendations

The analysis provides actionable insights for:
- **Producers**: Understanding which factors drive movie success
- **Investors**: Identifying profitable genres and production patterns
- **Studios**: Optimizing release timing and budget allocation
- **Analysts**: Recognizing market trends and outliers

## Data Cleaning Summary

- **Removed irrelevant columns**: id, imdb_id, backdrop_path, poster_path, homepage, overview, keywords
- **Handled missing values**: Removed rows where budget, revenue, and runtime were all zero/missing
- **Removed duplicates**: Ensured data integrity
- **Type conversions**: Standardized data types for analysis

## Visualizations

The notebook includes:
- Distribution plots (genres, languages)
- Scatter plots (budget vs revenue, rating vs revenue)
- Bar charts (top genres, production companies, monthly trends)
- Correlation heatmaps
- Log-scale plots (for handling large budget ranges)



## License

This project is open source and available under the MIT License - see the LICENSE file for details.

## Acknowledgments

- DataQuest COMSATS 2025 for the hackathon opportunity
- Horizon Studio for the dataset
- The Outliers team for collaboration and insights

## Contact & Feedback

Feel free to open issues, suggest improvements, or reach out with questions!

---

**Happy Analyzing! 📊📈**
