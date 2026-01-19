# AI Usage Survey EDA

## Project Overview
This project conducts an exploratory data analysis (EDA) on a self-collected survey dataset about AI tool usage among teens and young professionals. The analysis explores trends in AI adoption, trust levels, productivity effects, and dependency changes, using Python libraries for data cleaning and visualization.

## Dataset
- **Source**: Self-collected survey responses.
- **Key Columns**:
  - Demographic: Age, Status, Education, Role
  - AI Usage: AI tools used, purposes, trust level, dependency change, productivity effect, ability to work without AI, effect on thinking
- **Size**: 52
- **Preprocessing**: Standardized categorical values, filtered ages >30, handled multi-select responses.

## Analysis Highlights
- **Univariate**: Distributions of age, status, education, and AI-related variables.
- **Bivariate**: Comparisons like age vs. AI dependency, education vs. AI usage.
- **Visualizations**: Countplots, histograms, stripplots, heatmaps, and subplots.
- **Key Insights**:
  - 100% of respondents use AI tools, with ChatGPT being the most popular.
  - AI dependency is increasing, especially among 20-25 year olds.
  - Low trust in AI outputs despite high usage; productivity effects are mixed.
  - No strong correlations between age, trust, and productivity.

## Requirements
- Python 3.x
- Libraries: pandas, matplotlib, seaborn
- Install via: `pip install -r requirements.txt`

## How to Run
1. Clone or download the repository.
2. Activate a virtual environment: `venv\Scripts\activate` (Windows).
3. Install dependencies: `pip install -r requirements.txt`.
4. Open `eda.ipynb` in Jupyter Notebook or VS Code.
5. Run cells sequentially to reproduce the analysis.

## Files
- `eda.ipynb`: Jupyter notebook with full analysis and code.
- `data/ai_usage_survey.csv`: Raw survey data (not included for privacy).
- `requirements.txt`: Python dependencies.

## Conclusion
This EDA highlights the growing role of AI in education and work, with implications for digital literacy. Future work could include statistical testing or predictive modeling.

## License
This project is for educational purposes only.