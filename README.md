# Operating Systems Final Project — Group 9

**Topic 3:** Investigating Storage Behavior Through Disk I/O Trace Analysis  
**Status:** Completed Group Project (MSR Cambridge Block I/O Traces)

[View the report website](https://zhangyoujun296-lang.github.io/operation-system-homework-group9/) · [Dataset source](#dataset-source) · [Reproduce the analysis](#how-to-reproduce)

## Research motivation

Disk operations are orders of magnitude slower than main memory access, making storage I/O a critical factor in overall operating-system performance. Block-level I/O traces record read and write requests that pass through the OS Page Cache to the physical storage layer. Analyzing real-world server traces allows us to quantify workload differences and observe how OS mechanisms—such as page caching, write-back buffering, read-ahead prefetching, and I/O scheduling—shape storage latency.

### Research questions

1. **Workload contrast across server roles:** How do read/write ratios, request size distributions, and weekly IOPS intensity differ across three distinct server volumes (`wdev_0`, `proj_3`, and `mds_0`)?
2. **Tail latency & access locality:** How do OS write-back caching, request transfer size, and sequential versus scattered access patterns influence response time (Median vs. P95/P99)?

## Repository structure

    .
    ├── README.md                    # Project overview and reproduction guide
    ├── requirements.txt             # Python package dependencies
    ├── analysis_wdev0.ipynb         # Jupyter Notebook analyzing wdev_0 (workload, latency, locality)
    ├── analysis_proj3_mds0.ipynb    # Jupyter Notebook comparing proj_3 and mds_0 workloads
    └── docs/                        # GitHub Pages report website
        ├── index.html               # Complete responsive technical report
        ├── assets/style.css         # Report stylesheet
        └── figures/                 # Eight generated charts (5 for wdev_0, 3 for proj_3 & mds_0)

## How to reproduce

Python 3.10+ is recommended. Raw `.csv.gz` trace files are omitted from this repository due to file size and can be downloaded from the official SNIA IOTTA archive.

    git clone https://github.com/zhangyoujun296-lang/operation-system-homework-group9.git
    cd operation-system-homework-group9
    pip install -r requirements.txt

    # Place wdev_0.csv.gz, proj_3.csv.gz, and mds_0.csv.gz in your working directory, then run:
    jupyter nbconvert --to notebook --execute analysis_wdev0.ipynb
    jupyter nbconvert --to notebook --execute analysis_proj3_mds0.ipynb

## What the figures show

Our report website (`docs/index.html`) organizes 8 charts into 5 comparative figures:

| Report Section | Figure Files | Analysis | OS Interpretation |
|---|---|---|---|
| **Figure 01** | `fig1_read_write_counts.png`<br>`mate_fig1_rw.jpg` | Read vs. write distribution across `wdev_0`, `proj_3`, and `mds_0` | Server roles drive workload profiles; OS Page Cache absorbs hot reads in RAM |
| **Figure 02** | `fig2_request_size_hist.png`<br>`mate_fig2_size.jpg` | Request size distributions in KB (linear & log scale) | 4 KB peaks match OS virtual memory pages; 64 KB peaks reflect read-ahead prefetching |
| **Figure 03** | `fig3_io_timeseries.png`<br>`mate_fig3_iops.jpg` | Hourly I/O intensity over 7 days (168 hours) | Steady write baselines vs. bursty cold-read spikes during batch scans or backups |
| **Figure 04** | `fig4_latency_analysis.png` | Response time by operation type and size (`wdev_0`) | Write-back caching lowers Write P95 (0.30 ms) vs. Read P95 (3.95 ms); larger blocks take longer |
| **Figure 05** | `fig5_access_pattern.png` | Sequential vs. scattered access patterns (`wdev_0`) | Concurrent I/O interleaving and OS read-ahead make >97% of disk-layer requests scattered |

## Dataset source

* **Dataset:** [MSR Cambridge Block I/O Traces](http://iotta.snia.org/traces/block-io) (SNIA IOTTA Repository / USENIX FAST '08, D. Narayanan et al.)
* **Selected Volumes (168 hours / 7 days each):**
  * `wdev_0` — Web / Development server (1,143,261 requests; 20.1% Read, 79.9% Write)
  * `proj_3` — Project data server (94.8% Read, 5.2% Write)
  * `mds_0` — Media / Metadata server (11.9% Read, 88.1% Write)
* **Fields:** `Timestamp` (100-ns Windows Filetime), `Hostname`, `DiskNumber`, `Type` (Read/Write), `Offset` (bytes), `Size` (bytes), and `ResponseTime` (100-ns intervals, converted to ms).

## Team contributions (Group 9)

Completed collaboratively by Group 9:

* 1141710
* 1141625
* 1120748
* 1120459
* 1120723
* 1120353
