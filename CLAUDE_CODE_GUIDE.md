# Claude Code: Capabilities & Dataset Analysis Guide

## What is Claude Code?

Claude Code is an AI-powered development assistant that works directly in your terminal. It can read, write, and edit files, run commands, analyze data, and help with complex software development tasks.

## Core Capabilities

### 💻 Code Development
- **Edit multiple files** with full codebase awareness
- **Generate complete solutions** from plain English descriptions
- **Refactor code** across multiple files safely
- **Debug issues** and fix bugs
- **Write tests** and documentation

### 🔧 Terminal Integration
- Execute bash commands and scripts
- Run tests, linters, and build tools
- Manage Git commits and branches
- Install dependencies and configure environments

### 📊 Data Analysis
- **Analyze datasets** of any size (CSV, Excel, JSON, Parquet, etc.)
- **Create visualizations** and charts
- **Process logs** and structured data
- **Transform and clean data**
- **Generate insights** and statistics

### 🌐 Web Research
- Fetch up-to-date information from the web
- Pull external data during development
- Integrate current documentation and APIs

### 🔌 External Integrations (MCP)
- Connect to Google Drive for cloud files
- Access Figma designs
- Integrate with Slack conversations
- Custom data sources via Model Context Protocol

## What Claude Code Excels At

✅ Building features from descriptions
✅ Large-scale refactoring
✅ Data analysis and visualization
✅ Generating documentation
✅ Writing automation scripts
✅ Multi-file code changes
✅ Debugging and testing
✅ Setting up new projects

## Supported File Types

### Programming Languages
Python • JavaScript • TypeScript • Java • C++ • C# • Ruby • Go • Rust • PHP • and more

### Data Formats
CSV • Excel (XLSX) • JSON • Parquet • TSV • Log files • Text files

### Configuration & Markup
YAML • TOML • XML • HTML • CSS • Markdown • Shell scripts

---

## How to Provide Datasets for Analysis

### Method 1: Local File System (Recommended)

**Best for**: Large datasets, offline work, fast processing

Simply place files in your project directory:

```bash
my-project/
├── data/
│   ├── sales_2024.csv
│   ├── customers.json
│   └── logs/
│       └── server.log
└── analysis/
```

Then reference the file path:
```
"Analyze the sales data in data/sales_2024.csv and show me trends by region"
```

**Advantages:**
- ✅ No file size limits
- ✅ Faster processing (direct access)
- ✅ Works offline
- ✅ Natural integration with your project

### Method 2: Drag and Drop (Web Only)

**Best for**: Quick uploads, smaller files (under 10-30MB)

1. Drag files directly into the chat interface
2. Drop CSV, Excel, JSON, or text files
3. Start analyzing immediately

### Method 3: External Sources (MCP)

**Best for**: Cloud-stored data, real-time APIs

- Configure Google Drive integration
- Set up custom MCP servers
- Connect to databases and APIs
- Pull live data during analysis

### Method 4: Multiple Files

**Best for**: Complex datasets spread across files

Organize related files in folders and ask Claude Code to process them together:

```
"Analyze all CSV files in the data/raw/ folder and combine them into a summary report"
```

---

## Best Practices for Data Analysis

### 📁 Organize Your Data

```
project/
├── data/
│   ├── raw/              # Original, unmodified data
│   ├── processed/        # Cleaned and transformed data
│   └── results/          # Analysis outputs
├── scripts/              # Analysis code
└── CLAUDE.md            # Project context
```

**Naming conventions:**
- Use descriptive names: `sales_data_2024_q4.csv` ✅
- Avoid generic names: `data.csv` ❌

### 📝 Provide Context

When asking for analysis, include:
- **Column descriptions**: What each column represents
- **Data source**: Where the data came from
- **Time range**: Date ranges for time-series data
- **Known issues**: Missing values, quality concerns
- **Analysis goal**: What insights you're looking for

**Example:**
```
"I have customer_purchases.csv with columns:
- customer_id (string): Unique customer identifier
- purchase_date (YYYY-MM-DD): Transaction date
- amount (float): Purchase amount in USD
- region (string): US region code

Can you analyze purchasing patterns by region and identify
the top 10 customers by total spend?"
```

### 📖 Use CLAUDE.md for Project Context

Create a `CLAUDE.md` file in your project root to document your data structure:

```markdown
# Sales Analysis Project

## Datasets

### /data/raw/sales.csv
- **Source**: Salesforce export
- **Updated**: Weekly on Mondays
- **Columns**:
  - `date`: Transaction date (YYYY-MM-DD)
  - `product_id`: Product SKU
  - `region`: Sales region (NA, EU, APAC)
  - `revenue`: Revenue in USD
  - `units`: Units sold

### /data/raw/customers.json
- **Source**: Customer database
- **Format**: Array of customer objects
- **Fields**: id, name, email, signup_date, tier

## Analysis Tools
- Python 3.11 with pandas, matplotlib, seaborn
- Jupyter notebooks for exploration

## Conventions
- Use snake_case for variables
- Save outputs to /data/results/
- Include timestamps in output filenames
```

### ⚡ Handle Large Datasets

For very large files:
- Start with sampling or filtering for exploration
- Process in chunks if needed
- Use aggregation to reduce data size
- Leverage Claude Code's ability to handle large-scale operations

---

## Example Workflows

### Quick CSV Analysis

```
"I have sales_data.csv in the data/ folder.
Can you show me summary statistics and create
a bar chart of sales by month?"
```

Claude Code will:
1. Read the CSV file
2. Analyze the data structure
3. Calculate statistics
4. Generate and save a visualization
5. Provide insights

### Multi-File Analysis

```
"Analyze all log files in logs/ directory
from the last week and identify the top 10
most common error messages."
```

Claude Code will:
1. Find all log files
2. Parse and filter by date
3. Extract error messages
4. Count and rank errors
5. Generate a report

### Data Cleaning Pipeline

```
"Read raw_data.csv, remove rows with missing
values, standardize the date format, and save
the cleaned data to processed/clean_data.csv"
```

Claude Code will:
1. Load the data
2. Identify missing values
3. Clean and transform
4. Save the processed file
5. Provide a summary of changes

### Create Visualizations

```
"Using customer_data.csv, create a dashboard
with 3 charts:
1. Revenue trend over time
2. Customer distribution by region
3. Top products by sales"
```

Claude Code will:
1. Read the data
2. Generate multiple visualizations
3. Save charts as images
4. Create a summary report

---

## Advantages Over Other Tools

| Feature | Claude Code | Web Upload Tools | Jupyter Notebooks |
|---------|-------------|------------------|-------------------|
| File size limits | None (local) | Usually 10-30MB | System memory |
| Integration | Terminal/IDE | Browser only | Standalone |
| Code generation | Automatic | Manual | Manual |
| Version control | Git native | Manual export | Manual save |
| Multi-file ops | Easy | Limited | Manual coding |
| Offline work | Yes | No | Yes |

---

## Getting Started Checklist

- [ ] Place your dataset in your project directory
- [ ] Organize files with clear naming conventions
- [ ] Create a CLAUDE.md file documenting your data (optional but helpful)
- [ ] Prepare context about what you want to analyze
- [ ] Ask Claude Code to perform the analysis
- [ ] Iterate and refine based on results

---

## Tips for Best Results

1. **Be specific**: Clearly describe what analysis you want
2. **Provide context**: Explain your data structure and goals
3. **Start simple**: Begin with basic exploration, then dive deeper
4. **Use local files**: For better performance with large datasets
5. **Document your data**: Use CLAUDE.md for complex projects
6. **Iterate**: Ask follow-up questions to refine analysis
7. **Save outputs**: Ask Claude Code to save charts and reports

---

## Common Use Cases

### 📈 Business Analytics
- Sales trends and forecasting
- Customer segmentation
- Performance dashboards
- Revenue analysis

### 🔬 Data Science
- Exploratory data analysis
- Feature engineering
- Data cleaning pipelines
- Statistical analysis

### 📝 Log Analysis
- Error tracking and debugging
- Performance monitoring
- Security audit logs
- System diagnostics

### 🗄️ Data Migration
- Format conversions (CSV ↔ JSON ↔ Excel)
- Schema transformations
- Data validation
- Batch processing

---

## Example Questions to Ask

- "Analyze sales_data.csv and show me monthly revenue trends"
- "What are the top 10 products by revenue in Q4 2024?"
- "Clean this dataset and remove duplicates, then save to processed/"
- "Create a scatter plot showing correlation between price and sales"
- "Parse all JSON files in logs/ and extract error counts"
- "Merge customer_data.csv and purchases.csv on customer_id"
- "Generate summary statistics for all numeric columns"
- "Find outliers in the revenue column using the IQR method"

---

## Learn More

- Use `/help` command for Claude Code assistance
- Create a CLAUDE.md file to document your project
- Leverage git for version control of analysis scripts
- Combine Claude Code with your existing development workflow

**Ready to start?** Just place your data files in your project directory and describe what you want to analyze!
