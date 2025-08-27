# Sales Analytics Dashboard (Streamlit + Plotly)

Features
- Upload CSV/XLSX (drag & drop)
- Date/Region/Category/Product filters
- KPI cards (custom styled)
- Trend (Daily/Weekly/Monthly/Quarterly) + Moving Average + Date slider
- Category/Region charts, Profit donut, Top products, Scatter, Heatmap
- Map (OpenStreetMap; no token needed)
- Data table + CSV download
- Dark premium theme, watermark footer: "Designed & Developed by Sujan Das"

## Run
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py

## Data columns (required)
Date, Region, Category, Product, Sales, Profit
(optional) Quantity, CustomerID, Latitude, Longitude
