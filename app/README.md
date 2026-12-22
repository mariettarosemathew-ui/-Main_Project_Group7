# Website (next stage — not implemented yet)

Proposed next step: build a local Python web interface using the trained model bundle in `models/`.
A simple Streamlit or Flask frontend can show the current PM2.5, 1-hour forecast and 3-hour forecast.

Inputs must match the training features, including current pollutant/weather observations and exactly 1-hour and 3-hour previous PM2.5 at the same station. Use the saved one-hot feature order and training medians; never use actual future PM2.5 as input.

Use predicted vs current concentration for a rule-based trend message. Illustrative concentration bands must not be presented as official hourly AQI or safety thresholds.
Historical Beijing observations from 2013–2017 are appropriate for an academic demonstration, not a validated live forecasting service.

Website source files will be added here after the team agrees on the interface.
