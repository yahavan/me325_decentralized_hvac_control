# ME325 Decentralised HVAC Control — Performance Statistics

## Simulation Overview

| Parameter | Value |
|---|---|
| Simulation period | 01 Jan – 31 Dec (full calendar year) |
| Timestep interval | 10 minutes |
| Total timesteps | 52,560 |
| Total simulation hours | 8,760 h |
| Occupied timesteps | 13,050 (24.8% of total) |
| Occupied hours definition | Mon–Fri, 08:00–18:00 |
| Location | Colombo, Sri Lanka |
| Building type | 5-zone commercial office |
| Cooling setpoint | 24 °C |
| CO₂ target | 800 ppm (controller) / 1,000 ppm (ASHRAE 62.1 limit) |
| Humidity comfort band | 40–60% RH (ASHRAE 55 optimal) |

---

## 1. Temperature Compliance

### 1.1 All-Hours Temperature Performance

| Zone | Use | Mean (°C) | Std (°C) | Within ±1 °C | Within ±2 °C | Time Above SP | Degree-Hours Above SP |
|---|---|---:|---:|---:|---:|---:|---:|
| Zone 1 | Open Office | 23.51 | 1.25 | 70.5% | 83.0% | 41.2% | 1,506 °C·h |
| Zone 2 | Private Offices | 23.64 | 0.97 | 75.3% | 89.4% | 36.9% | 1,179 °C·h |
| Zone 3 | Conference Room | 23.38 | 1.44 | 62.9% | 79.3% | 40.9% | 1,806 °C·h |
| Zone 4 | Server Room | 23.88 | 0.54 | 93.4% | 98.6% | 49.6% | 1,126 °C·h |
| Zone 5 | Reception | 23.60 | 1.05 | 74.1% | 87.4% | 39.6% | 1,253 °C·h |
| **Aggregate** | **All zones** | — | — | **75.3%** | **87.6%** | — | — |

### 1.2 Occupied-Hours Temperature Compliance (Mon–Fri 08:00–18:00)

| Zone | Use | Within ±1 °C (Occ) | Within ±2 °C (Occ) |
|---|---|---:|---:|
| Zone 1 | Open Office | 42.9% | 66.6% |
| Zone 2 | Private Offices | 50.6% | 73.1% |
| Zone 3 | Conference Room | 40.4% | 61.4% |
| Zone 4 | Server Room | 83.6% | 94.9% |
| Zone 5 | Reception | 49.3% | 71.1% |
| **Aggregate** | **All zones** | **53.4%** | **73.4%** |

**Key findings:**
- The Server Room (Zone 4) achieves the best temperature control at 94.9% compliance (±2 °C, occupied hours), benefiting from low, stable occupancy and dedicated higher airflow capacity.
- The Conference Room (Zone 3) shows the most variation (σ = 1.44 °C) due to highly variable occupancy (3–20 people), achieving only 61.4% compliance during occupied hours.
- Across all zones, the system maintains temperature within ±2 °C of setpoint for **73.4%** of occupied time and **87.6%** of all time.

---

## 2. Indoor Air Quality — CO₂ Compliance

### 2.1 All-Hours CO₂ Performance

| Zone | Use | Mean (ppm) | Peak (ppm) | Below 800 ppm | Below 1,000 ppm | Longest Exceedance >1,000 ppm |
|---|---|---:|---:|---:|---:|---:|
| Zone 1 | Open Office | 718 | 1,879 | 73.7% | 99.0% | 7.3 h |
| Zone 2 | Private Offices | 629 | 2,098 | 98.3% | 99.9% | 7.8 h |
| Zone 3 | Conference Room | 840 | 3,161 | 44.9% | 79.3% | 38.0 h |
| Zone 4 | Server Room | 438 | 515 | 100.0% | 100.0% | 0.0 h |
| Zone 5 | Reception | 649 | 1,782 | 93.2% | 99.9% | 7.5 h |
| **Aggregate** | **All zones** | — | — | **82.0%** | **95.6%** | — |

### 2.2 Occupied-Hours CO₂ Compliance

| Zone | Use | Below 800 ppm (Occ) | Status |
|---|---|---:|---|
| Zone 1 | Open Office | 87.9% | ✓ Pass |
| Zone 2 | Private Offices | 99.8% | ✓ Pass |
| Zone 3 | Conference Room | 64.6% | ✗ Fail |
| Zone 4 | Server Room | 100.0% | ✓ Pass |
| Zone 5 | Reception | 98.5% | ✓ Pass |
| **Aggregate** | **All zones** | **90.2%** | **✓ Pass** |

**Key findings:**
- The aggregate occupied-hours CO₂ compliance (**90.2%** below 800 ppm) meets the ≥85% target.
- The Conference Room (Zone 3) is the weakest performer at 64.6%, driven by large transient occupancy spikes (up to 20 people) that overwhelm the ventilation capacity, producing a peak of 3,161 ppm and a maximum continuous exceedance of 38 hours above 1,000 ppm.
- Four of five zones individually pass the 800 ppm occupied-hours target.

---

## 3. Humidity Compliance

### 3.1 Relative Humidity Performance (All Hours)

| Zone | Use | Mean RH (%) | Min RH (%) | Max RH (%) | In 40–60% Band | Below 40% | Above 60% |
|---|---|---:|---:|---:|---:|---:|---:|
| Zone 1 | Open Office | 63.4 | 10.4 | 91.1 | 26.4% | 0.3% | 73.3% |
| Zone 2 | Private Offices | 63.2 | 9.0 | 100.0 | 24.2% | 0.3% | 75.5% |
| Zone 3 | Conference Room | 66.1 | 11.3 | 100.0 | 23.5% | 0.2% | 76.3% |
| Zone 4 | Server Room | 53.7 | 8.4 | 77.8 | 95.8% | 0.3% | 3.9% |
| Zone 5 | Reception | 63.1 | 11.9 | 92.0 | 26.8% | 0.2% | 72.9% |
| **Aggregate** | **All zones** | — | — | — | **39.4%** | — | — |

**Key findings:**
- The aggregate humidity compliance is **39.4%** within the ASHRAE 55 optimal 40–60% band, which falls short of the 80% target.
- The dominant issue is **excess humidity** (>60% RH) rather than dryness, consistent with Colombo's tropical maritime climate. Zones 1–3 and 5 spend 72–76% of the time above 60% RH.
- The Server Room (Zone 4) achieves excellent humidity control (95.8% in band), benefiting from its lower RH setpoint (50%) and continuous airflow.
- The HVAC system uses AHU supply air temperature (SAT) lowering as the primary dehumidification mechanism (SAT drops to 12 °C for 30.5% of the simulation), but this is insufficient for the high ambient moisture loads in Colombo.

---

## 4. Airflow & System Utilisation

### 4.1 VAV Terminal Airflow Utilisation

| Zone | Use | Mean Flow (kg/s) | Max Capacity (kg/s) | Avg Utilisation | Saturated (at max) | At Zero Flow |
|---|---|---:|---:|---:|---:|---:|
| Zone 1 | Open Office | 0.1398 | 0.60 | 23.3% | 1.5% | 21.7% |
| Zone 2 | Private Offices | 0.0946 | 0.42 | 22.5% | 2.4% | 22.3% |
| Zone 3 | Conference Room | 0.1486 | 0.66 | 22.5% | 3.4% | 28.3% |
| Zone 4 | Server Room | 0.2531 | 0.72 | 35.2% | 0.0% | 0.0% |
| Zone 5 | Reception | 0.1062 | 0.42 | 25.3% | 3.1% | 22.2% |

### 4.2 AHU System Performance

| Parameter | Value |
|---|---|
| Mean supply air temperature (SAT) | 13.37 °C |
| SAT standard deviation | ±0.51 °C |
| SAT range | 12.00–14.00 °C |
| Time at 12 °C (humidity override) | 30.5% |
| Time at 14 °C (normal cooling) | 27.2% |
| Time in 13–14 °C band | 42.3% |
| Mean outdoor air flow | 0.6951 kg/s |
| Max outdoor air flow | 2.6212 kg/s |
| Mean total supply flow (all zones) | 0.7423 kg/s |

**Key findings:**
- Average utilisation across all zones is moderate (22–35%), indicating the system has adequate installed capacity.
- Saturation events (airflow at maximum capacity) are rare (0–3.4%), suggesting the VAV terminals are appropriately sized.
- The Server Room operates continuously (0% zero-flow time) while other zones correctly shut down during unoccupied periods (21–28% zero-flow time).

---

## 5. Overall Performance Scorecard

Scoring methodology: **Temperature 40% + CO₂ 35% + Humidity 25%** (occupied hours for T and CO₂; all hours for RH).

### 5.1 Per-Zone Scores and Grades

| Zone | Use | Temperature (±2 °C, Occ) | CO₂ (<800 ppm, Occ) | Humidity (40–60%) | Weighted Score | Grade |
|---|---|---:|---:|---:|---:|---|
| Zone 1 | Open Office | 66.6% | 87.9% | 26.4% | **64.0%** | C |
| Zone 2 | Private Offices | 73.1% | 99.8% | 24.2% | **70.2%** | C |
| Zone 3 | Conference Room | 61.4% | 64.6% | 23.5% | **53.0%** | D |
| Zone 4 | Server Room | 94.9% | 100.0% | 95.8% | **96.9%** | A |
| Zone 5 | Reception | 71.1% | 98.5% | 26.8% | **69.6%** | C |

| | |
|---|---|
| **Overall System Score** | **70.8%** |
| **Overall Grade** | **C** |

Grade key: **A** ≥ 90% · **B** ≥ 75% · **C** ≥ 60% · **D** < 60%

### 5.2 Aggregate Compliance Summary

| KPI | Metric | Result | Target | Status |
|---|---|---:|---:|---|
| Temperature ±2 °C (occupied hours) | All zones combined | 73.4% | ≥90% | ⚠ Below target |
| CO₂ below 800 ppm (occupied hours) | All zones combined | 90.2% | ≥85% | ✅ **PASS** |
| CO₂ below 1,000 ppm (all hours) | ASHRAE 62.1 limit | 95.6% | ≥99% | ⚠ Below target |
| Humidity 40–60% (all hours) | ASHRAE 55 optimal | 39.4% | ≥80% | ❌ Below target |

---

## 6. Summary

The decentralised PI-based HVAC control system achieves an **overall score of 70.8% (Grade C)** across the five-zone commercial office building in Colombo, Sri Lanka over a full-year simulation.

**Strengths:**
- **CO₂ control** is the system's strongest capability, with 90.2% of occupied time below the 800 ppm target — meeting the ≥85% pass threshold.
- The **Server Room** achieves Grade A (96.9%) across all metrics, demonstrating the controller works excellently for zones with stable, predictable loads.
- VAV terminal sizing is adequate, with saturation events below 3.5% for all zones.

**Weaknesses:**
- **Humidity control** is the primary limitation (39.4% vs. 80% target), driven by Colombo's tropical climate and the reliance on SAT-based dehumidification alone.
- **Temperature compliance** during occupied hours (73.4%) falls below the 90% target, largely due to the Conference Room's high occupancy variability.
- The **Conference Room** (Zone 3, Grade D) is the weakest-performing zone due to occupancy spikes of up to 20 people driving both temperature and CO₂ excursions.

**Recommendations for improvement:**
1. Add dedicated dehumidification capacity (e.g., desiccant wheel or reheat coil) for tropical climates.
2. Implement predictive occupancy-based pre-conditioning for the Conference Room.
3. Consider adaptive PI gain scheduling for zones with highly variable loads.
