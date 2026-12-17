# Junayd Elahi

## Data Engineer

I build data pipelines in Python and SQL. At Coldwell Banker in London, I automated recurring data entry and led a migration of around 4,000 records from Gnomen to Voza. [Employment history](https://junaydelahi.dev/#experience)

My projects cover healthcare data engineering and applied data science. I’m interested in what changes an analysis, from a join that duplicates medication records to a prescribing threshold that changes which GP practices stand out.

[![Portfolio](https://img.shields.io/badge/Portfolio-junaydelahi.dev-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://junaydelahi.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/junayd-elahi/)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:Junaydelahi@outlook.com)

## Selected projects

**[Healthcare ELT Pipeline](https://github.com/junayd-elahi/Healthcare-ELT)** · dbt, Snowflake, Airflow, Docker\
I loaded synthetic patient records into Snowflake and [fixed a join that added 7,328 extra medication rows](https://junaydelahi.dev/projects/healthcare-elt.html#bug). I configured Airflow to schedule the pipeline and added a uniqueness check as part of a suite of 39 dbt tests.

**[NHS Antibiotic Prescribing Outliers](https://github.com/junayd-elahi/nhs-antibiotic-prescribing)** · Python, DuckDB, SQL\
I joined two years of NHS data to monthly patient counts. Of 64 practices above 1.5 times the average practice rate every month in year one, [40 met the same rule in year two](https://junaydelahi.dev/projects/nhs-antibiotic-prescribing.html#persistence).

**[Sensor Streaming Backend](https://github.com/junayd-elahi/teton-streaming)** · Go, PostgreSQL, Docker\
I built a service for room sensors with a resumable alarm feed. In [one five-minute load test](https://junaydelahi.dev/projects/teton-streaming.html), it stored 4.2 million events and delivered all 55,361 fall alarms once each, including through a server restart.

**[Keystroke Dynamics for Parkinson's](https://github.com/junayd-elahi/parkinsons-typing-biomarker)** · scikit-learn, XGBoost (final-year project)\
I tested Random Forest and XGBoost on Tappy keystrokes from 131 people. With [nested cross-validation by participant](https://junaydelahi.dev/projects/parkinsons-keystroke.html#evaluation), neither model beat the majority baseline on accuracy or F1.

**[Pneumonia Detection from Chest X-Rays](https://github.com/junayd-elahi/pneumonia-detection-cnn)** · PyTorch\
I compared a convolutional neural network with logistic regression. On the test set, the network flagged 382 of 390 pneumonia cases and [156 of 234 normal X-rays](https://junaydelahi.dev/projects/pneumonia-cnn.html).

**[Cell Coverage Estimation](https://github.com/junayd-elahi/Cell-Coverage)** · Python, image analysis\
I used Otsu thresholding to estimate cell coverage in 12 microscopy images. The mean absolute error against reference masks was 19.7 percentage points.

## Toolkit

- **Data engineering** · dbt, Snowflake, DuckDB, Airflow, PostgreSQL, Docker, GitHub Actions
- **Programming and analysis** · Python, SQL, Go, R, pandas, NumPy
- **Machine learning** · scikit-learn, XGBoost, PyTorch

## Education

BSc Computer Science (Artificial Intelligence), University of Greenwich, 2026 (2:1).
