Welcome to the Energy Management wiki!

# Electricity rate ❘ control
<img width="587" height="461" alt="electricity_rate" src="https://github.com/user-attachments/assets/772b6650-9a4f-4dd1-a0e4-a855b3fc2202" />

**Dependency**: [apexcharts-card](https://github.com/RomRider/apexcharts-card), [card-mod](https://github.com/thomasloven/lovelace-card-mod)

<details>
<summary>Code</summary>

_Change entities in following snippet accordingly (if needed)_ 😉
```
type: custom:apexcharts-card
header:
  show: true
  title: Electricity rate
  show_states: true
  colorize_states: true
  standard_format: false
graph_span: 48h
span:
  start: hour
  offset: "-24h"
now:
  show: true
color_list:
  - grey
  - var(--accent-color)
  - var(--energy-battery-in-color)
apex_config:
  grid:
    show: false
  tooltip:
    enabled: true
    shared: true
    followCursor: true
  legend:
    show: false
  xaxis:
    axisTicks:
      show: false
    axisBorder:
      show: false
    tooltip:
      enabled: false
yaxis:
  - id: left
  - id: right
    min: 0
    max: 100
    opposite: true
    decimals: 0
all_series_config:
  type: line
  stroke_width: 1.5
  float_precision: 2
  show:
    extremas: true
series:
  - entity: sensor.energy_management_cost_rate
    name: Rate
    yaxis_id: left
    extend_to: false
    show:
      in_header: false
    group_by:
      func: last
      duration: 1m
    data_generator: >
      let r = 1000 * 60 * 15; let n = new Date(Math.floor(Date.now() / r) *
      r).getTime(); return Object.keys(entity.attributes).filter(k => new
      Date(k).getTime() >= n).map(k => {
        return [new Date(k).getTime(), entity.attributes[k]];
      });
  - entity: sensor.energy_management_cost_rate
    name: Rate
    yaxis_id: left
    extend_to: now
    show:
      in_header: raw
      name_in_header: false
    group_by:
      func: last
      duration: 1m
  - entity: sensor.energy_management_battery
    name: Control ❘ optimization
    yaxis_id: right
    stroke_width: 1
    show:
      in_header: raw
      name_in_header: false
      extremas: false
    group_by:
      func: last
      duration: 1m
    data_generator: |
      let n = Date.now();
      return Object.keys(entity.attributes).map(k => {
        let t = new Date(k).getTime();
        return [t < n ? n : t, entity.attributes[k]];
      });
card_mod:
  style:
    .: |
      .apexcharts-tooltip, .apexcharts-xaxistooltip {
        border: 0 !important;
        border-radius: 4px !important;
        box-shadow: 0px 0px 8px 4px rgba(10, 10, 10, .2) !important;
      }
      .apexcharts-tooltip.apexcharts-active, .apexcharts-xaxistooltip.apexcharts-active {
        opacity: 1 !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-title, .apexcharts-tooltip .apexcharts-tooltip-text, .apexcharts-xaxistooltip .apexcharts-xaxistooltip-text {
        font-family: var(--ha-font-family-body) !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-title {
        padding: 10px 10px 0px 10px !important;
        background: var(--ha-card-background, var(--card-background-color, #fff)) !important;
        border-bottom: 0 !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-series-group {
        padding-bottom: 10px !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-y-group {
        padding: 0 !important;
      }
```
</details>

# Electricity costs
<img width="587" height="286" alt="electricity_costs" src="https://github.com/user-attachments/assets/1b817452-719b-4ad7-891d-456af6f644ba" />

**Dependency**: [apexcharts-card](https://github.com/RomRider/apexcharts-card), [card-mod](https://github.com/thomasloven/lovelace-card-mod)

<details>
<summary>Code</summary>

_Change entities in following snippet accordingly (if needed)_ 😉
```
type: custom:apexcharts-card
header:
  show: true
  title: Electricity costs
  standard_format: false
  floating: false
apex_config:
  chart:
    height: 176px
  grid:
    #show: false
    borderColor: "rgba(0,0,0,0)"
  xaxis:
    tooltip:
      enabled: false
  legend:
    show: false
graph_span: 7d
span:
  end: day
yaxis:
  - id: cost
    show: true
  - id: rate
    show: true
    opposite: true
series:
  - entity: sensor.energy_management_cost_today
    type: column
    yaxis_id: cost
    name: Cost
    color: var(--accent-color)
    group_by:
      func: last
      duration: 1d
    show:
      datalabels: true
  - entity: sensor.energy_management_cost_rate_today
    yaxis_id: rate
    name: Rate
    extend_to: false
    stroke_width: 2
    stroke_dash: 5
    color: gray
    group_by:
      func: last
      duration: 1d
card_mod:
  style:
    .: |
      .apexcharts-tooltip, .apexcharts-xaxistooltip {
        border: 0 !important;
        border-radius: 4px !important;
        box-shadow: 0px 0px 8px 4px rgba(10, 10, 10, .2) !important;
      }
      .apexcharts-tooltip.apexcharts-active, .apexcharts-xaxistooltip.apexcharts-active {
        opacity: 1 !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-title, .apexcharts-tooltip .apexcharts-tooltip-text, .apexcharts-xaxistooltip .apexcharts-xaxistooltip-text {
        font-family: var(--ha-font-family-body) !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-title {
        padding: 10px 10px 0px 10px !important;
        background: var(--ha-card-background, var(--card-background-color, #fff)) !important;
        border-bottom: 0 !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-series-group {
        padding-bottom: 10px !important;
      }
      .apexcharts-tooltip .apexcharts-tooltip-y-group {
        padding: 0 !important;
      }
```
</details>