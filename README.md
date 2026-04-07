# Canadian Wildfire Detection & Communication Technology Analysis

A multi-notebook data science project analyzing Canadian wildfire patterns (1990–2021), NASA VIIRS satellite thermal hotspots, and communication technologies for wildfire detection systems. The project demonstrates why a **hybrid LoRaWAN + Edge AI + Satellite backhaul** architecture is optimal for early wildfire detection.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Datasets](#datasets)
- [Notebooks](#notebooks)
  - [1. WildfireAnalysis.ipynb](#1-wildfireanalysisipynb)
  - [2. Hotspot_analysis.ipynb](#2-hotspot_analysisipynb)
  - [3. Communication_Tech_EDA.ipynb](#3-communication_tech_edaipynb)
- [Key Findings](#key-findings)
- [Setup & Installation](#setup--installation)
- [Technologies Used](#technologies-used)

---

## Project Overview

This project investigates three interconnected aspects of wildfire management and detection:

1. **Historical wildfire trends** across Canadian provinces and territories (1990–2021)
2. **Satellite-based hotspot detection** using NASA VIIRS thermal data, with DBSCAN clustering to identify discrete fire events in Alberta
3. **Communication technology comparison** using real LoRaWAN packet captures and energy data to evaluate detection system architectures

The analysis culminates in a data-driven recommendation for a hybrid communication architecture that balances latency, reliability, coverage, and cost for remote wildfire monitoring.

---

## Repository Structure

```
Wildfire/
├── WildfireAnalysis.ipynb           # Part 1: Canadian wildfire historical EDA
├── Hotspot_analysis.ipynb           # Part 2: VIIRS satellite hotspot analysis
├── Communication_Tech_EDA.ipynb     # Part 3: Communication technology comparison
├── README.md
├── Data/
│   ├── wildfire-canada-1990-2021.csv                              # Historical wildfire data
│   ├── Satellite_(VIIRS)_Thermal_Hotspots_and_Fire_Activity.csv   # NASA VIIRS hotspot data
│   ├── Laksh_Bhatia_LoED_LoRaWAN_at_the_edge (1).pdf             # Reference paper
│   ├── csv/                                                        # LoRaWAN packet captures
│   │   ├── 00_Test_v1_*.csv
│   │   ├── 01_Brno_*.csv
│   │   ├── 02_Liege_*.csv
│   │   ├── 03_Brno_join_*.csv
│   │   ├── 04_Graz_*.csv
│   │   └── 05_Wien_*.csv
│   └── lora/                                                       # LoRaWAN energy measurements
│       └── lora_process_energy_*.bin
└── .venv/                                                          # Python virtual environment
```

---

## Datasets

### 1. Canadian Wildfire Data (1990–2021)

| Property | Details |
|---|---|
| **File** | `Data/wildfire-canada-1990-2021.csv` |
| **Columns** | `year`, `area` (hectares), `jurisdiction`, `origin` |
| **Coverage** | 1990–2021 (32 years), 13 jurisdictions, 5 fire origin categories |
| **Source** | Canadian National Fire Database (CNFDB) |

### 2. VIIRS Satellite Thermal Hotspots

| Property | Details |
|---|---|
| **File** | `Data/Satellite_(VIIRS)_Thermal_Hotspots_and_Fire_Activity.csv` |
| **Total Records** | ~1.59 million global hotspot detections |
| **Alberta Subset** | ~3,490 detections (lat 49–60°N, lon -120 to -110°W) |
| **Temporal Coverage** | September 6–13, 2025 (8-day snapshot) |
| **Key Columns** | `latitude`, `longitude`, `acq_date`, `acq_time`, `confidence`, `frp`, `daynight`, `satellite` |
| **Source** | NASA FIRMS / NOAA VIIRS |

### 3. LoRaWAN Packet Captures (CTU Dataset)

| Property | Details |
|---|---|
| **Files** | `Data/csv/*.csv` (5 cities: Test, Brno, Liège, Graz, Wien) |
| **Total Records** | ~3.28 million packets combined |
| **Columns** | 16 fields: packet_id, timestamp, frame_length, mtype, major, RSSI, SNR, frequency, spreading_factor, bandwidth, coding_rate, dev_addr, fcnt, fport, payload_length, time_on_air |
| **Source** | CTU LoRaWAN Dataset |

### 4. LoRaWAN Energy Measurements

| Property | Details |
|---|---|
| **Files** | `Data/lora/lora_process_energy_*.bin` (10 binary scenarios) |
| **Format** | float32 arrays (normalized energy values) |

---

## Notebooks

### 1. WildfireAnalysis.ipynb

**Purpose:** Data cleansing and exploratory data analysis of 32 years of Canadian wildfire data.

**Sections:**
- **Data Cleansing** — French → English translation (13 jurisdictions, 5 origin categories), missing value handling (8 records), data validation
- **Descriptive Statistics** — Summary stats, value counts, distribution shapes
- **Univariate Analysis** — Area distribution (log-scale), origin frequency, yearly totals
- **Bivariate Analysis** — Area by origin (boxplots), area by jurisdiction (bar charts), origin by province
- **Temporal Analysis** — Annual trends with trend lines, top jurisdictions over time, origin shifts
- **Visualizations** — Year × jurisdiction heatmap, pie/donut charts (origin distribution), lightning vs human activity comparison, decade comparison

**Key Findings:**
- Lightning accounts for ~83% of total area burned; human-caused fires are frequent but smaller per event
- High inter-annual variability (5–10× fluctuation); peak years: 1995, 1994, 1998, 2014, 2021
- Northwest Territories, Saskatchewan, and Manitoba are the most affected jurisdictions
- No clear increasing trend over 1990–2021 despite individual extreme years
- The 2010s decade had the most total area burned

---

### 2. Hotspot_analysis.ipynb

**Purpose:** Analyze NASA VIIRS satellite thermal hotspot data for Alberta to construct a reporting-delay proxy dataset using DBSCAN clustering.

**Sections:**
- **Data Loading** — Chunked CSV reading (1.59M rows), geographic filtering to Alberta
- **Data Cleansing** — DateTime parsing, confidence mapping, satellite code mapping, FRP validation
- **Fire Event Clustering** — DBSCAN (eps=5 km, haversine metric) groups hotspots into ~126 discrete fire events
- **Reporting-Delay Proxy Features** — Remoteness index (distance to Edmonton, Calgary, Grande Prairie, Fort McMurray), time period, day/night classification, fire duration
- **EDA** — Descriptive stats, distributions, bivariate analysis, temporal patterns, correlation analysis
- **Visualizations** — Spatial maps (FRP + remoteness), daily timeline, hour × date heatmap, violin/box plots, cross-reference with historical Alberta data

**Key Findings:**
- 3,490 VIIRS hotspots clustered into 126 fire events over 8 days (Sep 6–13, 2025)
- FRP distribution is highly right-skewed; few high-intensity fires dominate total energy
- 68% nominal confidence detections; morning detections dominate
- Significant portion of events in remote areas (>150 km from major cities)
- Higher confidence detections correlate with higher FRP values
- Historical Alberta context: 254,427 ha/yr mean, peak 2019 (1M ha), lightning dominant (63.8%)

---

### 3. Communication_Tech_EDA.ipynb

**Purpose:** Comprehensive EDA of communication technologies for wildfire detection, using real LoRaWAN data and energy measurements. Compares LoRaWAN, LTE-M, Satellite IoT, and Hybrid architectures.

**Sections:**
- **Data Understanding** — Load and inspect 3.28M LoRaWAN packets from 5 European cities (16 columns)
- **Data Cleansing** — Column naming, timestamp conversion to UTC, mtype mapping, frequency conversion (Hz → MHz), invalid value handling
- **Feature Engineering** — Signal Quality Index (RSSI + SNR), SF categorization, temporal features, data rate calculation
- **EDA** — Signal quality analysis (RSSI/SNR distributions by city), delay analysis (ToA by SF and payload), packet type distributions, outlier detection (IQR method)
- **Energy Analysis** — LoRaWAN energy distribution across 10 binary scenarios (mean ~0.0035, highly consistent)
- **Technology Comparison** — Multi-metric comparison using research-based specifications for LoRaWAN, LTE-M, Satellite, and Hybrid architectures
- **Business Insights** — Fire spread impact model, 5-year TCO comparison, deployment recommendations

**Key Findings:**
- LoRaWAN: sub-second median delay, adequate signal quality (RSSI > -120 dBm, SNR > -7.5 dB)
- Low, predictable energy consumption suitable for multi-year battery operation
- SF7 dominates usage (41.2%); 6.2% RSSI outliers detected
- **Hybrid architecture scores 40/50** in multi-metric comparison vs LoRaWAN (37), LTE-M (31), Satellite (22)
- Hybrid at $18/node/yr is 36% cheaper than LTE-M and 67% cheaper than Satellite-only
- Hybrid achieves 99% reliability with 500+ km range and sub-3s latency
- At 10 km/h wind speed, the difference between 15s satellite delay and 1s hybrid delay is critical for early detection

---

## Key Findings

### Historical Wildfire Patterns
- Lightning is the dominant cause of large wildfires in Canada, responsible for ~83% of total area burned
- Fire activity is concentrated in Canada's boreal regions (NWT, Saskatchewan, Manitoba, BC)
- High year-to-year variability with no clear increasing trend over 1990–2021

### Satellite Detection Capabilities
- VIIRS satellite data enables rapid identification of fire events through thermal hotspot clustering
- Remote fires (>150 km from cities) face inherent detection and reporting challenges
- Night detections and low-confidence hotspots correlate with delayed detection

### Communication Architecture Recommendation
> **LoRaWAN + Edge AI + Satellite backhaul provides the optimal balance of low latency, high coverage, and cost efficiency for wildfire detection systems.**

| Metric | LoRaWAN | LTE-M | Satellite | **Hybrid** |
|---|---|---|---|---|
| Latency | 1–3s | 0.1–1s | 5–45s | **1–5s** |
| Range | 5–15 km | 10–35 km | 500–2000 km | **50–500 km** |
| Cost ($/node/yr) | $5 | $28 | $55 | **$18** |
| Reliability | 95% | 97% | 92% | **99%** |
| Power (mW) | 25 | 300 | 500 | **80** |
| Score (/50) | 37 | 31 | 22 | **40** |

---

## Setup & Installation

### Prerequisites
- Python 3.10+
- pip

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd Wildfire

# Create and activate virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter ipykernel

# Register Jupyter kernel
python -m ipykernel install --user --name=wildfire --display-name="Wildfire Analysis"
```

### Running the Notebooks

```bash
jupyter notebook
```

Open the notebooks in this order:
1. `WildfireAnalysis.ipynb` — Historical analysis
2. `Hotspot_analysis.ipynb` — Satellite hotspot analysis
3. `Communication_Tech_EDA.ipynb` — Communication technology comparison

---

## Technologies Used

| Category | Tools |
|---|---|
| **Language** | Python 3.10+ |
| **Data Processing** | pandas, numpy |
| **Visualization** | matplotlib, seaborn |
| **Machine Learning** | scikit-learn (DBSCAN clustering) |
| **Environment** | Jupyter Notebook, VS Code |
| **Domain** | Haversine distance, geographic filtering, time-series analysis |
