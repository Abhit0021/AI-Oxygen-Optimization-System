# AI-Based Medical Oxygen Cylinder Demand Prediction and Optimization System

An AI-assisted decision-support project for estimating hospital oxygen-cylinder demand and planning the distribution of available oxygen supply. The workflow combines time-series forecasting, hospital prioritisation, geographic clustering, warehouse allocation, vehicle-capacity planning, road-network routing, and interactive visualisation.

> **Important:** This is an academic/research prototype. Forecasts and route recommendations are not clinically validated and must not be used as the sole basis for emergency medical or oxygen-supply decisions.

## Project objectives

- Estimate near-term oxygen-cylinder demand from historical hospital records.
- Identify hospitals that may require higher delivery priority.
- Group hospitals geographically and associate them with supply locations.
- Plan delivery trips while considering vehicle capacity.
- Optimise routes using road-network information.
- Present planning results through maps and interactive interfaces.

## Workflow and modules

The main notebook is organised into sequential phases. Run cells in order because later phases use dataframes and variables created earlier.

| Phase | Module | Purpose |
|---|---|---|
| Setup | Environment and libraries | Install/import packages and configure the working environment. |
| Data preparation | Hospital and geographic data | Load the configured spreadsheet, inspect records, and prepare hospital/location data. |
| 1 | Time-series demand prediction | Apply an ARIMA model to estimate oxygen demand. |
| 2 | Hospital priority and grid analysis | Calculate hospital priority information and geographic grid assignments. |
| 3 | Warehouse assignment and clustering | Use geographic analysis and K-Means clustering to organise hospital allocation. |
| 4 | Delivery-trip formation | Form delivery trips while considering vehicle capacity. |
| 5 | Road-network routing | Use Google OR-Tools and OSRM-based road-distance/duration information for route optimisation. |
| 6 | Performance evaluation | Calculate and display available delivery/optimisation evaluation measures. |
| 7 | GIS route dashboard | Visualise hospitals, delivery assignments, and routes on interactive maps. |
| 8 | Research report generation | Generate a consolidated report from the project data and results. |
| Additional interface | Live route navigator and Gradio | Provide interactive route-entry/navigation and a Gradio interface. |

The exact outputs depend on the input dataset, available geographic data, network access, and successful execution of the preceding cells.

## Technology stack

- **Language:** Python
- **Data handling:** Pandas, NumPy, OpenPyXL
- **Forecasting and machine learning:** Statsmodels (ARIMA), scikit-learn (K-Means and evaluation utilities)
- **Geospatial analysis:** GeoPandas, Shapely, OSMnx
- **Maps and visualisation:** Folium, Matplotlib, IPython widgets
- **Optimisation and routing:** Google OR-Tools, NetworkX, OSRM service, Requests
- **Interactive interface:** ipywidgets, Gradio

## Repository contents

| File | Description |
|---|---|
| `AI_Oxygen_Optimization_System.ipynb` | Cleaned primary notebook; outputs and execution counts have been cleared. |
| `requirements.txt` | Main Python package list used by the project. |
| `LICENSE` | Repository license. |
| `project_phase (6).ipynb` | Earlier notebook copy retained as a legacy/reference version. Prefer the cleaned notebook above for the current project workflow. |

## Getting started

### Recommended environment: Google Colab

The notebook uses Google Colab-specific functionality, including `google.colab` imports and notebook shell/magic commands. Google Colab is therefore the recommended starting environment.

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and upload `AI_Oxygen_Optimization_System.ipynb`, or open the notebook from this GitHub repository.
3. Review the setup cells and run them in order.
4. Confirm that the configured Google Sheets dataset is accessible and that its export link is still valid.
5. Run the notebook from the first cell to the last cell. Do not skip prerequisite phases unless their required variables have already been created.
6. Check each phase's output before continuing to the next phase.

### Local Jupyter environment

A local environment may require changes because the notebook uses Colab-specific imports and shell/magic commands. Installing the packages from `requirements.txt` alone does not make every Colab-specific cell compatible with standard Jupyter.

Install the listed packages with:

```bash
python -m pip install -r requirements.txt
```

For a local run, replace or adapt Colab-specific file-upload and path functionality, and verify the versions of packages required by the notebook.

## Data source and external services

- The notebook reads an Excel export from a configured Google Sheets URL. Ensure the spreadsheet is intentionally shared for the access method being used. Do not publish confidential hospital, patient, or operational information.
- Geographic features and road-network information are obtained through OpenStreetMap/OSMnx-related functionality.
- Route calculations call the public OSRM routing service. Its availability, usage limits, coverage, and response times are outside this repository's control.
- Results can change when the source spreadsheet, map data, or external routing service changes.

## Important implementation and reproducibility notes

- The notebook is stateful: later phases depend on variables created in earlier cells. A fresh runtime should be run from the beginning.
- The notebook includes package installation commands in multiple cells. If dependency conflicts occur, use a fresh Colab runtime and review the version requirements in the setup cells before rerunning.
- ARIMA forecasting quality depends on the amount, frequency, consistency, and quality of historical observations. Validate forecast errors on an appropriate holdout period before interpreting results.
- Geographic matching and route quality depend on valid hospital coordinates, map coverage, and successful external service responses.
- Vehicle capacity, warehouse supply, and hospital priority assumptions should be checked against the actual operational constraints before use.
- The repository currently provides the notebook and dependency list; it does not include a separate automated test suite or a guaranteed, fixed output dataset.

## Limitations and responsible use

This project is an academic prototype for demonstrating data-driven demand estimation and logistics planning. It is not a medical device, clinical prediction system, or production-grade emergency dispatch platform. Do not use generated forecasts, priority rankings, or routes as a substitute for professional judgement, verified inventory records, clinical escalation procedures, or emergency-service coordination.

Before any real-world deployment, the system would need data governance, security and privacy controls, validated forecasting, operational testing, monitoring, fallback procedures, and review by qualified healthcare and logistics professionals.

## Future improvements

- Add Markdown explanations, a table of contents, and a reproducible configuration section inside the notebook.
- Consolidate package installation into a single tested environment setup.
- Add data validation for missing values, duplicate hospital records, invalid coordinates, and inconsistent units.
- Add forecasting baselines and time-based train/test evaluation.
- Add unit tests and integration tests for demand estimation, allocation, capacity constraints, and route generation.
- Make dataset URLs, city selections, warehouse details, and vehicle capacities configurable instead of hard-coded.
- Add caching, retry handling, and clear fallback behaviour for external map/routing services.
- Add privacy-safe sample data so the workflow can be demonstrated without exposing operational records.

## Author

**Abhit Nagar**

