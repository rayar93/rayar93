# Alan Ray

Backend and data engineering - pipelines, storage, search. CS senior at Appalachian State, graduating May 2027 with a data science certificate and math and statistics minors. Anderson, SC.

[alanray.dev](https://alanray.dev) - [LinkedIn](https://www.linkedin.com/in/rayar93)

---

## Projects

**[Game Score Aggregator](https://github.com/rayar93/game-score-aggregator-cloud-run)** ([Live demo](https://gamedb-web-603466261030.us-east1.run.app)) - Aggregates and normalizes critic and user scores from IGDB, Steam, and Metacritic into a single weighted ranking drawn from a catalog of 310,480 titles. Handles rate limits and title reconciliation across sources with incompatible scales. Graded on Cloud Run over Cloud SQL Postgres with scheduled ingestion via Cloud Run Jobs and Cloud Scheduler. Rebuilt after the course to serve a 423 MB SQLite snapshot from one Cloud Run container, taking hosting from ~$1/day to effectively $0. *Team project - CS 3537 Cloud Computing.*

**[Deep Learning Forecasting & Classification](https://github.com/rayar93/dl-forecasting-classification-keras)** ([Colab: Runoff Forecasting](https://colab.research.google.com/github/rayar93/dl-forecasting-classification-keras/blob/main/RunoffForecastingProject/RunoffForecasting.ipynb) | [Colab: DoriaNET](https://colab.research.google.com/github/rayar93/dl-forecasting-classification-keras/blob/main/DoriaNETProject/DoriaNET.ipynb)) - Two deep learning pipelines in Keras: bias correction of NOAA National Water Model streamflow forecasts (GRU, LSTM), and building damage classification from post-hurricane UAV imagery (MobileNet transfer learning). Reproducing the damage paper's methodology surfaced data leakage in its original evaluation split. *Team project - CS 4440 Artificial Intelligence.*

**[Asset Flip](https://github.com/rayar93/asset-flip-game)** ([Play on itch.io](https://rayar93.itch.io/asset-flip)) - A 2D side-scrolling platformer in Godot 4. Real-time physics, state-driven enemy AI, and signal-driven event architecture across five playable levels. *Team project - CS 4800 Capstone Project.*

**[Classification & Regression Pipelines](https://github.com/rayar93/ml-classification-regression-sklearn)** ([Run in Colab](https://colab.research.google.com/github/rayar93/ml-classification-regression-sklearn/blob/main/notebooks/midterm_project.ipynb)) - Two end-to-end pipelines: 4-class student performance classification (Logistic Regression, 54.4% accuracy) and auction verification regression (Random Forest, R^2=0.991). scikit-learn, GridSearchCV, 10-fold CV (5-fold for SVR). *Team project - CS 4440 Artificial Intelligence.*

**[OpenCritic Scraper & Analyzer](https://github.com/rayar93/opencritic-scraper-analyzer)** ([Run in Colab](https://colab.research.google.com/github/rayar93/opencritic-scraper-analyzer/blob/main/try_it.ipynb)) - Scrapes 10,000 OpenCritic titles and carries them through cleaning, exploration, and modeling in a single pipeline. Parses robots.txt at runtime and slows to the published crawl-delay when it exceeds the 0.5 s default. Percent-of-critics-recommend alone explains most of the critic score (R^2=0.74); adding review count and release year moves it only to 0.75. Selenium, Protego, pandas, matplotlib, scikit-learn. *Solo project - CS 3435 Data Collection and Visualization.*

---

## Stack

- **Languages** - Python, Java, C, C++, SQL, JavaScript, R, Haskell, GDScript
- **Cloud** - GCP (Cloud Run, Cloud Build, Cloud SQL, Pub/Sub, App Engine, Artifact Registry, GKE), Docker, Kubernetes
- **Web and data** - Flask, REST APIs, OAuth 2.0, HTML, CSS, DOM, CSV, JSON, XML, PostgreSQL, SQLite, Firestore
- **Python and ML** - pandas, NumPy, matplotlib, scikit-learn, Keras, Selenium, BeautifulSoup, requests, Protego
- **Tools** - Git, GitHub, Linux, Windows, VSCode, Vim, Jupyter, pip, gdb, Agile, Godot

---

Open to software engineering, backend, data engineering, data analysis, cloud, ML, QA/test, IT/systems, and game development roles.
