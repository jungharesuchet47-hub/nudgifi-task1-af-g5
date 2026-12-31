# nudgifi-task1-af-g5
10-year (2016-2025) risk, return and volume - volatility analysis of 8 Indian auto stocks vs. Nifty 50 - Nudgifi AI in Finanace, Group 5 (Task 1).

# AI in Finance – Group 5 | Task 1
**Autos: Do high-volume days bring bigger moves?**

## Team & Roles
* **Suchet Junghare (Leader):** GitHub setup, data fetching (`01_get_data.ipynb`), one-page summary (`summary.pdf`), coordination, README & final submission.
* **Viraj Jadhav (Backup Leader):** Risk & return metrics (with Priyanka Sahani) or TBD / Support.
* **Sadhvini Pagidimarri:** Data Cleaning & Alignment with Nifty 50 (`02_clean.ipynb`).
* **Priyanka Sahani:** Risk & Return Metrics (`03_metrics.ipynb`).
* **Debarghya Sarkar:** Volume Bucket Analysis (`04_volume_analysis.ipynb`).
* **Anav Shukla:** Charts & Visulize (results/volume_buckets.png).
## Our Question
We analyze 10 years (1 Jan 2016 – 31 Dec 2025) of daily trading data for 8 Indian auto stocks (`MARUTI`, `M&M`, `BAJAJ-AUTO`, `HEROMOTOCO`, `EICHERMOT`, `TVSMOTOR`, `ASHOKLEY`, `BOSCHLTD`) and the Nifty 50 index (`^NSEI`) to test whether higher-volume trading days come with larger price moves.  
*(Note: Tata Motors is excluded due to its 2025 demerger breaking price continuity.)*

## Data Source
* **Source:** Yahoo Finance via the `yfinance` Python package (public market data).
* **Licence / Terms:** Publicly available financial data for educational analysis only (not investment advice).

## Data Cleaning & Alignment
| Cleaning Operation | Records Affected |
|---|---:|
| Original rows | 2,470 |
| Duplicate rows removed | 0 |
| Invalid dates and prices | 0 |
| Missing Nifty dates removed | 6 |
| Zero stock volumes converted to NaN | 10 |
| Zero Nifty volumes retained | 28 |
| Potential split-related jumps flagged | 2 |
| **Final aligned rows** | **2,464** |

All eight stocks were aligned with Nifty 50 (`^NSEI`)
trading dates. Large price movements were flagged
without applying split adjustments. Missing stock
volumes are excluded from volume analysis.

## How to Run (Work in Progress)
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
