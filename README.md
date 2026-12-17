# Junayd Elahi

## Data engineering, data science and AI in healthcare

I'm based in London, UK. I graduated from the University of Greenwich in 2026 with a 2:1 in Computer Science (Artificial Intelligence). I build data pipelines in Python and SQL and test machine learning models on healthcare datasets.

I used NHS open data to find GP practices with consistently high antibiotic prescribing rates. In a separate project, I tracked down a SQL join that added 7,328 rows to a table of synthetic medication records. My dissertation looked at whether typing patterns could distinguish people with Parkinson's from controls.

I'm looking for an early-career role in data engineering, data science or applied AI, particularly in healthcare.

[![Portfolio](https://img.shields.io/badge/Portfolio-junaydelahi.dev-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://junaydelahi.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/junayd-elahi/)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:Junaydelahi@outlook.com)

## Selected projects

**[NHS Antibiotic Prescribing Outliers](https://github.com/junayd-elahi/nhs-antibiotic-prescribing)** · Python, DuckDB, SQL\
I compared prescribing rates across GP practices in England. [Sutterton Surgery](https://junaydelahi.dev/projects/nhs-antibiotic-prescribing.html#sutterton) was one of 40 practices above 1.5 times the national practice average in every month from September 2024 to August 2026.

**[Healthcare ELT Pipeline](https://github.com/junayd-elahi/Healthcare-ELT)** · dbt, Snowflake, Airflow, Docker\
I loaded synthetic patient records into Snowflake and [fixed a join that added 7,328 extra rows](https://junaydelahi.dev/projects/healthcare-elt.html#bug). Airflow schedules the pipeline in Docker and dbt runs 39 data quality tests.

**[Keystroke Dynamics for Parkinson's](https://github.com/junayd-elahi/parkinsons-typing-biomarker)** · scikit-learn, XGBoost (final-year project)\
I tested Random Forest and XGBoost on Tappy keystrokes from 131 people. With [nested cross-validation by participant](https://junaydelahi.dev/projects/parkinsons-keystroke.html#evaluation), neither model beat the majority baseline on accuracy or F1.

**[Pneumonia Detection from Chest X-Rays](https://github.com/junayd-elahi/pneumonia-detection-cnn)** · PyTorch\
A CNN that classifies chest X-rays as normal or pneumonia, benchmarked against logistic regression. 0.98 recall on the test set, with the false-positive tradeoff and overfitting analysed.

**[Sensor Streaming Backend](https://github.com/junayd-elahi/teton-streaming)** · Go, PostgreSQL, Docker\
A service for room sensors that ingests events, tracks device health and occupancy, and publishes fall alarms that consumers can resume after a disconnect.

**[Cell Coverage Estimation](https://github.com/junayd-elahi/Cell-Coverage)** · Python, image analysis\
Estimates how much of a fluorescence microscopy image is covered by cells using Otsu thresholding, checked against expert reference masks (19.7 pp mean error).

## Experience

At Coldwell Banker I started by automating repetitive data entry with Python. I now manage the team's data workflows and led our migration from Gnomen to Voza, preparing around 4,000 records for import. [Employment history](https://junaydelahi.dev/#experience)

## Toolkit

**Data engineering:** dbt · Snowflake · DuckDB · Airflow · Docker · Kubernetes · GitHub Actions · AWS · Cloudflare Workers\
**Languages and analysis:** Python · SQL · Go · R · Pandas · NumPy · PostgreSQL · Power BI\
**Machine learning:** scikit-learn · XGBoost · PyTorch · TensorFlow · computer vision
