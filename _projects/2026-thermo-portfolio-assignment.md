---
layout: project
title: Automotive Air-Conditioning Refrigerant Conversion
description: R-134a Baseline and Conversion to R-1234yf
technologies:
  - Excel
  - PDF editting
featured: true
image: /assets/images/refrigerant-comparison.png
imagealt: Bar chart of percentage changes in refrigeration system performance after conversion to R-1234yf
---

<style>
article.project img.project-hero {
  width: 100%;
  height: auto;
  max-height: none;
  aspect-ratio: auto;
  object-fit: contain;
}
</style>

## Project overview

This MAE 2210 thermodynamics assignment evaluates the conversion of an automotive vapor-compression air conditioning system from R-134a to R-1234yf. The goal is to maintain the same cooling capacity and saturation temperatures while identifying changes in refrigerant flow, compressor requirements and system performance.

## Design requirements and assumptions

| Parameter | Value |
|---|---:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5 °C |
| Condenser saturation temperature | 50 °C |
| Compressor isentropic efficiency | 0.75 |
| Suction superheat | 0 K |
| Liquid subcooling | 0 K |

This analysis assumes steady state operation, negligible pressure losses and changes in kinetic and potential energy, saturated vapor at the compressor inlet, saturated liquid at the condenser outlet, and isenthalpic expansion.

The cycle follows states 1 → 2 → 3 → 4 → 1: compression, condensation, expansion and evaporation.

## Part A — Operating pressures

The supplied R-1234yf workbook's Temperature Table gives the following saturation pressures directly at the specified temperatures:

- At 5 °C: P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5 °C) = **3.73075 bar** absolute.
- At 50°C: P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50 °C) = **13.023 bar** absolute.
- Pressure ratio = P<sub>2</sub>/P<sub>1</sub> = 13.023/3.73075 = **3.4907**.

The R-134a baseline pressure ratio is 3.64.

## Part B — Thermodynamic state calculations

The saturation-temperature table contains rows at both 5 °C and 50 °C, so no further temperature interpolation is required for the saturation properties.

### State 1: Compressor inlet

At 5 °C, saturated vapor:

- h<sub>1</sub> = 366.52 kJ/kg
- s<sub>1</sub> = 1.5987 kJ/(kg·K)
- v<sub>1</sub> = 0.048235 m³/kg

### State 3: Condenser outlet

At 50 °C, saturated liquid:

- h<sub>3</sub> = 269.85 kJ/kg

### State 4: Expansion valve outlet

Throttling is isenthalpic, so h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg.

At 5 °C, h<sub>f</sub> = 206.51 kJ/kg and h<sub>g</sub> = 366.52 kJ/kg.
Linear interpolation between saturated liquid and saturated vapor gives the vapor mass fraction:

x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>)/(h<sub>g</sub> − h<sub>f</sub>)

= (269.85 − 206.51)/(366.52 − 206.51)

= **0.39585**.

Making state 4 a two phase mixture.

### State 2s: Isentropic compressor outlet

At 50 °C and 13.023 bar, the supplied table gives:

- s<sub>f</sub> = 1.2312 kJ/(kg·K)
- s<sub>g</sub> = 1.6092 kJ/(kg·K)
- h<sub>f</sub> = 269.85 kJ/kg
- h<sub>g</sub> = 391.98 kJ/kg

For isentropic compression, s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K).

Because s<sub>f</sub> &lt; s<sub>2s</sub> &lt; s<sub>g</sub>, the ideal outlet lies within the saturation dome, not in the superheated region.

The quality is obtained by linear interpolation in entropy:

x<sub>2s</sub> = (1.5987 − 1.2312)/(1.6092 − 1.2312) = 0.972222.

Interpolating enthalpy using this quality:

h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub>(h<sub>g</sub> − h<sub>f</sub>)

= 269.85 + 0.972222(391.98 − 269.85)

= **388.5875 kJ/kg**.

### State 2: Actual compressor outlet

Using the compressor isentropic efficiency:

η<sub>c</sub> = (h<sub>2s</sub> − h<sub>1</sub>)/(h<sub>2</sub> − h<sub>1</sub>)

h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>)/η<sub>c</sub>

= 366.52 + (388.5875 − 366.52)/0.75

= **395.9433 kJ/kg**.

Because h<sub>2</sub> exceeds the saturated-vapor enthalpy of 391.98 kJ/kg at the condenser pressure, the actual discharge is superheated.

### R-1234yf state table

| State | P (bar abs) | Temperature / phase | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) |
|---|---:|---|---:|---:|---:|
| 1 | 3.73075 | 5 °C, saturated vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | 50 °C, mixture (x = 0.97222) | 388.5875 | 1.5987 | — |
| 2 | 13.023 | Superheated vapor | 395.9433 | — | — |
| 3 | 13.023 | 50 °C, saturated liquid | 269.85 | — | — |
| 4 | 3.73075 | 5 °C, mixture (x = 0.39585) | 269.85 | — | — |

Dashes denote properties not needed for the required performance calculations for the assignment.

## Part C — System performance

### Refrigeration effect

q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 − 269.85 = **96.67 kJ/kg**.

### Refrigerant mass flow rate

ṁ = Q̇<sub>e</sub>/q<sub>e</sub> = 6.50/96.67 = **0.067239 kg/s**.

### Compressor power

Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>)

= 0.067239(395.9433 − 366.52) = **1.9784 kW**.

### Cooling coefficient of performance

COP = Q̇<sub>e</sub>/Ẇ<sub>c</sub> = 6.50/1.9784 = **3.2855**.

### Condenser heat rejection

Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 + 1.9784 = **8.4784 kW**.

### Compressor inlet volumetric flow

V̇<sub>1</sub> = ṁv<sub>1</sub> = 0.067239 × 0.048235 = 0.00324328 m³/s.

Converting to an hourly basis: 0.00324328 × 3600 = **11.6758 m³/h**.

## Part D — Comparison and engineering implications

The R-134a values below are the supplied baseline from the assignment. Percentage change was calculated using: 100 × (R-1234yf result − R-134a result)/R-134a result. Calculations retain the unrounded R-1234yf value and the percentages are approximate due to the baseline results being rounded.

**Questions 1, 2, 4, 5, 6, and 7:**

| Performance quantity | R-134a | R-1234yf | Change (%) |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0.0 |
| Evaporator pressure (bar abs) | 3.626 | 3.73075 | +2.9 |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.3 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2 |
| Mass flow rate (kg/s) | 0.05031 | 0.067239 | +33.6 |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.9433 | — |
| Compressor power (kW) | 1.79 | 1.9784 | +10.5 |
| Cooling COP | 3.63 | 3.2855 | −9.5 |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.3 |
| Inlet volume flow (m³/h) | 10.19 | 11.6758 | +14.6 |
| Pressure ratio | 3.64 | 3.4907 | −4.1 |

Absolute enthalpy values for the two refrigerants use different table reference conventions and should not be directly interpreted as a percentage change in performance.

For example, the mass-flow change is 100 × (0.067239 − 0.05031)/0.05031 = +33.65%.

The volumetric-flow change is 100 × (11.6758 − 10.19)/10.19 = +14.58%.

### 3. Compressor displacement

With equal compressor speed and volumetric efficiency, the displacement ratio equals the inlet volumetric flow ratio:

V<sub>d,yf</sub> / V<sub>d,134a</sub> = 11.6758/10.19 = 1.1458.

Therefore, the simplified analysis predicts a **14.6% increase in required compressor displacement**.

### 8. Engineering discussion

The R-1234yf cycle provides less cooling per kilogram of refrigerant. Therefore, to maintain the same 6.50 kW cooling capacity, it requires approximately 33.6% more mass flow. Despite its smaller inlet specific volume, its required compressor inlet volumetric flow is about 14.6% higher. At the same speed and volumetric efficiency, this implies a larger compressor displacement.

Compressor power also increases by about 10.5%, while COP decreases by approximately 9.5%. The condenser must reject about 0.188 kW more heat, which is an increase of approximately 2.3%. The evaporator pressure rises by 0.10475 bar and the condenser pressure falls by 0.166 bar so the pressure ratio decreases.

As a result, the expansion valve must must accommodate the greater mass flow and different pressure differential, fluid properties and outlet quality. Its capacity or control characteristics may therefore need to change. However, our calculation does not establish an exact valve size.
