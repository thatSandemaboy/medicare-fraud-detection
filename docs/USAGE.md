# Usage Guide for Investigators

This guide explains how to use the Medicare fraud detection model for investigative purposes.

---

## Table of Contents

1. [Installation](#installation)
2. [Running the Model](#running-the-model)
3. [Interpreting Results](#interpreting-results)
4. [Investigating Specific Services](#investigating-specific-services)
5. [Cross-Referencing Exclusion Lists](#cross-referencing-exclusion-lists)
6. [Exporting for Case Development](#exporting-for-case-development)
7. [Customizing Detection Parameters](#customizing-detection-parameters)

---

## Installation

### Requirements
- Python 3.9+
- 4GB RAM minimum (8GB recommended)
- Internet connection (for CMS API)

### Setup

```bash
# Clone repository
git clone https://github.com/thatSandemaboy/medicare-fraud-detection.git
cd medicare-fraud-detection

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Verify Installation

```bash
python -c "import torch; import networkx; print('Ready')"
```

---

## Running the Model

### Basic Usage (Skin Substitutes)

```bash
# Step 1: Download CMS data
python scripts/download_data.py

# Step 2: Build provider graph
python scripts/build_graph.py

# Step 3: Run anomaly detection
python scripts/detect_anomalies.py

# Step 4: Generate report
python scripts/generate_report.py
```

**Output:** `results/anomaly_rankings.csv`

### Full Pipeline (Single Command)

```bash
python scripts/run_pipeline.py --service skin_substitutes
```

---

## Interpreting Results

### Output File: `anomaly_rankings.csv`

| Column | Description | Example |
|--------|-------------|---------|
| `rank` | Anomaly rank (1 = most suspicious) | 12 |
| `npi` | National Provider Identifier | 1255987475 |
| `provider_name` | Provider name | Denny, Ira |
| `credential` | Provider credential | NP |
| `state` | Practice state | AZ |
| `city` | Practice city | Surprise |
| `specialty` | Provider specialty | Nurse Practitioner |
| `total_services` | Services billed (year) | 153,294 |
| `total_beneficiaries` | Unique patients | 2,847 |
| `total_paid` | Medicare payments | $138,000,000 |
| `avg_payment_per_service` | Average payment | $900 |
| `anomaly_score` | Combined score (0-1) | 0.26 |
| `graph_score` | Graph anomaly component | 0.31 |
| `heuristic_score` | Rule-based component | 0.21 |
| `risk_flags` | Specific indicators | HIGH_VOLUME, SPECIALTY_MISMATCH |

### Anomaly Score Interpretation

| Score Range | Interpretation | Recommended Action |
|-------------|----------------|-------------------|
| **0.50+** | Highly anomalous | Immediate review |
| **0.30-0.50** | Moderately anomalous | Prioritize for review |
| **0.20-0.30** | Mildly anomalous | Include in expanded review |
| **<0.20** | Low anomaly | Routine monitoring |

### Risk Flags

| Flag | Meaning |
|------|---------|
| `HIGH_VOLUME` | Services/beneficiaries significantly above specialty median |
| `HIGH_PAYMENT` | Average payment per service above 90th percentile |
| `SPECIALTY_MISMATCH` | Billing codes unusual for provider specialty |
| `GEOGRAPHIC_CLUSTER` | Part of geographic concentration of high-volume billers |
| `CHARGE_RATIO_ANOMALY` | Charge-to-payment ratio significantly different from peers |
| `NETWORK_CENTRAL` | High centrality in provider relationship graph |

---

## Investigating Specific Services

### Changing the Target Service

```bash
# Urinalysis (CPT 81007)
python scripts/download_data.py --hcpcs 81007
python scripts/build_graph.py --input data/raw/81007_providers.csv
python scripts/detect_anomalies.py --output results/urinalysis_anomalies.csv

# Genetic testing (range)
python scripts/download_data.py --hcpcs-range 81161 81599

# DME (range)
python scripts/download_data.py --hcpcs-range E0100 E9999
```

### Common High-Fraud Services

| Service | HCPCS Codes | Notes |
|---------|-------------|-------|
| Skin substitutes | Q4100-Q4397 | $1.2B Gehrke/King scheme |
| Urinalysis | 81000-81099 | "Pill mill" indicator |
| Genetic testing | 81161-81599 | Kickback schemes common |
| Compound drugs | J7999, S9999 | Compounding pharmacy fraud |
| DME (wheelchairs) | E1161, K0001-K0899 | South Florida hotspot |
| Home health | G0151-G0299 | Phantom patient schemes |

---

## Cross-Referencing Exclusion Lists

### Automatic LEIE Check

The model automatically cross-references results against the HHS-OIG LEIE (List of Excluded Individuals/Entities):

```bash
python scripts/check_exclusions.py --input results/anomaly_rankings.csv
```

**Output:** Adds `leie_excluded` column (TRUE/FALSE) and `exclusion_date` if applicable.

### Manual Cross-Reference

1. **LEIE:** [oig.hhs.gov/exclusions](https://oig.hhs.gov/exclusions/exclusions_list.asp)
2. **SAM:** [sam.gov](https://sam.gov/content/exclusions) (federal debarment)
3. **State Medicaid:** Check individual state exclusion lists

### Bulk NPI Lookup

```bash
# Export NPIs for bulk lookup
python scripts/export_npis.py --top 100 --output top_100_npis.txt

# Output format (one NPI per line):
# 1255987475
# 1174182760
# 1417543117
```

---

## Exporting for Case Development

### CSV Export (Full Data)

```bash
python scripts/generate_report.py --format csv --output case_file.csv
```

### Excel Export (Formatted)

```bash
python scripts/generate_report.py --format xlsx --output case_file.xlsx
```

### Provider Summary Sheet

```bash
# Generate one-page summary for specific NPI
python scripts/provider_summary.py --npi 1255987475 --output denny_summary.pdf
```

**Summary includes:**
- Provider demographics
- Billing history (3-year trend)
- Comparison to specialty peers
- Geographic context
- Risk flag explanations
- Graph visualization (connections to other flagged providers)

### Network Visualization

```bash
# Generate network graph for top N providers
python scripts/visualize_network.py --top 50 --output network.html
```

Opens interactive visualization showing provider relationships.

---

## Customizing Detection Parameters

### Configuration File: `config/detection_params.yaml`

```yaml
# Anomaly detection parameters
scoring:
  graph_weight: 0.5      # Weight for graph-based score
  heuristic_weight: 0.5  # Weight for rule-based score

# Thresholds for risk flags
thresholds:
  high_volume_percentile: 95       # Flag if above this percentile
  high_payment_percentile: 90      # Flag if above this percentile
  specialty_mismatch_threshold: 2  # Standard deviations from specialty mean

# Graph construction
graph:
  include_product_edges: true      # Connect providers by shared products
  include_geographic_edges: true   # Connect providers in same state
  similarity_threshold: 0.8        # Product similarity cutoff
```

### Running with Custom Config

```bash
python scripts/detect_anomalies.py --config config/custom_params.yaml
```

### Adjusting Sensitivity

**More sensitive (catch more, more false positives):**
```yaml
thresholds:
  high_volume_percentile: 90
  high_payment_percentile: 85
```

**More specific (fewer false positives, may miss some):**
```yaml
thresholds:
  high_volume_percentile: 99
  high_payment_percentile: 95
```

---

## Example Workflow: Investigating a New Cluster

### Scenario: You received a tip about suspicious urinalysis billing in Yuma, AZ

```bash
# 1. Download urinalysis data
python scripts/download_data.py --hcpcs 81007

# 2. Filter to Arizona
python scripts/filter_data.py --state AZ --output data/processed/az_urinalysis.csv

# 3. Build graph
python scripts/build_graph.py --input data/processed/az_urinalysis.csv

# 4. Run detection
python scripts/detect_anomalies.py --output results/az_urinalysis_anomalies.csv

# 5. Generate report
python scripts/generate_report.py --format xlsx --output az_urinalysis_report.xlsx

# 6. Visualize network
python scripts/visualize_network.py --top 20 --output az_network.html
```

### Result Interpretation

If multiple providers in Yuma rank highly AND show network connections:
- Geographic clustering suggests coordination
- Review billing patterns for common characteristics
- Check if providers share addresses, billing services, or referral patterns

---

## Troubleshooting

### "No data returned from CMS API"

- Check internet connection
- Verify HCPCS code exists in CMS data
- Try different year: `--year 2022`

### "Out of memory"

- Reduce dataset: `--sample 10000`
- Use batch processing: `--batch-size 5000`

### "Graph too large to visualize"

- Limit to top anomalies: `--top 50`
- Filter by state: `--state AZ`

---

## Support

For questions or issues:
- Open a GitHub issue
- Include: Python version, error message, command used

---

## Disclaimer

This tool identifies statistical anomalies, not confirmed fraud. Results should be used as **investigative leads**, not conclusive evidence. All flagged providers deserve due process and independent verification.
