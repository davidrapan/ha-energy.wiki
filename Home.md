Welcome to the Energy Management wiki!

# Cost rate chart
<img width="497" height="391" alt="ha-energy_showcase_1" src="https://github.com/user-attachments/assets/130f05a9-37a3-4db0-be3d-d374ee4ce8af" />

**Dependency**: [apexcharts-card](https://github.com/RomRider/apexcharts-card), [card-mod](https://github.com/thomasloven/lovelace-card-mod)

<details>
  <summary>Code</summary>

  _Change entities in following snippet accordingly (if needed)_ 😉
  ```
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  standard_format: true
graph_span: 1d
span:
  start: hour
  offset: "-12h"
now:
  show: true
apex_config:
  grid:
    show: false
  tooltip:
    enabled: true
    shared: true
    followCursor: true
  xaxis:
    axisTicks:
      show: false
    axisBorder:
      show: false
    tooltip:
      enabled: false
all_series_config:
  type: line
  stroke_width: 2.5
series:
  - entity: sensor.energy_management_cost_rate
    name: Cost rate
    float_precision: 2
    show:
      in_header: raw
    group_by:
      func: last
      duration: 1m
    data_generator: |
      return Object.keys(entity.attributes).map(k => {
        return [new Date(k).getTime(), entity.attributes[k]];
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

# Battery forecast ❘ control chart
<img width="496" height="391" alt="ha-energy_showcase_2" src="https://github.com/user-attachments/assets/48b8000c-5929-4198-bc3c-2f90acba29d0" />

**Dependency**: [apexcharts-card](https://github.com/RomRider/apexcharts-card), [card-mod](https://github.com/thomasloven/lovelace-card-mod)

<details>
  <summary>Code</summary>

  _Change entities in following snippet accordingly (if needed)_ 😉
  ```
type: custom:apexcharts-card
header:
  show: true
  show_states: true
  colorize_states: true
  standard_format: true
graph_span: 12h
span:
  start: hour
apex_config:
  grid:
    show: false
  tooltip:
    enabled: true
    shared: true
    followCursor: true
  xaxis:
    axisTicks:
      show: false
    axisBorder:
      show: false
    tooltip:
      enabled: false
all_series_config:
  type: line
  stroke_width: 2.5
series:
  - entity: sensor.energy_management_battery
    name: Battery - forecast ❘ control
    show:
      in_header: raw
    group_by:
      func: last
      duration: 1m
    data_generator: |
      return Object.keys(entity.attributes).map(k => {
        return [new Date(k).getTime(), entity.attributes[k]];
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