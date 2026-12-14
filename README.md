## Project setup

All the notebooks in this repo are designed to be run via Google Colab, allowing Google Drive to be mounted as a filesystem. The code expects a folder called `Project` to be present inside the top-level `My Drive` folder, along with the subfolders `Project/datasets`, `Project/datasets/map`, `Project/runs/params`, and `Project/runs/facs`. Before running any of the notebooks, you should place the `cd_name_mapping.csv` file included in this repo into `Project/datasets`, and place the contents of this repo's `map` folder into `Project/datasets/map`. Then, you should obtain the following datasets and place them into `Project/datasets` with their corresponding names:

| Dataset | Source | Filename |
| ------- | ------ | -------- |
| NYC Facilities | [NYC Open Data](https://data.cityofnewyork.us/City-Government/Facilities-Database/ji82-xba5/about_data) | facilities.csv |
| Rent-Burdened Households | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/economic-conditions/?id=2336&MeasureID=1029&GeoType=CD&TimePeriodID=287&overlay=none) | rent_burden.csv |
| Crowded Households | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/economic-conditions/?id=15&MeasureID=25&GeoType=CD&TimePeriodID=287&overlay=none) | crowding.csv |
| Median Income | [Citizens' Committee for Children](https://data.cccnewyork.org/indicators/16/query/median-income?ui_filters=filter%255Bbreakdown%255D%255Beq%255D=124%26filter%255Blocation_type%255D%255Beq%255D=3) | median_income.csv |
| Neighborhood Poverty | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/economic-conditions/?id=103&MeasureID=221&GeoType=NTA&TimePeriodID=287&overlay=none) | poverty.csv |
| Neighborhood Indicators | [NYU Furman Center](https://www.furmancenter.org/files/CoreData/Neighorhood_Indicators_CoreDataDownload_2026-05-05.xlsx) | neighborhood_indicators.csv |
| High School Graduation | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/social-conditions/?id=2334&MeasureID=1025&GeoType=CD&TimePeriodID=287&overlay=none) | high_school.csv |
| Fine Particles (PM 2.5) | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/air-quality/?id=2023&MeasureID=1425&GeoType=CD&TimePeriodID=349&overlay=none) | fine_particles.csv |
| Commuting Modes | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/walking-driving-and-cycling/?id=2415&MeasureID=1304&GeoType=CD&TimePeriodID=287&overlay=none) | walk_to_work.csv |
| Infant Mortality | [Citizens' Committee for Children](https://data.cccnewyork.org/indicators/57/query/infant-mortality?ui_filters=filter%255Blocation_type%255D%255Beq%255D=3) | infant_mortality.csv |
| Independent Living Difficulty | [NYC Environment & Health](https://a816-dohbesp.nyc.gov/IndicatorPublic/data-explorer/accessibility/?id=2145&MeasureID=692&GeoType=CD&TimePeriodID=287&overlay=none) | indep_living.csv |

Note that the Citizens' Committee for Children links include query parameters to filter out unnecessary data before the download step. Make sure to keep these filters active, or the code relying on the resulting datasets may behave unexpectedly.

## Running the code

Once you've set up the folder structure, the first step is to run through `blockify_years.ipynb`. That notebook performs various data cleaning and restructuring tasks to get all the datasets into the same format. After running all the cells, the datasets folder should contain four new CSVs, corresponding to the four datasets that needed cleaning (it may take a couple seconds for Google Drive to update). Specific details on the cleaning process can be found in the cell at the top of the notebook.

With that done, the next step is the main notebook: `Big_Data_Project.ipynb`. This notebook merges together all the datasets and performs additional processing to:
- Calculate overall quality scores for each community district, based on a combination of the individual metrics
- Count the number of facility types found in each community district
- Combine the the quality scores and facility counts to build a training table for our machine learning models

One of those models (the pyspark RandomForestRegressor, specifically) is included within the same notebook, so as soon as the training table has been built you can immediately train the model, run it, and observe its outputs.

The other two models each have their own notebooks: `Civil_Planning_Model_Will.ipynb` and `xgboost_knn_vik.ipynb`. The primary notebook discussed above contains a cell to output the training table as a CSV, which you'll need to use first. Then, just run through either of the other two notebooks to train and run their models, and observe the outputs.

The `Results_Presentation_atharva.ipynb` notebook can be run to generate various graphs summarizing the results from all three models. Note that the values in that notebook are currently hardcoded, so changes to the models and their outputs will not be reflected in the summary graphs unless you edit the notebook to match the new outputs.
