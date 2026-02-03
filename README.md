# 5G NR Transport Block Size & Throughput Calculator

This repository provides a **5G NR–compliant Transport Block (TB) size calculator**
along with **expected throughput estimation** based on physical layer and MAC
configuration parameters.

The implementation follows **3GPP specifications** and is intended for
**L2/MAC developers, system engineers, and performance analysts**.

---

## 📌 Features

- Calculate **Transport Block Size (TBS)** as per 3GPP rules
- Support for **DL and UL throughput estimation**
- Handles:
  - Modulation order (QPSK / 16QAM / 64QAM / 256QAM)
  - Code rate
  - Number of allocated PRBs
  - Number of symbols
  - MIMO layers
  - Overhead (DMRS, PTRS, control)
- Provides **theoretical peak throughput**
- Useful for:
  - Scheduler validation
  - KPI cross-checks
  - Link adaptation analysis

---

## 📘 3GPP References

The calculation logic is aligned with the following specifications:

- **3GPP TS 38.214**
  - Section 5.1.3 (DL-SCH TBS determination)
  - Section 6.1.4 (UL-SCH TBS determination)
- **3GPP TS 38.212**
  - Channel coding and rate matching
- **3GPP TS 38.211**
  - Physical resource mapping

---

## 🧮 Transport Block Size (TBS) Calculation Overview

The TBS is derived using the following high-level steps:

1. **Determine available REs per PRB**
   - Exclude DMRS, PTRS, and other overhead
2. **Compute number of information bits**
   - N_info = N_RE × Qm × R × v
  Where:
  - `N_RE` = Number of usable resource elements
  - `Qm` = Modulation order
  - `R` = Target code rate
  - `v` = Number of MIMO layers
3. **Apply TBS rounding rules**
- As defined in 38.214 tables and procedures

---

## 📈 Throughput Estimation

### Formula

The expected throughput is calculated as:
Throughput (bps) =
(TBS × Number of TBs per slot × Slots per second)


Where:
- Slots per second depends on numerology (μ)
- TBs per slot depends on scheduling and layers

### Example

**Assumptions:**
- Numerology: μ = 1 (30 kHz)
- PRBs: 100
- Modulation: 256QAM (Qm = 8)
- Code rate: 0.93
- Layers: 4
- Symbols: 12

➡️ Output:
- **TBS per slot** ≈ X bits  
- **Estimated DL throughput** ≈ Y Mbps

*(Exact values depend on overhead configuration.)*

---

## 🛠️ Inputs Supported

| Parameter        | Description                         |
|------------------|-------------------------------------|
| PRBs             | Allocated physical resource blocks  |
| Numerology (μ)   | Subcarrier spacing factor           |
| Modulation (Qm)  | Bits per symbol                     |
| Code Rate (R)    | Target coding rate                  |
| Layers           | MIMO layers                         |
| Symbols          | Scheduled symbols per slot          |
| Overhead         | DMRS / PTRS / Control               |

---

## 🎯 Use Cases

- Validate **scheduler output vs expected throughput**
- Debug **low throughput issues**
- Cross-check **MAC KPIs**
- Support **link adaptation tuning**
- Interview preparation for **5G NR L2 roles**

---

## ⚠️ Notes & Limitations

- This tool calculates **theoretical throughput**
- Does **not** account for:
  - HARQ retransmissions
  - BLER
  - RLC/PDCP overhead
  - RF impairments
- Intended for **analysis and validation**, not live KPI replacement

---

## 🚀 Future Enhancements

- HARQ efficiency modeling
- BLER-based throughput adjustment
- CA / BWP support
- CSI-based MCS selection
- GUI / Web-based calculator

---

## 👤 Author

**Devendra Velpucharla**  
5G NR L2 (MAC/RLC) Developer  
Focus areas: nFAPI, DU/RU integration, scheduling & performance optimization

---

## 📄 License

This project is released under the **MIT License**.

