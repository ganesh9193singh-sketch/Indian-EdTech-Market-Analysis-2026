# Indian EdTech Market Analysis — 2026

A research-led project containing an interactive dashboard, source workbook and step-by-step Python analysis.

## Project structure

```text
Indian-EdTech-Market-Analysis-2026/
├── dashboard/
│   └── index.html
├── data/
│   └── Indian_EdTech_Market_Analysis_2026.xlsx
├── notebooks/
│   └── Indian_EdTech_Analysis_Simple.ipynb
├── index.html
├── README.md
└── requirements.txt
```

## View the dashboard

- **Live dashboard (GitHub Pages):** https://ganesh9193singh-sketch.github.io/Indian-EdTech-Market-Analysis-2026/
- **Dashboard source:** [dashboard/index.html](dashboard/index.html)

The root `index.html` forwards visitors to the dashboard folder. The charts use Plotly from a CDN, so an internet connection is required.

## Run the Jupyter Notebook

1. Download or clone this repository.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Start Jupyter Notebook from the project folder:

   ```bash
   jupyter notebook
   ```

4. Open `notebooks/Indian_EdTech_Analysis_Simple.ipynb` and run the cells from top to bottom.

The notebook automatically looks for the Excel workbook in the project's `data/` folder or beside the notebook.

## Research and interpretation notes

- Market estimates are shown with their publisher and scope; differently defined categories are not averaged.
- Forecasts are labelled as projections, not observed actual results.
- The funding comparison contrasts full-year 2021 with January–August 2026, which is a partial-year period.
- The company list is an illustrative research landscape, not a market-share ranking.
- The workbook's customer-review sheet contains no usable real customer reviews; therefore, the project does not claim to have performed sentiment analysis.
- Research cut-off recorded in the workbook: **18 December 2026**.

## Tools

Python, pandas, Matplotlib, Jupyter Notebook, Excel and Plotly.js.
