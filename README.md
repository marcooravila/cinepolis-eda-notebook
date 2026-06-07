# Cinépolis · Commercial Profitability Analysis by Theater Format
**Real margin visibility across 18 complexes through format-level cost normalization, SPH gap detection, and unified BI reporting**

## Business Problem

Cinépolis is Mexico's largest cinema chain, operating 18 complexes in the national circuit across 5 room formats (VIP, IMAX, 4DX, MacroXE, Traditional), with ~$3.87B MXN in annual consolidated revenue from box office and concessions.

The Corporate BI team at the Morelia headquarters detected a persistent negative deviation in three operating regions (Occidente, Centro-Norte, Sureste) against their consolidated margin targets, despite national average occupancy holding at 63.2%. Monthly reports from regional managers could not explain the gap — occupancy metrics looked normal, but contribution margin per visit kept missing budget.

The structural root cause: revenue and occupancy were tracked at the complex level, while the margin impact of room format mix and concession SPH was never isolated. A complex reporting 72% occupancy in Traditional rooms was deemed healthy, even when its contribution margin per visit was 47.9% below the VIP benchmark. Format mix and genre-driven SPH variation were invisible in the existing reporting structure.

## Approach

- Built a star schema DWH (4 dimensions: Complexes, Formats, Films, Calendar · 1 central fact table: Commercial Sales) on Azure Synapse Analytics, fed by daily ETL pipelines from Vista Cloud (OCAPI) and Vista Concessions via Azure Data Factory
- Used **Cinépolis VIP Antara** (ops efficiency factor: 1.08x) as the benchmark to calibrate the SPH gap model; any complex deviating more than −5pp vs its format benchmark was flagged for operational review
- Normalized all KPIs per visit rather than per room to enable cross-format comparability — a VIP room with 54% occupancy generates more margin per visit than a Traditional room at 72%
- Calculated the SPH gap by genre for the first time — a variable absent from all prior programming and concession planning decisions

## Key Findings

| Finding | Detail |
|---|---|
| Complexes with critical SPH gap | 2 of 18 (Foco Rojo classification) |
| Galerías Guadalajara 2 | Real SPH: $109.8 MXN · Benchmark: $124.9 MXN · Gap: −12.1% · Uncaptured income: $5.7M MXN/year |
| Cinépolis Fundidora | Real SPH: $112.2 MXN · Benchmark: $124.9 MXN · Gap: −10.2% |
| Margin spread by format | VIP: $530/visit · Traditional: $254/visit · 2.09x spread |
| Genre SPH range | Animation: $170.8 MXN · Documentary: $110.0 MXN · $60.8 MXN delta per visitor |
| Fantasy genre | Highest combined profile: $161.1 SPH + 94.9% occupancy — best candidate for IMAX/4DX assignment |

## Results

- **Highest-value lever identified**: +5pp occupancy in Traditional rooms = **+$98.1M MXN annually** — nearly 2x the impact of +10% SPH in VIP rooms (+$51.8M MXN), driven by 3.8x volume multiplier
- **Root cause isolated in Foco Rojo complexes**: normal occupancy + systematic low SPH over 12 months rules out content as the cause and points directly to suggestive selling strategy and combo mix at the concession counter
- **Genre as a concessions variable**: Animation and Fantasy consistently generate 11–28% above national SPH average, a variable not previously incorporated into programming or inventory planning decisions
- **Unified executive dashboard** in Power BI replaced fragmented regional reports, with 3-layer drill-down (national → region → complex) and automated SPH gap alerts when deviation exceeds −5% vs format benchmark

## Tech Stack

| Tool | Role |
|---|---|
| Python · Pandas · NumPy | Simulated dataset generation with real business logic · scenario simulation (Scenario A & B) |
| SQL · PostgreSQL · Azure Synapse | Star schema design · 4 dimensions · 1 fact table · columnstore index for parallel queries |
| Power BI · DAX | Executive dashboard · 3-layer drill-down · RLS by role · SPH gap KPIs · daily gateway refresh |
| Azure Data Factory | Incremental ETL pipeline · watermark-based load · control flag to prevent stale refreshes |
| Chart.js | Embedded interactive EDA notebook (self-contained HTML) |

## Project Structure

```
cinepolis-bi/
├── cinepolis_notebook.html        # Interactive EDA notebook (self-contained)
├── cinepolis_powerbi.html         # Power BI architecture: star schema, DAX, RLS, gateway
├── Cinepolis_Informe_Ejecutivo_2025.docx  # Executive report (Dirección General format)
├── data/
│   ├── fact_ventas.csv            # Central fact table · 348 rows · complejo × formato × mes
│   ├── dim_complejos.csv          # 18 complexes · region, city, tier
│   ├── dim_formatos.csv           # 5 room formats · capacity, base price, operating cost
│   ├── dim_peliculas.csv          # 12 films · genre, SPH factor, attraction factor
│   └── dim_calendario.csv         # 12 months · seasonality index, peak flag
└── README.md
```

> **Methodology note:** Dataset was generated synthetically using documented business logic from Vista Cloud transactional systems, Auth0 loyalty data, and Cinépolis operational benchmarks. KPI formulas, format cost structures, and SPH correlations reflect real industry parameters. Findings are analytically valid as a diagnostic framework.

## Live Demo
