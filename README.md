# Steenkoppies Groundwater Storage Monitor

An interactive dashboard for monitoring groundwater storage, rainfall,
evapotranspiration, and irrigation water use in the **Steenkoppies Dolomitic
Compartment**, South Africa.

**▶ Live dashboard:** https://mikev3003.github.io/steenkoppies-dashboard/

---

## Overview

The dashboard tracks the state of the Steenkoppies aquifer — a
dolomitic compartment used predominantly for irrigation — by combining
satellite-derived groundwater storage estimates with rainfall,
evapotranspiration, in-situ borehole records, and irrigation water-use
mapping.

It is intended as a monitoring and decision-support tool for the
Department of Water and Sanitation (DWS), Catchment Management Agencies,
and irrigators in the compartment.

## What it shows

- **Groundwater storage anomaly (GWSA)** — monthly, downscaled to 0.05°
  from NASA GLDAS/GRACE using a random-forest model driven by rainfall
  and evapotranspiration.
- **Observed groundwater levels** — measured water-level anomalies from
  the DWS monitoring borehole network, and a like-for-like validation of
  the satellite product against observed storage.
- **Precipitation and water balance** — monthly rainfall, cumulative
  rainfall departure (CRD), and surface-water flux versus net change in
  groundwater storage.
- **Irrigation monitoring** — annual net irrigation water use and per-field
  irrigation-intensity maps.
- **Alerts** — a log of critical groundwater and sustained-depletion events.

## Methods and sources

The dashboard reproduces and extends the methods published in:

- Viviers, C., van der Laan, M., Gaffoor, Z. & Dippenaar, M. (2024).
  *Downscaling GRACE groundwater storage anomalies.* Journal of
  Hydrology: Regional Studies, 54, 101879.
- Viviers, C. & van der Laan, M. (2025). *Assessing the use of remotely
  sensed surface water flux to estimate net groundwater storage change in
  an aquifer predominantly used for irrigation.* Agricultural Water
  Management, 316, 109592.

Input datasets: NASA GLDAS-2.2 / GRACE, CHIRPS precipitation, FAO WaPOR
evapotranspiration, and DWS groundwater level records.

## Notes

- The dashboard is a single self-contained HTML page; charts render via
  Plotly and all data is embedded.
- Satellite groundwater storage is published with a processing lag, so the
  groundwater panels may reflect an earlier month than the rainfall and
  evapotranspiration panels. Each panel is labelled with its most recent
  data.

## Irrigation water use – extending with WaPOR V3

WaPOR V2 ends in 2020/21. `gee/steenkoppies_wapor_v3_irrigation.ipynb` (Colab) computes the
annual precipitation deficit with WaPOR V3 and prints a `var V3 = {...}` block to paste into
`index.html`. The dashboard scales V3 to V2 over 2018/19–2020/21. The authorised (WARMS) volume
is set in the `AUTHORISED` block of the same script; while it is `null` the panel shows
"to be added".

## Credits

Developed for the **Water Research Observatory (WRO)**, Agricultural
Research Council — Natural Resources and Engineering (ARC-NRE).
