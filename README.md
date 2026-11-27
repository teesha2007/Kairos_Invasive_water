# KAIROS – AI + IoT Freshwater Invasive Species Early Warning System

Premium Streamlit dashboard (demonstration build). **All sensor readings, lab results, alerts and AI predictions are SIMULATED.**

## Structure
```
kairos-dashboard/
├── app.py                 # entire application (data, charts, UI)
├── requirements.txt
├── README.md
└── .streamlit/config.toml # dark theme
```

## Run
```bash
cd kairos-dashboard
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```
Open http://localhost:8501

## Going live
* `sim_history`, `sim_lab`, `sim_detections` → replace with queries to your IoT time-series store / LIMS / inference log.
* `predict_species()` → load a trained model and return `{class: probability}`.
* Thresholds live in `BANDS`; set them to local regulation and ecological targets.
