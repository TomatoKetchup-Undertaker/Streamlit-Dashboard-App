# Historical Sales Dashboard

Interactive sales dashboard for **sample project**. Filters update revenue, unit, and order totals plus daily trend and product comparison charts. Design choice: the dashboard uses a local sample CSV and pure Streamlit charts, so it starts without an external service or chart token.

## Setup and run

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

The sample CSV can be replaced with columns `date`, `region`, `product`, `units`, and `revenue`.

## Test

```sh
python -m unittest discover -v
```
