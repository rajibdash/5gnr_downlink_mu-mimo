# 5gnr_downlink_mu-mimo

### Executive Summary
> <mark>NOTE: All details will be updated soon!</mark>


### Draft Repo structure

```text

5gnr_downlink_mu-mimo/
├── README.md
├── SETUP_AND_EVALUATION_GUIDE.md
├── .gitignore
├── native/
│   ├── CMakeLists.txt
│   ├── include/nr_dl_mimo/
│   │   ├── config.hpp              # 3GPP layer validation, MCS, and CLI options
│   │   ├── precoder.hpp            # gNB RZF & Block Diagonalization + CSIT aging
│   │   ├── dmrs_whitener.hpp       # Type-1/2 DMRS LS/Wiener est + RBLW/OAS IRC
│   │   ├── detectors.hpp           # LMMSE, EP, SVD-OAMP, K-Best, & Exact APP
│   │   └── ldpc_crc.hpp            # TS 38.212 CRC-16/24A & Layered Min-Sum LDPC
│   ├── src/
│   │   ├── precoder.cpp
│   │   ├── dmrs_whitener.cpp
│   │   ├── detectors.cpp
│   │   └── ldpc_crc.cpp
│   ├── tools/
│   │   └── nr_downlink_sim.cpp     # Standalone JSON-emitting CLI simulator
│   └── test/
│       └── test_dl_conformance.cpp # CTest suite for DMRS, precoding, & LDPC
├── scripts/
│   ├── campaigns/
│   │   ├── nr_dl_conformance.py    # Enforces 3GPP RAN layer/port constraints
│   │   └── run_downlink_sweep.py   # Multi-worker SNR & layer-load sweep driver
│   └── analysis/
│       └── compute_dl_vlsi.py      # VLSI CMAC accounting for precoder + UE RX
└── results/
    ├── data/
    └── figures/


```

### Disclaimer

> [!IMPORTANT]
> However, this repository package is not claiming to deliver in any customer request. Only internal pupose only. 
