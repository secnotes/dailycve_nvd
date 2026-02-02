# CVE Daily on NVD

Automated daily CVE monitoring system that aggregates high-risk vulnerabilities from multiple public sources and generates human-readable reports.

## 🚀 Features

- **Multi-source Collection**: Fetches latest CVEs from NVD, GitHub advisories, CISA KEV, and EPSS
- **Intelligent Filtering**: Identifies high-risk vulnerabilities based on:
  - CVSS score > 7.0 (High/Critical severity)
  - Presence in CISA KEV (Known Exploited Vulnerabilities) List
  - EPSS score > 0.10 (Exploitation probability)
- **AI Enhancement**: Uses OpenAI to improve vulnerability descriptions for readability (optional)
- **Interactive Reports**: Generates rich HTML reports with filtering capabilities
- **Historical Archiving**: Stores daily reports in Markdown format organized by year
- **Automated Updates**: Scheduled execution via GitHub Actions

## 📁 Project Structure

```
daily-cve-nvd/
├── src/                           # Source code
│   ├── __init__.py               # Package initialization
│   ├── collector.py              # Main CVE collection logic
│   ├── reporter.py               # Report generation logic
│   ├── config.py                 # Configuration settings
│   └── main.py                   # Main entry point
├── docs/                         # Documentation and reports
│   ├── daily_cve_[date].md       # Daily markdown reports
│   ├── index.html               # Daily HTML report
│   └── reports/                  # Archived reports by year
│       └── [year]/               # Yearly subdirectories
│           └── daily_cve_[date].md # Daily markdown reports
├── .github/
│   └── workflows/
│       └── daily-update.yml      # GitHub Actions workflow
├── requirements.txt              # Python dependencies
├── PROJECT_STRUCTURE.md          # Project structure documentation
├── USAGE.md                      # Usage instructions
├── clean.sh                      # Cleanup script
├── LICENSE                       # License information
├── .env.example                  # Environment configuration example
└── docs/                         # Documentation and reports
    ├── daily_cve_[date].md       # Daily markdown reports
    ├── index.html                # Daily HTML report
    └── reports/                  # Archived reports by year
        └── [year]/               # Yearly subdirectories
            └── daily_cve_[date].md # Daily markdown reports
```

## ⚙️ Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/secnotes/daily-cve-nvd.git
   cd daily-cve-nvd
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment (optional)**:
   ```bash
   cp .env.example .env
   # Add your OpenAI API key to .env if you want AI-enhanced descriptions
   ```

4. **Run locally**:
   ```bash
   python src/main.py
   ```

## 🛠️ Configuration

The system uses several configuration parameters located in `src/config.py`:

- `CVSS_THRESHOLD`: Minimum CVSS score to consider a vulnerability high-risk (default: 7.0)
- `EPSS_THRESHOLD`: Minimum EPSS score for high-risk classification (default: 0.10)
- `LOOKBACK_DAYS`: Number of days to look back for new CVEs (default: 1)

## 📊 Risk Classification Criteria

High-risk vulnerabilities are identified by meeting ANY of these criteria:
- CVSS score > 7.0 (High or Critical severity)
- Listed in CISA KEV (Known Exploited Vulnerabilities catalog)
- EPSS score > 0.10 (higher probability of exploitation)

## 🔧 Customization

You can customize the system behavior by modifying `src/config.py`:
- Adjust risk thresholds
- Change report output paths
- Modify data source URLs
- Enable/disable AI enhancement

## 🤖 AI Enhancement

The system supports AI-enhanced vulnerability descriptions using OpenAI. To enable:
1. Add your `OPENAI_API_KEY` to the `.env` file
2. The system will automatically enhance descriptions for better readability

## 📈 Output Files

After execution, the system generates:
- `docs/index.html`: Interactive dashboard-style report with filtering capabilities
- `docs/daily_cve_[date].md`: Latest daily markdown report
- `docs/reports/[year]/daily_cve_[date].md`: Markdown archive of daily findings organized by year

## 🏗️ Architecture

### 1. Collector (`src/collector.py`)
- Fetches CVE data from NVD, GitHub advisories
- Loads CISA KEV and EPSS datasets
- Filters vulnerabilities based on risk criteria
- Optionally enhances descriptions using AI

### 2. Reporter (`src/reporter.py`)
- Generates HTML reports with styling
- Creates markdown archives for historical records
- Formats vulnerability data for readability

### 3. Main Entry Point (`src/main.py`)
- Entry point for the application
- Coordinates the collection and reporting process

### 4. Configuration (`src/config.py`)
- Centralized configuration management
- Risk thresholds and API endpoints
- Output paths and settings

### 5. Additional Components
- `USAGE.md`: Detailed usage instructions
- `PROJECT_STRUCTURE.md`: Comprehensive project structure documentation
- `clean.sh`: Cleanup script for maintaining repository hygiene

## 📄 License

MIT