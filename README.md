# Decentralized HVAC Control for a Multi-Zone Building

Python controllers running in closed loop with an EnergyPlus model of a five-zone office in Colombo, Sri Lanka. Each zone regulates itself using only its own sensors, and a lightweight coordinator manages the shared air handling unit (AHU).

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![EnergyPlus](https://img.shields.io/badge/EnergyPlus-25.2-2E7D32)

ME325 Mechanical Engineering Group Project, University of Peradeniya, 2026.
[Final report](docs/ME325_Project_Report_final.pdf) | [Poster](docs/final_poster.png)

## Highlights

- **Decentralized control:** five independent PI controllers with anti-windup and time-of-day gain scheduling. No zone can see another zone's data.
- **AHU coordination:** simple rules set the supply air temperature and the outdoor air flow (demand-controlled ventilation based on CO₂).
- **Full-year co-simulation:** 52,560 ten-minute timesteps through the EnergyPlus Python API, completing in under a minute.
- **Varying occupancy:** each zone's peak headcount is redrawn at random every simulated day.
- **Analysis tools:** a terminal report, Matplotlib figures and a browser dashboard with playback.

## How it works

```mermaid
flowchart TB
    EP["EnergyPlus<br/>5-zone building + Colombo weather"]
    subgraph L1["Level 1: independent zone controllers"]
        Z1["Zone 1<br/>Open Office"]
        Z2["Zone 2<br/>Private Offices"]
        Z3["Zone 3<br/>Conference Room"]
        Z4["Zone 4<br/>Server Room"]
        Z5["Zone 5<br/>Reception"]
    end
    AHU["Level 2: AHU coordinator"]
    EP -->|"own temperature, humidity, CO₂"| L1
    L1 -->|"airflow and supply temperature requests"| AHU
    L1 -->|"zone airflow, cooling setpoint"| EP
    AHU -->|"supply air temperature, outdoor air flow"| EP
```

At every timestep, `main.py` reads the sensors, runs the five zone controllers, runs the coordinator, writes the actuator commands back to EnergyPlus and logs the result.

**Zone controller**

- A PI law sets supply airflow from the temperature error (setpoint 24 °C), limited to the terminal's capacity.
- The integrator freezes when airflow saturates, which prevents windup.
- Gains rise before the 08:00 arrival surge and drop at night and on weekends.
- When humidity is more than 5 points above target, the zone asks for colder supply air, from 14 °C down to 12 °C.
- The server room uses constant gains and never drops below 30% of its maximum airflow.

**AHU coordinator**

- Supply air temperature follows the most demanding zone, then is raised by up to 2 °C if the building is being overcooled.
- The outdoor air fraction scales with the highest zone CO₂ level, between 15% and 100%.

## Results

Annual simulation, compared with the project targets:

| Metric | Result | Target | Met |
|---|---:|---:|:---:|
| CO₂ below 800 ppm, occupied hours | 90.2% | ≥ 85% | Yes |
| CO₂ below 1,000 ppm, all hours | 95.6% | ≥ 99% | No |
| Temperature within ±2 °C, occupied hours | 73.4% | ≥ 90% | No |
| Relative humidity 40 to 60%, all hours | 39.4% | ≥ 80% | No |

| Zone | Temperature within ±2 °C (occupied) | CO₂ below 800 ppm (occupied) | Humidity 40 to 60% (all hours) |
|---|---:|---:|---:|
| 1. Open Office | 66.6% | 87.9% | 26.4% |
| 2. Private Offices | 73.1% | 99.8% | 24.2% |
| 3. Conference Room | 61.4% | 64.6% | 23.5% |
| 4. Server Room | 94.9% | 100.0% | 95.8% |
| 5. Reception | 71.1% | 98.5% | 26.8% |

- **Best:** the server room, which has a steady load and continuous airflow.
- **Hardest:** the conference room, where daily peak occupancy varies from 3 to 20 people.
- **Main limitation:** humidity. Lowering the supply air temperature alone could not remove enough moisture in Colombo's climate.

> **Note on occupied hours:** these figures match the final report. The analysis scripts skip the last timestep of each hour because of how EnergyPlus writes its timestamps. Counting every occupied timestep gives 71.3% for temperature and 91.0% for CO₂, and no target result changes.

## Getting started

You need Python 3.11 or newer. The building model targets EnergyPlus 25.2, which the `pyenergyplus-lbnl` package includes, so no separate EnergyPlus install is required.

```bash
git clone https://github.com/yahavan/me325_decentralized_hvac_control.git
cd me325_decentralized_hvac_control

python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS or Linux

pip install -r requirements.txt
pip install pandas matplotlib pyenergyplus-lbnl==25.2.0
```

Run the simulation from the project root:

```bash
python main.py
```

This writes `out/control_log.csv`. The EnergyPlus outputs in `out/` take about 250 MB. Then explore the results:

| Command | What it does |
|---|---|
| `python analyse_results.py` | Prints a performance report |
| `python results_summary.py` | Shows four summary figures and saves them to `out/` |
| `python visualize.py` | Plots one month of temperature, humidity and CO₂ |
| `python visualize_week.py` | Plots a single week in detail |

For the dashboard, run `python -m http.server 8000`, open <http://localhost:8000/dashboard.html> and load the log. It needs an internet connection for Chart.js.

Occupancy is random and unseeded, so results change slightly between runs. For repeatable runs, call `random.seed()` at the start of `main()`.

## Project structure

```text
main.py                  Simulation driver and control loop
config.py                Zone settings, PI gains and limits
occupancy.py             Daily random occupancy
controllers/
  zone_controller.py     Shared PI controller
  zone1.py ... zone5.py  Per-zone controllers (zone4.py has the server room rules)
  ahu.py                 AHU coordinator
estimation/ekf.py        Extended Kalman Filter scaffold (not active)
model/                   EnergyPlus models and Colombo weather file
analyse_results.py       Terminal report
results_summary.py       Summary figures
visualize*.py            Monthly and weekly plots
dashboard.html           Interactive dashboard
docs/                    Report, poster and presentation
```

To change setpoints, gains or occupancy ranges, edit `config.py`. To give a zone its own behaviour, override `step()` in its controller file, as `zone4.py` does.

## Limitations and next steps

- **The Extended Kalman Filter is not implemented.** Its structure and equations are defined, but the predict and update steps are stubs. All results come from PI control only.
- **No energy or baseline comparison.** The project does not measure energy savings against a conventional controller.
- **Cooling coil sizing needs review.** EnergyPlus completes without severe errors but repeatedly warns that airflow is low for the coil's rated capacity, so treat coil-level results with caution.
- **Simulation only.** The controllers have not been tested on hardware.

Next steps are completing the EKF, adding dedicated dehumidification, pre-conditioning the conference room before meetings, and exploring model predictive control.

## Team

**Team Ventus**, Department of Mechanical Engineering, University of Peradeniya

- Sudusinghe V.A.
- Thinujan T.
- Yahavan M.

Supervised by Dr. D.H.S. Maithripala.
