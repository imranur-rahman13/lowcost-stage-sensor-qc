# How far can a low-cost ultrasonic stage sensor be trusted?

### A simulated evaluation against a USGS reference gauge, Marys River near Philomath, OR

> **The low-cost sensor in this project is simulated, not field data.** I took the real USGS 15-minute stage record as the "truth" and added the errors a cheap ultrasonic sensor typically makes. Because the true answer is known, I can measure exactly how well a simple quality-control (QC) pipeline works. This is a first test bench, not a new method.

## Question

If a cheap ultrasonic sensor measured river stage at this site, how large would its errors be, and how much of that error can a simple QC pipeline remove?

## Data

- **Reference stage:** USGS 14171000, Marys River near Philomath, OR. 15-minute gage height (parameter 00065, instantaneous series, statistic 00011), water year 2025 (1 Oct 2024 to 30 Sep 2025), downloaded with `dataretrieval` (`waterdata.get_continuous`, USGS Water Data API). 34,934 readings, all USGS "Approved". The USGS record itself has two gaps (14 h 45 min and 12 h 15 min). Stage ranged from 0.55 to 6.05 m (median 1.10 m).
- **Air temperature:** hourly 2 m air temperature for Corvallis, OR, from the Open-Meteo historical archive (8,760 hours, no gaps, -5.8 to 35.5 °C, mean 11.6 °C). Both datasets are in UTC; hourly temperature was interpolated to the 15-minute times.

## Method

**1. Simulated sensor.** The sensor hangs 0.5 m above the year's highest stage, so the distance to water ranged from 0.50 to 6.00 m (median 5.45 m). Four errors were added with a fixed random seed (42):
- **Temperature error.** Speed of sound is about 331.3 + 0.606 × T m/s. The sensor assumes 20 °C, so it over-reads distance in cold air and under-reads in warm air, by about 0.18% of the distance per °C.
- **Noise:** normal, standard deviation 1 cm (an assumption).
- **Spikes** in 0.5% of readings (181 seen): half lost echoes reading 0 m, half false echoes 0.3 to 1.5 m off.
- **Dropouts:** 15 short gaps (15 to 60 min) and 10 long gaps (1.25 to 24 h), 679 readings in total.

**2. QC pipeline.** It uses only what a real logger would have, never the USGS truth:
1. **Range check:** reject distances under 0.25 m (blind zone) or over 7.5 m (assumed sensor range).
2. **Temperature correction:** rescale each distance with the speed of sound at the measured air temperature.
3. **Spike check:** flag a reading more than 0.10 m from the median of itself and its two neighbours on each side. 0.10 m is ten times the noise, and a median follows a real rise or fall in the river.
4. **Gap rule:** fill gaps of 1 hour or less by straight-line interpolation; leave longer gaps empty, since a storm peak could be hidden inside.

**3. Scoring.** Bias, RMSE and maximum error against USGS, plus spikes detected and false alarms.

## Key figure

![Sensor distance error vs air temperature](figures/fig2_error_vs_temperature.png)

Raw errors follow the speed-of-sound theory line; after correction they sit around zero. Other figures: [raw vs truth, one week](figures/fig1_raw_vs_true_week.png), [after QC vs truth, same week](figures/fig3_qc_vs_true_week.png), [monthly bias](figures/fig4_monthly_bias.png).

## Findings

| Version | Bias (cm) | RMSE (cm) | Max error (cm) |
|---|---|---|---|
| Raw sensor | -5.34 | 28.23 | 599.86 |
| QC without temperature correction | -6.70 | 9.42 | 25.17 |
| Full QC | -0.01 | 0.99 | 4.30 |

- **Spikes:** all 181 were detected (91 by the range check, 90 by the spike check), with 0 false alarms.
- **Gaps:** 216 readings were filled by interpolation: the 181 removed spikes and 35 readings from short dropouts. 644 readings in long gaps were left empty. Data coverage went from 98.06% (raw) to 98.16% (after QC).
- **Temperature is the largest error source at this site.** With spikes removed but no temperature correction, the sensor reads 6.7 cm low on average: about 12 cm low in January (3.5 °C mean) and close to zero in July (20 °C). The error grows with distance, and the median distance here is 5.45 m.
- **The 1 cm full-QC result is a best case.** It uses the same temperature that created the error. When the correction uses a temperature that is too warm (for example, a sun-heated housing):

  | Temperature error | Bias (cm) | RMSE (cm) |
  |---|---|---|
  | 0 °C | -0.01 | 0.99 |
  | 1 °C | -0.89 | 1.35 |
  | 2 °C | -1.78 | 2.08 |
  | 5 °C | -4.43 | 4.67 |

  At this site, each 1 °C of temperature error costs about 0.9 cm of bias. Where and how temperature is measured matters as much as the correction itself.
- **Site suitability:** this river's 5.5 m annual stage range needs a sensor range of about 6 m, beyond what a typical JSN-SR04T (about 4.5 to 6 m) offers. A cheap sensor fits better on a smaller stream, or mounted closer to the water.

## Limitations

- **The sensor is simulated.** The error types and sizes (noise, spike rate, gap pattern) are my assumptions, not measured from a real device. Real sensors also drift, see beam-spread echoes from banks and bridges, and suffer from condensation and spider webs.
- **Temperature correction is idealised.** The same temperature series creates and corrects the error. Open-Meteo values are a modelled grid value for Corvallis, not a thermometer in the sound path.
- **One site and one year.** Spike-check settings that gave no false alarms here could flag real, very fast rises on a flashier stream.
- **USGS stage is treated as perfect truth,** although it has its own uncertainty and its own gaps. A few filled readings sit next to the USGS record's own 12 to 15 hour gaps, where the interpolation could span that gap.
- **The mount height was chosen with hindsight.** Placing the sensor 0.5 m above the year's highest stage uses knowledge a real installer would not have before the year began.

## Next steps

1. **Drift correction** using occasional manual staff-gauge readings, as a field technician would take.
2. **Neighbour check** against USGS 14170350 (Marys River above Woods Creek), to flag readings that disagree with a nearby station.
3. **Real data:** run the same pipeline on readings from my own ESP32 + JSN-SR04T logger, with a temperature probe inside the shaded sensor housing, checked against manual readings.

## Files

- `02_lowcost_sensor_qc.ipynb`: full notebook with code, explanations and figures
- `figures/`: the four figures
- `results/results_metrics.csv`: bias, RMSE and maximum error for each version
- `results/qc_timeseries.csv`: every 15-minute reading with true stage, temperature, raw and QC'd sensor values and QC flags

## How to run

Open the notebook in Google Colab and click **Runtime > Run all**. It installs `dataretrieval` and downloads both datasets, so no data files are needed. The random seed is fixed, so the simulated sensor is the same every run.

## About this project

Built by Imranur Rahman (BSc Agricultural Engineering, Sylhet Agricultural University) using library documentation and AI-assisted coding. I have gone through every line and can explain the choices and results. Earlier project: [Mississippi River streamflow trend](https://github.com/imranur-rahman13/mississippi-streamflow-trend).
