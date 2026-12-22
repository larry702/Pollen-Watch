# Pollen Watch

Pollen Watch is a Home Assistant dashboard card that provides an at-a-glance view of pollen levels, allergy risk and dominant pollen types. Colour-coded indicators help users make informed decisions about outdoor activities.

<p align="center">
  <img src="images/pollen_watch.png"
       alt="Pollen Watch — Home Assistant"
       width="400">
</p>

## 1.0 Project Overview

Pollen Watch was developed to turn raw pollen data into meaningful, easily understood information within Home Assistant.

Rather than simply displaying pollen counts, the project applies consistent pollen classification thresholds, considers local temperature conditions and dynamically presents the most relevant pollen contributors.

The project combines a Home Assistant package with a dynamic Lovelace card, separating data processing from visual presentation.

## 2.0 Key Features

- Overall pollen level displayed through a colour-coded gauge.
- Individual indicators for tree, grass and weed pollen.
- Dynamic display of contributors within the dominant pollen category.
- National Allergy Bureau (NAB) style pollen classification.
- Distinction between low pollen levels, no detected pollen and winter dormancy.
- Temperature-based freeze detection.
- Two-hour recovery delay following freezing conditions to reduce unnecessary state changes.
- Availability checking for individual pollen source sensors.
- Historical CSV data logging.
- Consistent colour coding throughout the dashboard.

## 3.0 National Allergy Bureau (NAB) Classification

A significant part of the development involved researching pollen classification methods, particularly the thresholds associated with the National Allergy Bureau (NAB), part of the American Academy of Allergy, Asthma & Immunology (AAAAI).

Different pollen categories have different classification thresholds. Applying a single numerical scale to trees, grass and weeds would therefore be inappropriate.

Pollen Watch implements the following NAB-style thresholds.

### Pollen Classification Thresholds

Values are expressed in grains per cubic metre (grains/m³).

| Pollen Category | Low | Moderate | High | Very High |
|---|---:|---:|---:|---:|
| Trees | 1–14 | 15–89 | 90–1499 | 1500+ |
| Grass | 1–4 | 5–19 | 20–199 | 200+ |
| Weeds | 1–9 | 10–49 | 50–499 | 500+ |

The highest classified level across the three primary pollen categories determines the overall pollen level.

The dashboard gauge represents these classification bands rather than a measured percentage or a personal probability of experiencing allergy symptoms.

## 4.0 Understanding Zero Pollen

During development, it became apparent that a zero pollen reading deserved different treatment from a low but positive pollen reading.

Pollen Watch introduces two additional states to distinguish these conditions.

| State | Meaning |
|---|---|
| Dormant | Zero pollen reported while the freeze check is active |
| None Detected | Zero pollen reported while the freeze check is not active |
| Low | Positive pollen count within the low classification band |
| Moderate | Moderate pollen level |
| High | High pollen level |
| Very High | Very high pollen level |
| Unavailable | Individual pollen source data is missing or invalid |

The dormant state is a project-specific interpretation of environmental conditions, rather than an official NAB classification or confirmation of biological dormancy.

The freeze check activates at 32°F (0°C) or below and remains active until the temperature has recovered for two hours.

## 5.0 Design Principles

The project follows several practical Home Assistant engineering principles:

- Maintain a single source of truth for pollen classification logic.
- Keep the dashboard primarily responsible for visual presentation.
- Avoid presenting unavailable source readings as valid zero measurements.
- Avoid misleading numerical precision in categorical gauges.
- Centralise shared temperature and classification logic.
- Preserve existing entity unique IDs during configuration updates.
- Record historical data in response to source updates rather than unnecessary polling.
- Document engineering decisions and lessons learned within the source code.

## 6.0 Repository Structure

```
Pollen-Watch/
├── home_assistant/
│   └── packages/
│       └── pollen_kleenex.yaml
├── images/
│   └── pollen_watch.png
├── lovelace/
│   └── cards/
│       └── pollen_watch.yaml
├── LICENSE
└── README.md
```

| File | Purpose |
|---|---|
| [pollen_kleenex.yaml](home_assistant/packages/pollen_kleenex.yaml) | Pollen classification, template sensors, freeze detection and historical logging |
| [pollen_watch.yaml](lovelace/cards/pollen_watch.yaml) | Dynamic Lovelace card configuration |
| [pollen_watch.png](images/pollen_watch.png) | Dashboard screenshot |

## 7.0 Requirements

### Home Assistant

- Home Assistant with package support enabled.
- Kleenex Pollen Radar integration.
- A local temperature sensor reporting in Fahrenheit.
- A configured file notification entity if CSV logging is required.

### Lovelace Frontend Components

- Stack In Card
- Gauge Card Pro
- Button Card
- Card Mod

These frontend components are maintained by their respective developers and are not distributed within this repository.

## 8.0 Installation Overview

1. Install the required pollen integration and frontend components.
2. Copy `pollen_kleenex.yaml` into your Home Assistant packages directory.
3. Adapt the source entity names to match your Home Assistant installation.
4. Configure the temperature sensor and file notification entity.
5. Validate the Home Assistant configuration.
6. Reload or restart Home Assistant as appropriate.
7. Create a manual dashboard card using the contents of `pollen_watch.yaml`.
8. Verify that the pollen sensors and dashboard display the expected information.

The supplied configuration is based on an existing Home Assistant installation and will require entity-specific adjustments before use elsewhere.

## 9.0 Development History

Development began in June 2026, with the original pollen logic consolidated from several independent automations, template sensors and dashboard configurations into a single Home Assistant package.

Further development in November 2026 introduced:

- Winter dormancy detection.
- Temperature-based freeze checking.
- Improved source data availability handling.
- Improved dominant pollen category selection.
- Distinction between dormant conditions and no detected pollen.
- Extended historical data logging.
- Improved dashboard presentation.

Detailed revision history and engineering comments are retained within the package source code.

## 10.0 References and Acknowledgements

- [Home Assistant](https://www.home-assistant.io/)
- [American Academy of Allergy, Asthma & Immunology (AAAAI)](https://www.aaaai.org/)
- National Allergy Bureau (NAB)
- Kleenex/Scottex pollenradar custom component integration for Home Assistant. 
- Developers and maintainers of the Home Assistant frontend components used by this project.

Pollen Watch is an independent Home Assistant project and is not affiliated with or endorsed by the organisations listed above.

It is intended for environmental awareness and is not a medical diagnostic tool.

## 11.0 Licence

This project is released under the [MIT Licence](LICENSE).
