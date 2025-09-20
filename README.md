# Mental Health in the Philippines: A Data Analysis Project

## 📌 Project Overview

This data analysis project examines the state of mental health in the Philippines, exploring various socio-economic factors that influence mental health outcomes. The project aims to provide data-driven insights into mental health trends, resource allocation, and potential areas for policy intervention.

## 🎯 Objectives

- Analyze suicide rates across different regions in the Philippines
- Examine the distribution of mental health professionals (psychiatrists) per region
- Investigate correlations between mental health indicators and socio-economic factors
- Identify regions with the greatest need for mental health resources
- Create interactive visualizations to communicate findings effectively

## 🛠️ Technologies Used

- **Python 3.8+**
   - Pandas & NumPy for data manipulation
   - Matplotlib & Seaborn for data visualization
   - Jupyter Notebook for interactive analysis
   - Scikit-learn for statistical analysis

- **Power BI** for interactive dashboards
- **Git** for version control

## 📊 Key Datasets

1. **Suicide Rates**

   - Age-standardized suicide rates by region
   - Trends over time (2010-2023)
   - Gender and age group breakdowns

2. **Mental Health Resources**

   - Number of psychiatrists per region
   - Mental health facilities by type and location
   - Government mental health programs

3. **Socio-economic Indicators**

   - Poverty incidence by region
   - Unemployment rates
   - Average household income
   - Education levels

4. **Demographics**

   - Population by region and age group
   - Urban vs. rural distribution
   - Family size and composition

## 🔄 Project Workflow

### 1. Data Collection

- Gather datasets from reliable sources:
   - Philippine Statistics Authority (PSA)
   - Department of Health (DOH)
   - World Health Organization (WHO)
   - Philippine Health Insurance Corporation (PhilHealth)

### 2. Data Cleaning & Preprocessing

- Handle missing values and outliers
- Standardize data formats
- Merge datasets on common identifiers
- Create derived variables

### 3. Exploratory Data Analysis (EDA)

- Univariate and bivariate analysis
- Correlation analysis
- Statistical testing
- Time series analysis

### 4. Visualization

- Create static visualizations in Python
- Develop interactive dashboards in Power BI
- Generate maps for geographical analysis

### 5. Reporting

- Document key findings
- Provide data-driven recommendations
- Create presentation materials

## 📂 Project Structure

```ini
mental_health_ph_project/
├── data/                    # All data files (ignored by git)
│   ├── raw/                 # Original, immutable data
│   │   ├── suicide_rates/
│   │   ├── mental_health_facilities/
│   │   ├── socio_economic/
│   │   └── demographics/
│   │
│   ├── interim/             # Intermediate data that has been transformed
│   │   ├── cleaned/
│   │   └── merged/
│   │
│   └── processed/           # Final, canonical datasets for analysis
│       ├── final_dataset.csv
│       └── analysis_ready/
│
├── notebooks/               # Jupyter notebooks for analysis
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_feature_engineering.ipynb
│   └── 04_modeling.ipynb
│
├── scripts/                 # Python scripts for data processing
│   ├── data/
│   │   ├── download_data.py
│   │   └── clean_data.py
│   ├── analysis/
│   │   └── generate_features.py
│   └── visualization/
│       └── create_plots.py
│
├── powerbi/                 # Power BI dashboard files
│   ├── mental_health_dashboard.pbix
│   ├── data/
│   └── assets/
│
├── reports/                 # Generated analysis outputs
│   ├── figures/             # Static visualizations
│   │   ├── png/
│   │   └── pdf/
│   ├── presentations/
│   └── final_report.pdf
│
├── docs/                    # Project documentation
│   ├── data_dictionary.md
│   ├── methodology.md
│   └── references/
│
├── .gitignore
├── requirements.txt
├── README.md
└── setup.py
```

### Folder Descriptions

#### `data/`

- `raw/`: Original, immutable data from various sources. Never modify these files.

   - `suicide_rates/`: Raw suicide rate datasets
   - `mental_health_facilities/`: Data on mental health facilities and professionals
   - `socio_economic/`: Poverty, unemployment, and other economic indicators
   - `demographics/`: Population and demographic data

- `interim/`: Intermediate data that has been transformed but not yet ready for analysis.

   - `cleaned/`: Cleaned versions of raw data
   - `merged/`: Combined datasets from multiple sources

- `processed/`: The final, canonical datasets for analysis.

   - Ready-to-use datasets with consistent formatting
   - Analysis-ready features and derived variables

#### `notebooks/`

- Jupyter notebooks for exploratory analysis and prototyping
- Numbered in order of execution (01_, 02_, etc.)
- Each notebook focuses on a specific analysis task

#### `scripts/`

- Reusable Python scripts for data processing and analysis
- Organized by functionality (data, analysis, visualization)
- Can be imported into notebooks or run from the command line

#### `powerbi/`

- Power BI dashboard files and related assets
- `data/`: Processed data used in the dashboard
- `assets/`: Images, icons, and other static files

#### `reports/`

- Generated outputs from analysis
- `figures/`: Visualizations in multiple formats
- `presentations/`: Slide decks and presentation materials
- Final reports in PDF format

#### `docs/`

- Project documentation
- Data dictionaries and methodology
- References and citations

## 📈 Deliverables

1. **Jupyter Notebooks**

   - Complete data cleaning and preprocessing pipeline
   - Exploratory data analysis
   - Statistical modeling and hypothesis testing

2. **Power BI Dashboard**

   - Interactive visualizations
   - Regional comparisons
   - Time series analysis
   - Key performance indicators

3. **Final Report**

   - Executive summary
   - Methodology
   - Key findings and insights
   - Recommendations for stakeholders
   - Limitations and future work

## 🚀 Setup & Installation

### Prerequisites

- Python 3.8 or higher
- Git
- Power BI Desktop (for dashboard visualization)
- Jupyter Notebook/Lab (will be installed via requirements.txt)

### 1. Clone the Repository

```bash
# Clone the repository
gh repo clone jobet1130/mental_health_philippines

# Or using HTTPS
# git clone https://github.com/jobet1130/mental_health_philippines.git

# Navigate to the project directory
cd mental_health_philippines
```

### 2. Set Up Virtual Environment

```bash
# Create a virtual environment
python -m venv .venv

# Activate the virtual environment
# On Windows:
.\.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
# Upgrade pip
pip install --upgrade pip

# Install project dependencies
pip install -r requirements.txt

# Install Jupyter extensions (optional but recommended)
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install --user
```

### 4. Launch Jupyter Notebook

```bash
# Start Jupyter Notebook
jupyter notebook

# Or for Jupyter Lab (if installed)
# jupyter lab
```

### 5. Open Power BI Dashboard

1. Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) installed
2. Navigate to the `powerbi` directory in the project
3. Double-click on `mental_health_dashboard.pbix` to open it in Power BI Desktop
4. If prompted to apply changes, click "Apply changes" to refresh the data

### 6. (Optional) Install Git LFS (if using large files)

If the repository uses Git LFS for large files:

```bash
# Install Git LFS
git lfs install

# Pull large files
git lfs pull
```

### 7. Verify Installation

```bash
# Check Python version
python --version

# Check installed packages
pip list
```

## 🚦 Usage

### Notebook Execution Order

Execute the notebooks in the following order to reproduce the analysis:

1. __01_data_collection.ipynb__

   - Collects raw data from various sources
   - Saves raw data to `data/raw/`
   - Run all cells: `Kernel > Restart & Run All`
   - Expected output: Raw data files in respective folders under `data/raw/`

2. __02_data_cleaning.ipynb__

   - Cleans and preprocesses the raw data
   - Handles missing values and outliers
   - Saves processed data to `data/interim/`
   - Run after completing the data collection notebook

3. __03_eda.ipynb__ (Exploratory Data Analysis)

   - Performs statistical analysis
   - Generates initial visualizations
   - Saves plots to `reports/figures/`
   - Run after data cleaning is complete

4. __04_feature_engineering.ipynb__

   - Creates new features from existing data
   - Normalizes and scales features
   - Saves final dataset to `data/processed/final_dataset.csv`
   - Run after EDA is complete

5. __05_sentiment_analysis.ipynb__ (if applicable)

   - Performs sentiment analysis on text data
   - Generates sentiment scores and visualizations
   - Saves results to `data/processed/sentiment_analysis_results.csv`
   - Run after feature engineering

### Working with Processed Data

- All cleaned and processed datasets are stored in `data/processed/`
- Main dataset: `final_dataset.csv`
- Additional processed files are saved with descriptive names
- Processed data is ready for analysis in Power BI or other tools

### Power BI Dashboard

#### Initial Setup

1. Open `powerbi/mental_health_dashboard.pbix` in Power BI Desktop
2. If prompted to apply changes, click "Apply changes"
3. The dashboard is pre-configured to use data from `data/processed/final_dataset.csv`

#### Refreshing Data

1. Ensure your processed data is up to date
2. In Power BI Desktop, click "Refresh" in the Home tab
3. Or press `Ctrl + Alt + F5` to refresh all data

#### Customizing the Dashboard

1. Add new visualizations using the "Visualizations" pane
2. Modify existing visuals by selecting them and adjusting properties
3. Add new pages for additional analyses

#### Publishing the Dashboard

1. Click "Publish" in the Home tab
2. Select your Power BI workspace
3. After publishing, set up scheduled refresh in the Power BI service

### Running Analysis Scripts

You can also run analysis directly using Python scripts:

```bash
# Run data processing pipeline
python scripts/data/process_data.py

# Generate visualizations
python scripts/visualization/create_plots.py

# Run analysis
python scripts/analysis/run_analysis.py
```

### Expected Outputs

- Processed datasets in `data/processed/`
- Visualizations in `reports/figures/`
- Analysis reports in `reports/`
- Interactive dashboard in `powerbi/mental_health_dashboard.pbix`

## 🛠️ Development

### Running Tests

```bash
# Install test dependencies
pip install -r requirements-dev.txt

# Run tests
pytest
```

### Code Formatting

```bash
# Install pre-commit hooks
pre-commit install

# Run formatting
black .
flake8
```

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork** the repository and create your feature branch:

```bash
git checkout -b feature/amazing-feature
```

2. **Commit** your changes with a descriptive message:

```bash
git commit -m 'Add some amazing feature'
```

3. **Push** to the branch:

```bash
git push origin feature/amazing-feature
```

4. Open a **Pull Request** with a clear description of your changes

### Code Style

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code
- Use docstrings for all public functions and classes
- Write clear, concise commit messages
- Keep lines under 88 characters (Black's default line length)

### Reporting Issues

When reporting bugs, please include:

- Steps to reproduce the issue
- Expected vs. actual behavior
- Python version and package versions
- Any relevant error messages

### Feature Requests

We welcome feature requests! Please:

1. Check if a similar feature already exists
2. Explain why this feature would be valuable
3. Include any relevant references or examples

## 📜 License

MIT License

Copyright (c) 2025 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 📧 Contact

For any questions or feedback, please contact:

- [Your Name] - [your.email@example.com]
- Project Link: [https://github.com/yourusername/mental-health-philippines](https://github.com/yourusername/mental-health-philippines)

---

<div align="center">
  <p>
    <a href="https://opensource.org/licenses/MIT">
      <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
    </a>
    <a href="https://github.com/yourusername/mental-health-philippines/stargazers">
      <img src="https://img.shields.io/github/stars/yourusername/mental-health-philippines?style=social" alt="GitHub stars">
    </a>
  </p>
  <p>
    Made with ❤️ by [Your Name]
  </p>
</div>
