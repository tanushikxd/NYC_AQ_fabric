NYC Mobility, AQ & financial analitics via Fabric

Overview

Following reqs of the project implementation, whole project was built on Microsoft Fabric. The main goal was to combine NYC taxi data (parquet), AQ data (openaq didnt work for me) and economic data (GDP & FX) into one analitical platform. 

Architecture

As a part of reqs, i followed medallion architecture: Bronze - Silver - Gold. 
It includes data ingestion, transformation, creation of analitical tables (gold) and finally Dashboards.

Technologies

Microsoft Fabric;
Lakehouse;
OneLake;
Dataflow Gen 2 (all other data except NYC taxi been ingested via Dataflow);
PySpark;
Delta tables;
Power BI

Datasets

NYC Taxi data (for taxi trips, revenue, travel activity)
Source -	Link: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

AQ data (for PM2.5, NO2, AQI)
Source OpenWeather API

GDP data (for economic context)
Source https://api.worldbank.org/v2/country/USA/indicator/NY.GDP.MKTP.CD?format=json  

FX data (for convertion of revenue from USD to EUR)
Source EC bank https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A?format=csvdata 

ETL Process

During project implemintation 3 steps been followed:

1. Ingestion via APIs, Dataflows Gen2 and notebooks.
2. Transformation PySpark notebooks were used to clean data, bring timestramns to normal values, aggregate metrics and join datasets.
3. Gold tables been created for mobility, polution and economic  analysis.

Bronze/Silver/Gold

Bronze layer contains raw (unchanged) tables: bronze_taxi, bronze_air_quality, bronze_fx, bronze_gdp.
Silver is where all the changes been made contains silver_taxi, silver_air_quality, silver_fx, silver_gdp.
And final Gold layer is an actual analitical platform, contains gold_daily_calc, gold_fx, gold_mobility_air_quality.

Visualisations

4 dashboards were created:

Mobility shows daily trips, revenue trends and average fare card.

AQ shows PM2.5 trends, NO2 trends and AQI changes.

Comparison of Mobility and AQ shows taxi activity and pollution levels.

Economic charts are showing revenue in USD and EUR, FX trends.

Insights

According to project outcome, clearly we can see that higher taxi activity is perfectly matches with high pillution leveles. Taxi demands are higher during rush hours. 
TO understand internationally revenue, FX conversion helpin to compare.
Joining datasets helps to get better analytical insights.

Challenges

During project implementation several crutial challenges occured:

1. API limitations (especially with OpenAQ source, where i've been able to ingest and normilize metadata, but even with sensors measurements didn't pulled properly)
2. timestamp misaligment (Just to show pipeline and engineering ability, i've changed time for AQ data to match NYC taxi)
3. Fabric spark capacity limitation (but i believe it only applies for trials, however for this reason i decided to not follow suggested data modeling STAR schema reqs, though all neccesary dimentions are basicly existing at gold layer provided by me )

Future Improvements (possibility)

As a possible (more realistic outcome) at later stages i may add automated monitoring, traffic for sensor integrations and more accurate weather datasets (i could do that even here, but faced a payment issue). After improving all of it, there would be a chance to connect every dashboard into a real-time analisys. 