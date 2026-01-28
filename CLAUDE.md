# CLAUDE.md - AI Assistant Guide for Guangzhou Transit Data Analysis Project

## Project Overview

This repository contains a data analysis project focused on **Guangzhou public transit passenger flow patterns**. The primary analysis is performed in a Jupyter Notebook (`数据处理.ipynb` - "Data Processing") that examines bus ridership data for two specific routes (281 and 565) in the Guangzhou metropolitan area.

**Project Type:** Academic/Research Data Analysis
**Time Period Analyzed:** August 2014 - December 2014
**Primary Language:** Chinese (variable names and documentation in English/Chinese mix)

## Repository Structure

```
/
├── 数据处理.ipynb          # Main Jupyter notebook (data analysis)
├── CLAUDE.md               # This file - AI assistant guidelines
└── data/                   # Required data directory (NOT in repo)
    ├── gd_train_data.csv        # Main passenger transaction dataset
    ├── gd_line_desc.csv         # Bus line metadata
    └── gd_weather_report.csv    # Weather conditions data
```

**Important:** The `data/` directory containing CSV files is required but not included in the repository. Data files must be placed locally before running the notebook.

## Technologies and Dependencies

### Required Libraries
```python
pandas       # Data manipulation and analysis
matplotlib   # Visualization (pyplot)
```

### Runtime Environment
- Python 3.x
- Jupyter Notebook

### No Configuration Files Present
- No `requirements.txt` or `environment.yml`
- No `.gitignore`
- No CI/CD configuration

## Data Schema

### Primary Dataset: `gd_train_data.csv` (~8.9 million records)

| Column | Type | Description |
|--------|------|-------------|
| `use_city` | object | City where card was used (e.g., "广州" - Guangzhou) |
| `line_name` | int64 | Bus line number (281 or 565) |
| `terminal_id` | object | Hashed terminal identifier (MD5) |
| `card_id` | object | Hashed card identifier (MD5) |
| `create_city` | object | City where card was created |
| `deal_time` | int64 → datetime | Transaction time (format: YYYYMMDDhh) |
| `card_type` | object | Card type ("普通卡" - standard, "老人卡" - elderly) |

### Secondary Dataset: `gd_line_desc.csv`

| Column | Type | Description |
|--------|------|-------------|
| `line_name` | object | Bus line route name |
| `stop_cnt` | int | Number of stops on line |
| `line_type` | object | "广州市内" (within city) or "广佛跨区域" (cross-region) |

### Tertiary Dataset: `gd_weather_report.csv` (184 records)

| Column | Type | Description |
|--------|------|-------------|
| `date` | object | Date (YYYY/M/D format) |
| `weather` | object | Weather conditions (AM/PM format) |
| `temperature` | object | Temperature range |
| `wind_direction_force` | object | Wind conditions |

## Notebook Analysis Workflow

The notebook follows this logical flow:

1. **Data Loading** (cell 0): Load all three CSV files with explicit column names
2. **Data Exploration** (cells 1-11): Preview data, check types, inspect unique values
3. **Time Conversion** (cell 21): Convert `deal_time` from int to datetime
4. **Data Splitting** (cells 23-24): Separate data by bus line (281 vs 565)
5. **Hourly Aggregation** (cells 26-27): Group by time and count passengers
6. **Visualization** (cells 31-44): Generate time series plots

### Key Variables
- `train_data`: Main DataFrame with all passenger records
- `line_281_data` / `line_565_data`: Filtered DataFrames by bus line
- `line_281_groupbytime` / `line_565_groupbytime`: Hourly aggregated counts
- `line_281_groupbytime_10`: October 2014 subset for line 281

## Code Conventions

### Naming Patterns
- **snake_case** for variable names: `train_data`, `line_281_data`
- **Descriptive suffixes**: `_data`, `_groupbytime`, `_10` (month number)
- **Column names**: lowercase with underscores

### Pandas Patterns Used
```python
# Filtering
df[df['column'] == value]

# Sorting and grouping
df.sort_values('column').set_index('column').groupby('column').count()

# Time filtering
df[df['deal_time'] >= '2014-10-01']
df[df['deal_time'] < '2014-11-01']

# Reset index after groupby
pd.DataFrame(grouped_series).reset_index()
```

### Visualization Settings
- Large figure sizes: `figsize=(200, 10)` for detailed time series
- DPI: 100 for high-resolution output
- Uses `plt.plot()` for line charts

## Known Issues and Errors

The notebook contains several runtime errors that should be addressed:

1. **KeyError for misnamed columns** (cells 8, 11):
   - `'Create_city'` should be `'create_city'` (case sensitivity)
   - `'Stop_cnt'` does not exist in `train_data` (it's in `line_desc`)

2. **NameError in later cells** (cells 43-44):
   - Variables not defined due to kernel restart without re-running prior cells
   - `plt` not imported when running cells out of order

3. **Missing parentheses** (cells 7, 9, 10):
   - `.drop_duplicates` should be `.drop_duplicates()` to execute the method

## AI Assistant Guidelines

### When Modifying This Project

1. **Always use lowercase for column names** - The data uses `create_city` not `Create_city`

2. **Ensure proper cell execution order** - Variables depend on previous cells; recommend adding imports at start of analysis sections

3. **Consider memory usage** - The main dataset is ~477 MB in memory; avoid loading multiple copies

4. **Preserve the analysis narrative** - The notebook is structured as an exploratory analysis with markdown headers in Chinese

5. **Date format awareness** - Original `deal_time` is integer format (YYYYMMDDhh), converted to datetime for analysis

### Recommended Improvements

If asked to improve this project:

1. Add `requirements.txt`:
   ```
   pandas>=0.25.0
   matplotlib>=3.1.0
   jupyter>=1.0.0
   ```

2. Add `.gitignore` for data files and Jupyter checkpoints

3. Fix column name typos in exploration cells

4. Add import statements to each major section to enable independent execution

5. Consider adding English translations to markdown headers for accessibility

### Running the Notebook

```bash
# Ensure data files are in ./data/ directory
jupyter notebook 数据处理.ipynb
```

Execute cells sequentially from the beginning to avoid NameError issues.

## Quick Reference

| Task | Location |
|------|----------|
| Data loading | Cell 0 |
| Time conversion | Cell 21 |
| Filter by bus line | Cells 23-24 |
| Hourly aggregation | Cells 26-27 |
| Combined route plot | Cell 31 |
| Line 281 plot | Cell 33 |
| Line 565 plot | Cell 35 |
| October analysis | Cells 37-38 |
| December analysis | Cells 40-41 |

## File Paths

- Main notebook: `/home/user/-/数据处理.ipynb`
- Data directory (required): `/home/user/-/data/`
