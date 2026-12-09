# Morocco Electricity Consumption and Environmental Factors Analysis

An analysis of 10-minute electricity consumption readings for three power zones, and how consumption relates to temperature, humidity and wind speed. All work is done in Python inside a Jupyter Notebook.

## Contents

| File | Purpose |
|---|---|
| `analysis.ipynb` | The full analysis notebook (Tasks 1 to 6), run top to bottom |
| `data/electricity_data.csv` | The raw dataset (not modified) |
| `data/morocco_electricity_clean.csv` | Cleaned dataset the notebook writes in Task 2 |
| `figures/` | Saved charts (created by the notebook) |
| `Morocco_Electricity_Consumption_Report.pdf` | Short analytical report |
| `README.md` | This file |

> Rename the paths above to match your actual file names, and update the `read_csv` line in the notebook to match.

## Data

- **Coverage:** 1 January 2017 00:00 to 30 December 2017 23:50 (364 days)
- **Size:** 52,416 rows x 9 columns, one row per 10 minutes (144 per day)
- **Columns:**

| Field | Description |
|---|---|
| `Datetime` | Date and time of the recording |
| `Temperature` | Temperature in Celsius |
| `Humidity` | Concentration of water vapour in the air |
| `WindSpeed` | Wind speed in km/h |
| `GeneralDiffuseFlows` | Described as emission gas diffusion (broader atmosphere); see Assumptions |
| `DiffuseFlows` | Described as emission gas diffusion (local atmosphere); see Assumptions |
| `PowerConsumption_Zone1/2/3` | Power consumption, labelled kWh, for each zone |

## Requirements

- Python 3.9 or newer
- Packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `jupyter`

## How to reproduce

1. **Get the files.** Put the notebook and the raw CSV in the folder structure shown above.

2. **Create an environment and install packages.**
   ```bash
   python -m venv venv
   source venv/bin/activate        # on Windows: venv\Scripts\activate
   pip install pandas numpy matplotlib seaborn statsmodels jupyter
   ```

3. **Open the notebook.**
   ```bash
   jupyter notebook analysis.ipynb
   ```

4. **Check the data path.** In the first cell, make sure `pd.read_csv(...)` points to the raw CSV. Use `pd.read_excel(...)` if your file is `.xlsx`.

5. **Run all cells in order** (Kernel > Restart & Run All). The notebook is sequential. Later tasks depend on columns created earlier (for example, the time columns from Task 2), so do not skip cells.

6. **Collect the outputs.** The cleaned dataset is saved to `data/morocco_electricity_clean.csv`. Create the `figures/` folder first (`os.makedirs("figures", exist_ok=True)`) if you want to save charts.

The analysis is deterministic. The only randomness is `df.sample(..., random_state=1)` used to thin out scatter plots, and the seed is fixed, so charts reproduce exactly.

## Notebook structure

| Task | What it does |
|---|---|
| **1. Dataset understanding** | Loads the data, checks shape, column names and types, missing values, duplicates, converts `Datetime`, and checks the 10-minute intervals for gaps |
| **2. Cleaning and preparation** | Confirms no missing values or duplicate timestamps, creates `Year`, `Month`, `Day`, `Hour`, `Day_of_Week` and `Date` (plus `Month_Name`, `Is_Weekend`), flags extreme values with the IQR method, and creates `TotalPower_kW` and `Energy_kWh` |
| **3. Consumption analysis** | Averages by zone, hourly, daily, weekly and monthly patterns, highest and lowest periods, and differences between zones |
| **4. Environmental relationships** | Pearson and Spearman correlations, within-hour correlations (removing the daily cycle), and a regression with temperature, humidity, wind speed and hour of day |
| **5. Visualisation** | Charts with Matplotlib and Seaborn: trends, zone averages, hourly, monthly and day-of-week patterns, environmental relationships and zone comparison |
| **6. Insights and recommendations** | Findings, what they mean for an energy management organisation, and recommendations |

## Key assumptions and decisions

1. **Power values are treated as average kW, not interval energy.** The dictionary labels them kWh, but the totals (about 71,200 across zones per reading) would imply around 427 MW of average demand if they were kWh per 10 minutes, which is not realistic for one city. I used the raw values for averages and profiles, and converted to energy only for totals using `Energy_kWh = kW x 10/60`. This is an inference and should be confirmed with the data owner.
2. **The two diffuse flow fields are treated as solar radiation.** The dictionary describes them as emission gas diffusion, but the values are near zero for over half the readings and peak at 1,163 and 936, which fits solar radiation (probably W/m2). They were not used as consumption drivers.
3. **Dates are parsed month-first.** This is confirmed by the data being sorted and every interval being exactly 10 minutes.
4. **Extreme values were kept and flagged, not removed.** They are sustained evening peaks in summer, so they appear to be genuine demand.
5. **"Summer" means June to September and "winter" means December to February**, used for the seasonal comparison between zones.

## Limitations

- One year of data cannot fully separate seasonal effects from temperature effects.
- All environmental results are statistical associations, not proof of causation. Temperature, humidity and demand share daily and seasonal cycles, and the weather variables are correlated with one another.
- Regression p-values are not relied on, because neighbouring 10-minute readings are strongly autocorrelated.
- The zones are unlabelled, so no claims are made about the type of consumer in each.

## Author

Emmanuel Adebomi
