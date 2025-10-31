# RMF Automation Toolkit

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

A collection of Python-based automation tools designed to streamline Risk Management Framework (RMF) and eMASS workflows for Information System Security Officers (ISSOs) and security teams.

## 🎯 Purpose

Managing the RMF authorization lifecycle involves extensive manual tracking, documentation, and coordination. This toolkit aims to:

- **Reduce manual effort** in POAM tracking and reporting
- **Automate repetitive tasks** in security control documentation
- **Improve visibility** into authorization status and risk posture
- **Standardize processes** across authorization packages
- **Enable continuous monitoring** through automated evidence collection

## ✨ Features

### Current Tools

#### 1. **POAM Tracker** (`poam_tracker.py`)
Comprehensive Plan of Action and Milestones management system.

**Capabilities:**
- Track POAM lifecycle from identification to closure
- Automated aging analysis and overdue detection
- Risk-based prioritization (Critical/High/Moderate/Low)
- Closure rate calculation and trending
- Control family grouping and analysis
- CSV export for reporting
- Summary dashboard generation

**Use Case:** Daily POAM management, weekly status reports, AO briefings

#### 2. **SSP Template Generator** (`ssp_generator.py`) *(Coming Soon)*
Automated System Security Plan section generation.

**Capabilities:**
- Generate control implementation statements
- Map AWS services to NIST 800-53 controls
- CRM (Customer Responsibility Matrix) integration
- Template-based documentation
- Version control and change tracking

#### 3. **Control Evidence Collector** (`evidence_collector.py`) *(Coming Soon)*
Automated collection of security control evidence.

**Capabilities:**
- AWS CloudTrail log extraction
- Config rule compliance screenshots
- Security Hub findings export
- GuardDuty alert summaries
- Automated evidence packaging

#### 4. **STIG Compliance Checker** (`stig_checker.py`) *(Coming Soon)*
DISA STIG checklist analysis and gap identification.

**Capabilities:**
- Parse STIG checklist XML files
- Identify open findings by severity
- Trending and historical analysis
- Remediation guidance mapping
- Integration with vulnerability scanners

## 🚀 Quick Start

### Prerequisites

```bash
# Python 3.8 or higher
python --version

# Install dependencies
pip install -r requirements.txt
```

### Installation

```bash
# Clone the repository
git clone https://github.com/hunterdfairbanks/RMF-Automation-Toolkit.git
cd RMF-Automation-Toolkit

# Install in development mode
pip install -e .
```

### Basic Usage

#### POAM Tracker Example

```python
from poam_tracker import POAMTracker, POAM, RiskLevel, POAMStatus
from datetime import datetime, timedelta

# Initialize tracker
tracker = POAMTracker()

# Create a POAM
poam = POAM(
    poam_id="POAM-2024-001",
    control_id="AC-2",
    weakness_description="Account management procedures incomplete",
    risk_level=RiskLevel.MODERATE,
    status=POAMStatus.IN_PROGRESS,
    date_identified=datetime.now() - timedelta(days=30),
    scheduled_completion=datetime.now() + timedelta(days=60),
    actual_completion=None,
    assigned_to="Security Team",
    resources_required="20 hours documentation"
)

# Add to tracker
tracker.add_poam(poam)

# Generate report
print(tracker.generate_summary_report())

# Export to CSV
tracker.export_to_csv("poam_report.csv")
```

#### Command Line Usage

```bash
# Run POAM tracker with sample data
python poam_tracker.py

# Load POAMs from JSON
python poam_tracker.py --input poams.json --output report.csv

# Generate summary report only
python poam_tracker.py --report-only
```

## 📊 Sample Output

```
╔════════════════════════════════════════════════════════════╗
║           POAM TRACKING SUMMARY REPORT                     ║
║           Generated: 2024-10-31 14:30:00                   ║
╚════════════════════════════════════════════════════════════╝

OVERALL STATISTICS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Total POAMs:              25
  Open POAMs:               18
  Closed POAMs:             7
  Closure Rate:             28.0%

RISK INDICATORS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ⚠️  Overdue POAMs:         5
  🔴 Critical Risk POAMs:   2

AGING ANALYSIS (Open POAMs Only)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  0-30 days         6 POAMs
  31-90 days        8 POAMs
  91-180 days       3 POAMs
  180+ days         1 POAMs
```

## 🛠️ Configuration

Create a `config.yaml` file for customization:

```yaml
# POAM Tracker Configuration
poam_tracker:
  aging_thresholds:
    warning: 60  # days
    critical: 90  # days
  
  risk_scoring:
    critical: 10
    high: 7
    moderate: 4
    low: 1

# eMASS Integration (Optional)
emass:
  api_endpoint: "https://emass.mil/api"
  system_id: "YOUR_SYSTEM_ID"
  # API credentials should be in environment variables

# AWS Configuration (Optional)
aws:
  region: "us-gov-west-1"
  profile: "govcloud"
```

## 📁 Project Structure

```
RMF-Automation-Toolkit/
├── README.md
├── LICENSE
├── requirements.txt
├── setup.py
├── config.yaml.example
│
├── src/
│   ├── __init__.py
│   ├── poam_tracker.py
│   ├── ssp_generator.py
│   ├── evidence_collector.py
│   └── stig_checker.py
│
├── tests/
│   ├── test_poam_tracker.py
│   ├── test_ssp_generator.py
│   └── test_evidence_collector.py
│
├── templates/
│   ├── ssp_templates/
│   ├── poam_templates/
│   └── report_templates/
│
├── examples/
│   ├── sample_poams.json
│   ├── sample_config.yaml
│   └── usage_examples.py
│
└── docs/
    ├── installation.md
    ├── usage_guide.md
    └── api_reference.md
```

## 🔒 Security Considerations

**Important:** This toolkit is designed for **unclassified** use only.

- ✅ Use for template generation and process automation
- ✅ Use with sanitized or sample data
- ✅ Use for training and education
- ❌ Never include CUI or classified information
- ❌ Never commit actual system POAMs or SSPs
- ❌ Never store credentials in code or config files

### Best Practices

1. **Data Handling:**
   - Always use sanitized data for examples
   - Store sensitive data outside the repository
   - Use environment variables for credentials

2. **Access Control:**
   - Implement role-based access if integrating with eMASS
   - Use AWS IAM roles, not access keys
   - Enable MFA for all accounts

3. **Auditing:**
   - Log all automated actions
   - Maintain audit trails for compliance
   - Review logs regularly

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Setup

```bash
# Fork and clone the repository
git clone https://github.com/YOUR_USERNAME/RMF-Automation-Toolkit.git
cd RMF-Automation-Toolkit

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest

# Format code
black src/
```

## 📝 Roadmap

### Phase 1 (Current)
- [x] POAM tracking and reporting
- [x] Basic aging analysis
- [x] CSV export functionality

### Phase 2 (Next)
- [ ] SSP template generation
- [ ] eMASS API integration
- [ ] Control evidence collector
- [ ] Web-based dashboard

### Phase 3 (Future)
- [ ] STIG compliance checker
- [ ] Continuous monitoring automation
- [ ] Multi-system tracking
- [ ] Advanced analytics and ML-based predictions

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- NIST for the Risk Management Framework guidance
- DISA for STIG resources
- The cybersecurity community for continuous knowledge sharing

## 📞 Contact

**Hunter Douglas Fairbanks**
- LinkedIn: [linkedin.com/in/h-fairbanks](https://linkedin.com/in/h-fairbanks)
- Email: hunterdfairbanks@gmail.com
- GitHub: [@hunterdfairbanks](https://github.com/hunterdfairbanks)

## ⭐ Star History

If you find this toolkit useful, please consider giving it a star! It helps others discover the project.

## 📚 Additional Resources

- [NIST RMF Overview](https://csrc.nist.gov/projects/risk-management/about-rmf)
- [eMASS Documentation](https://www.emasssupport.com/)
- [NIST 800-53 Security Controls](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [FedRAMP Resources](https://www.fedramp.gov/)

---

<div align="center">

**Built by an ISSO, for ISSOs** 🔒

*Making RMF compliance less painful, one automation at a time*

</div>
