# AI-Based Medical Oxygen Cylinder Demand Prediction and Optimization System

## Overview
This project explores an AI-assisted workflow for forecasting hospital oxygen-cylinder demand and planning supply distribution. The notebook combines time-series forecasting, hospital prioritization, geographic analysis, warehouse assignment, vehicle-capacity planning, road-network routing, and interactive visualization.

## Project workflow
1. Load and inspect hospital demand data from the configured Google Sheets source.
2. Prepare hospital and geographic data, including city/grid assignment.
3. Forecast demand using an ARIMA time-series model.
4. Calculate hospital priority scores and ranks.
5. Assign hospitals to warehouses and form geographic clusters.
6. Form delivery trips while considering vehicle capacity.
7. Optimize road-network routes using Google OR-Tools and OSRM.
8. Evaluate delivery and routing performance.
9. Present results through GIS maps, a live route navigator, and a Gradio interface.

## Main technologies
Python, Pandas, NumPy, GeoPandas, Shapely, scikit-learn, Statsmodels, Matplotlib, Folium, NetworkX, OSMnx, Google OR-Tools, Requests, ipywidgets, and Gradio.

## Run the notebook
The notebook is designed for Google Colab:
1. Open the notebook in Google Colab.
2. Run its setup/install cells first.
3. Ensure the Google Sheets dataset is accessible to your account and the configured link remains valid.
4. Execute the notebook cells in order; later phases depend on dataframes created by earlier phases.

Some cells use Google Colab-specific paths and features (such as `/content` and `google.colab`). A standard local Jupyter environment may require adjustments.

## Data and external services
The notebook reads an Excel export from Google Sheets. It also calls the public OSRM routing service for road-network route calculations. Check dataset access permissions and the terms/availability of external services before running.

## Notes
- Forecasts and route plans are experimental decision-support outputs; they should not replace clinical or emergency supply-chain judgment.
- Review the notebook for private data, credentials, or personally identifiable information before making the repository public.
- Runtime and results depend on the dataset, network access, and external routing service availability.

## Repository contents
- `AI_Oxygen_Optimization_System.ipynb` — main project notebook.
- `requirements.txt` — Python dependencies.

## Author
Abhit Nagar
