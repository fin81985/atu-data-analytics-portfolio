# ATU H.Dip. in Data Analytics – Project Portfolio

**Author:** Finian Doonan (G00472978)  
**Programme:** Higher Diploma in Science in Data Analytics (Atlantic Technological University)

This repository serves as an index and overview of my academic and technical repositories across the taught modules of the H.Dip. in Data Analytics (excluding **Machine Learning**, which is currently in progress).

---

## Module Repository Index

| Semester | Module | Repository / Project | Focus |
| :--- | :--- | :--- | :--- |
| 1 (Jan) | Programming and Scripting | [Project 2025 – Iris Dataset Analysis](https://github.com/fin81985/iris-dataset-analysis) | EDA, summary statistics, `np.polyfit`, `LinearRegression`, visualizations |
| 1 (Jan) | Programming and Scripting | [pands-weekly-tasks 2025](https://github.com/fin81985/pands-weekly-tasks) | 8 Python scripts covering control flow, strings, file I/O, numerical methods, plotting |
| 1 (Jan) | Principles of Data Analytics | [Iris Dataset Analysis (`tasks.ipynb`)](https://github.com/fin81985/principles-of-data-analytics) | Data inspection, distributions, correlations, linear regression, `pairplot()` |
| 2 (Sept) | Programming for Data Analytics | [PFDA-Project (Wind Energy)](https://github.com/fin81985/PFDA-Project) | Met Éireann wind data across 4 Irish stations, unit conversion, imputation, trends |
| 2 (Sept) | Programming for Data Analytics | [PFDA – Assignments 2025](https://github.com/fin81985/pfda-assignments-2025) | Bank holidays, email domain pie chart, Irish demographics, Knock Airport weather |
| 2 (Sept) | Computer Infrastructure | [FAANG Stock Data Analysis](https://github.com/fin81985/computer-infrastructure) | Automated `yfinance` hourly data pipeline, CSV/PNG outputs, GitHub Actions |
| 3 (Jan) | Applied Databases | [Conference Management System](https://github.com/fin81985/applied-databases-project) | Python CLI integrating MySQL and Neo4j + partial-name attendee search |
| 3 (Jan) | Web Services and Applications | [WSAA-project (Expense Tracker)](https://github.com/fin81985/WSAA-project) | Flask REST API, SQLite, JS Fetch API, Chart.js, PythonAnywhere deployment |
| 3 (Jan) | Web Services and Applications | [WSAA – Assignments 2026](https://github.com/fin81985/wsaa-assignments-2026) | Deck of Cards API, CSO Exchequer JSON fetcher, GitHub API file updater |
| 4 (Sept) | Applied Statistics | [Statistics for Data Analytics](https://github.com/fin81985/applied-statistics) | 12-cup Lady Tasting Tea simulation, `ddof` comparison, Type II error, ANOVA vs t-tests |
| 4 (Sept) | Machine Learning | *In Progress* | To be added upon completion |

---

## Repository Synopses

### Web Services and Applications — `WSAA-project`
This repository showcases a full-stack Expense Tracker web application developed using Python, Flask, Flask-SQLAlchemy, and SQLite on the backend, paired with a responsive HTML, CSS, and vanilla JavaScript frontend utilizing the Fetch API and Chart.js. Designed around a client-server RESTful architecture, the application exposes full CRUD endpoints (`/expenses` and `/expenses/<id>`) to create, retrieve, update, and delete expense records while dynamically calculating total spending and visualizing category breakdowns via interactive charts. The project includes complete local setup instructions, Postman-verified API endpoints, and a live cloud deployment hosted on PythonAnywhere.

### Web Services and Applications — `WSAA – Assignments 2026`
This repository contains a set of Python scripts and a Jupyter notebook demonstrating HTTP API consumption, JSON handling, and automated repository updates for the Web Services and Applications module. It includes `assignment2-carddraw.py` (dealing a five-card hand via the Deck of Cards API and checking for poker hands such as pairs, three of a kind, straights, and flushes), `assignment03-cso.ipynb` (fetching the Central Statistics Office *Exchequer Account (Historical Series)* dataset and saving it as `cso.json`), and `assignment04-github.py` (authenticating via a GitHub personal access token stored in an ignored `config.py` file to update text and commit changes back to GitHub). Documentation outlines each assignment's purpose, requirements, and reference resources alongside secure credential handling.

### Computer Infrastructure — `FAANG Stock Data Analysis`
This repository presents an automated Python pipeline that retrieves hourly stock market data for FAANG companies (`META`, `AAPL`, `AMZN`, `NFLX`, and `GOOG`) over a five-day window using `yfinance`, processes and structures the datasets with `pandas`, and generates closing-price visualizations using `matplotlib`. Outputs are saved as timestamped CSV and PNG files, and the entire workflow is automated via a scheduled GitHub Actions pipeline (`.github/workflows/faang.yml`) that runs on weekday schedules and repository pushes while uploading build artifacts. The repository includes environment setup instructions, sample visualization code, and documented data schemas for reproducible execution.

### Applied Databases — `Conference Management System`
This repository contains a Python command-line application that integrates a MySQL relational database and a Neo4j graph database to manage conference operations, including speakers, sessions, rooms, attendees, and attendee relationship networks (`CONNECTED_TO`). Built with `mysql-connector-python` and the `neo4j` Python driver, the system supports querying speakers and sessions, listing attendees by company with associated session and room details, adding new attendees, viewing and creating graph connections, and searching attendees by full or partial name as an added usability feature. Setup instructions, database initialization steps, feature documentation, and input/error handling details are provided for reproducible local execution.

### Applied Statistics — `Statistics for Data Analytics`
This repository contains `problems.ipynb`, a reproducible Python and Jupyter Notebook study implementing statistical simulations and hypothesis tests using NumPy, SciPy, Matplotlib, Pandas, and Statsmodels. Across four structured problems, the notebook estimates exact/simulated chance probabilities for an extended 12-cup Lady Tasting Tea experiment, compares sample (`ddof=1`) and population (`ddof=0`) standard deviation distributions across 100,000 normal samples of size 10, evaluates Type II error rates across mean differences (`d = 0` to `1.0`) via repeated independent t-tests, and contrasts one-way ANOVA against multiple pairwise t-tests across three normal groups. Fixed random seeds and labeled visualizations support clear interpretation and reproducible execution.

### Programming for Data Analytics — `PFDA-Project` (Wind Energy Data Analytics)
This repository contains `wind_analysis.ipynb`, an exploratory and statistical analysis notebook examining historical Met Éireann daily wind data across four Irish stations (Malin Head, Mace Head, Valentia Observatory, and Dublin Airport) to assess wind speed variability, seasonal patterns, and long-term trends relevant to wind energy generation. Using `pandas`, `NumPy`, `matplotlib`, `Seaborn`, and `SciPy`, the workflow merges station records, extracts date features, converts wind speeds from knots to metres per second, and imputes missing meteorological and directional values per station before generating visualizations and statistical summaries. Dependencies are documented in `requirements.txt`, and notebook outputs are saved for straightforward review.

### Programming for Data Analytics — `PFDA – Assignments 2025`
This repository contains a Python script and three Jupyter Notebooks demonstrating numerical computation, tabular data wrangling, and visualization using `pandas`, `NumPy`, `matplotlib`, and `requests`. Across four progressive tasks, the codebase identifies UK and Northern Ireland-specific bank holidays (`assignment02-bankholidays.py`), visualizes email domain distributions across 1,000 records (`assignment03-pie.ipynb`), computes weighted mean ages and regional/sex demographic differences in Ireland (`assignment05-population.ipynb`), and analyzes Met Éireann Knock Airport temperature and windspeed series using rolling averages and aggregations (`assignment_6_Weather.ipynb`). Each notebook is cleanly commented with labeled plots and linked data sources for reproducible review.

### Programming and Scripting — `Project 2025 – Iris Dataset Analysis`
This repository contains `analysis.ipynb`, a Python and Jupyter Notebook analysis of the 150-record UCI Iris dataset across *setosa*, *versicolor*, and *virginica* classes using NumPy, Pandas, Scikit-learn, Matplotlib, and Seaborn. After loading and naming the sepal and petal measurements alongside species labels, the notebook computes summary statistics, fits a linear regression trend line using `numpy.polyfit`, and generates visualizations including normal-distribution reference histograms, scatter plots, linear regression overlays, box plots, correlation heatmaps, pair plots, and violin plots. Documentation outlines the dataset structure, analytical methods, and reference resources for reproducible exploration.

### Programming and Scripting — `pands-weekly-tasks 2025`
This repository contains eight foundational Python scripts covering control flow, string manipulation, file I/O, numerical algorithms, date handling, and data visualization for the Programming and Scripting module. The tasks progress from basic output and euro formatting (`firstprog.py`, `banks.py`) to input masking (`accounts.py`), Collatz sequence generation (`collatz.py`), weekday detection (`weekday.py`), square-root approximation via Newton's method (`squareroot.py`), character frequency counting in text files (`es.py`), and combined normal-distribution histograms with cubic function plotting (`plottask.py`). Each task is linked with supporting reference resources for clear review.