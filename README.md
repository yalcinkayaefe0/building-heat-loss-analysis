# Building Heat Loss Analysis
### Residential Thermal Performance & Insulation Optimization

1D steady-state heat loss analysis of a single-story detached house in Eskişehir, Turkey. The study evaluates two envelope configurations (non-insulated baseline vs. insulated), quantifies energy savings, and estimates investment payback period based on real meteorological and market data.

**Course:** ME 356 – Heat Transfer | Eskişehir Osmangazi University  
**Submitted:** March 2026

---

## Key Results

| | Non-Insulated | Insulated | Reduction |
|---|---|---|---|
| Peak Heat Load | 13.49 kW | 5.47 kW | **↓59%** |
| Annual Energy | 23,353 kWh/yr | 9,479 kWh/yr | ↓59% |
| Gas Consumption | 2,485 m³/yr | 1,009 m³/yr | ↓59% |
| Annual Cost | 31,882 TL/yr | 12,945 TL/yr | ↓59% |

**Annual savings:** 18,937 TL/year  
**Total investment:** 156,272 TL (insulation + glazing + boiler + labour)  
**Payback period:** 8.25 years

---

## Building Parameters

| Parameter | Value |
|---|---|
| Location | Eskişehir, Turkey |
| Climate Zone | TS 825 Zone 3 |
| Net Floor Area | 111.6 m² |
| Interior Volume | 290.2 m³ |
| Design ΔT | 32 °C (Ti = 20 °C, To = −12 °C) |
| HDD (6-yr avg) | 2,309 °C·day (MGM 2019–2025) |

---

## Methodology

### Heat Transfer Model
- **1D steady-state conduction** through multi-layer envelope components
- Overall U-value per component: U = 1 / R''_eqv
- Surface resistances per TS 825 Table 1: R''_si = 0.13, R''_se = 0.04 m²K/W
- **Infiltration heat loss:** Q_inf = 0.33 × ACH × V × ΔT

### Annual Energy Estimation
- **Heating Degree-Days (HDD) method:** E_annual = (Q_total × 24 × HDD) / ΔT
- HDD averaged over 6 years (2019–2025) from Turkish Meteorological Service (MGM)
- Boiler efficiency: η = 98% (Demirdöküm Vintomix 18/24 kW condensing)
- Natural gas LHV: H_u = 9.59 kWh/m³ (BOTAŞ spec: 34.56 MJ/m³)

### Insulation Optimization
Rock wool thickness evaluated at 4, 6, 8, and 10 cm against TS 825 Zone 3 limit (U_max = 0.57 W/m²K). **8 cm selected** for margin against −12 °C design temperature.

---

## Envelope Modifications (Insulated Model)

| Component | Modification | Result |
|---|---|---|
| Exterior Walls | 8 cm Dalmaçyalı SW035 Rock Wool (k = 0.035 W/m·K) | U: 2.099 → **0.362** W/m²K ✓ |
| Windows | Single → Double glazed (4-10-4 mm) | U: 5.556 → 2.780 W/m²K |
| Garage Door | 2 cm PU foam insulation | U: 5.882 → 1.493 W/m²K ✓ |
| Infiltration | ACH: 0.8 → 0.5 | Q_inf: 2,452 → 1,532 W |

> Note: Standard 4-10-4 double-glazed units (U = 2.78 W/m²K) still exceed the TS 825 Zone 3 limit (2.40 W/m²K). A 16 mm argon-filled low-e unit would achieve U = 1.92 W/m²K and fully comply.

---

## Tools & Standards

| | Detail |
|---|---|
| **Standards** | TS 825 (Turkish thermal insulation standard), ISO 6946 |
| **Meteorological data** | MGM (Turkish State Meteorological Service) |
| **Gas pricing** | ESGAZ residential Tier-1 rates (2026) |
| **Calculations** | Formula-based Excel workbook (parametric, fully linked) |
| **Reference** | Incropera et al., *Fundamentals of Heat and Mass Transfer*, 7th ed. |

---

## Files

| File | Description |
|---|---|
| [`heat_project01_v12.pdf`](heat_project01_v12.pdf) | Full report: methodology, U-value tables, results, economic analysis, sensitivity study |
| [`heat_transfer_analysis.xlsx`](heat_transfer_analysis.xlsx) | Parametric Excel workbook: INPUTS sheet drives all U-value, heat loss, and cost calculations |
