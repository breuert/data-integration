# Lab 8 · Data Science Packages

> [!NOTE]
> In the lecture, you followed the path of a data project through the Python data stack: acquire, analyse, visualise, present. In this lab, you walk that path yourself, from a download to a chart for an audience. Your dataset is Bike Sharing from the lecture's list: two years of rentals from Capital Bikeshare in Washington, D.C., counted hour by hour and day by day, with the weather. At first sight, it is clean: no missing values, and every column except the date is a number. But the numbers are codes and scaled values, two descriptions of the dataset disagree about what they mean, and some hours are missing without a single NaN. You settle the disagreement with a second source, the weather API from the lecture. Then you ask the data when, who and in what weather people ride, test your answers with statistics, and turn your best chart into one that explains. Finally, you profile your team's dataset the same way.

## What you practise

| Task | What you do | Slides to look at again |
| --- | --- | --- |
| 1 | Set up an environment, and acquire the data with code | *Installing packages* · *Import conventions* · *Working in Jupyter notebooks* · *Data acquisition* · *pandas reads (almost) everything* |
| 2 | Check what you got, and what its descriptions say | *Descriptive statistics: describe()* · *Missing values: how much, and where?* · *New columns: compute, bin, decide* · *Dates and time series* |
| 3 | Settle a disagreement with a second source | *APIs: JSON over HTTP* · *Joining tables: merge* · *Correlation* |
| 4 | Answer three questions with groupby, pivot tables and NumPy | *Frequencies and imbalance* · *groupby: split, apply, combine* · *groupby in practice* · *Pivot tables and crosstabs* · *Wide and long: melt and pivot* · *Aggregating along an axis* · *Broadcasting: arrays of different shapes* |
| 5 | Test your answers with statistics | *Mean or median?* · *Distributions: the bin width matters* · *Correlation* · *Linear regression with statsmodels* · *Why statistics are not enough* · *Outliers: the IQR rule* |
| 6 | Draw three charts, each with a finding | *seaborn: plots from DataFrames* · *Anatomy of a matplotlib figure* · *Correlation heatmap* · *Relationships: scatter plots* · *Small multiples: one panel per group* |
| 7 | Turn one chart into a chart that explains | *Presenting data* · *Which chart for which question?* · *Colour with a purpose* · *The same data, explained* · *Six classic mistakes* · *Before you present a chart* · *Styling and saving figures* |
| 8 | Profile your team's dataset for the World Café | *Lab: your turn* · *A German CSV file* · *Joining tables: merge* · *Stacking tables: pd.concat* · *Key takeaways* |

## Part A · Capital Bikeshare, 2011 and 2012

Capital Bikeshare, the bike-sharing system of Washington, D.C., logs every rental. Hadi Fanaee-T, at the University of Porto, counted the rentals of 2011 and 2012 per hour and per day, added the weather and the calendar, and published the result in 2013, together with a paper on detecting events in data. It is the dataset [Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) in the UCI Machine Learning Repository. Work in `bikes.ipynb`.

### Task 1 · Acquire it with code

1. **Set up an environment**, as on the slide *Installing packages*: one virtual environment for this lab, the packages of the lecture, and a list of their versions.

   ```bash
   cd labs/08
   python3 -m venv .venv            # Windows: py -m venv .venv
   source .venv/bin/activate        # Git Bash on Windows: source .venv/Scripts/activate
   pip install numpy pandas scipy statsmodels matplotlib seaborn scikit-learn requests ipykernel
   pip freeze > requirements.txt
   ```

   Choose `.venv` as the kernel of `bikes.ipynb`: in VS Code with **Select Kernel** at the top right. If you prefer JupyterLab, add `jupyterlab` to the `pip install` line and start it with `jupyter lab` from the activated environment. The first cell of your notebook imports the packages and prints their versions, as on the slide *Import conventions*. If you install another package later, run `pip freeze > requirements.txt` again.
2. **Download once.** Download the archive <https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip> with `requests`, and save it as `data/raw/bike_sharing.zip`. Download it only if the file is not there yet, as in lab 5.
3. **Read it.** First try `pd.read_csv()` on the archive. What does pandas tell you? Then open the archive with Python's [`zipfile`](https://docs.python.org/3/library/zipfile.html) module, and read `day.csv` and `hour.csv` without unpacking them by hand. Turn `dteday` into dates while you read.
4. **Read the descriptions.** Print `Readme.txt` from the archive in your notebook. Then open the [dataset page](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) at UCI: under *Variables Table*, which has a second page, and under *Additional Variable Information*, it describes the columns, too.
5. **Note where it comes from**, in a Markdown cell, as in lab 5: the URL, the DOI, the licence, the paper to cite, where the data originally come from, and the date of your download.

<details>
<summary>Hint: reading from a zip archive</summary>

```python
import zipfile

with zipfile.ZipFile("data/raw/bike_sharing.zip") as z:
    print(z.namelist())
    day = pd.read_csv(z.open("day.csv"), parse_dates=["dteday"])
```

`z.read("Readme.txt")` returns the file as bytes, and `.decode()` turns them into text.

</details>

### Task 2 · Check what you got

1. **The first look.** Print the shape, the dtypes and the number of missing values of both tables, and `describe()` of `day`. Which of its statistics have no meaning, and why? Remember the `target` column on the slide *Descriptive statistics: describe()*.
2. **Counts that must add up.** Two rules follow from the descriptions: `cnt` is the sum of `casual` and `registered`, and each day in `day.csv` is the sum of its hours in `hour.csv`. Check both with `assert`.
3. **What do the codes mean?** `yr`, `season`, `weekday` and `weathersit` are numbers that stand for something. Compare what `Readme.txt` and the dataset page say about `season`. Then let the data decide: on which dates does each season begin? Which weekday was 1 January 2011, according to the column `weekday` and according to pandas (`.dt.day_name()`)? What does that tell you about the numbering? Add columns with readable names for the season and the weekday with `.map()` (slide *New columns: compute, bin, decide*), and check the weekday names against `.dt.day_name()` with `assert`.
4. **Missing rows.** `hour.csv` should have one row for every hour of 2011 and 2012. How many rows would that be, and how many are there? Find the missing hours, with a complete list of hours from [`pd.date_range()`](https://pandas.pydata.org/docs/reference/api/pandas.date_range.html).
   - On which three days are the most hours missing? `Readme.txt` suggests how to find out what happened: search the web for the date and *washington d.c.*
   - At which times of day are hours missing most often?
   - Look at 13 March 2011 and 11 March 2012: which hour is missing, and why could nobody rent a bike in it? Lecture 6 met the same clock change in the Citi Bike data (slide *Time is messy: files, clocks, daylight saving*).

   For each kind of gap, decide: is the number of rentals unknown, is it zero, or did the hour never exist? The slide *Not applicable is not unknown* from lecture 6 showed the difference: `isna()` cannot see a missing row.
5. **Zero or missing?** Three weather columns of `hour` contain zeros: `atemp`, `hum` and `windspeed`. Count the zeros in each, and find out when they occur. Remember that these columns are scaled: a zero is the lowest value of a scale, not necessarily nothing. Which zeros are impossible? Replace those with `NaN`, in both tables, and write down what you did and why.

<details>
<summary>Hint: finding missing hours</summary>

```python
hour["time"] = hour["dteday"] + pd.to_timedelta(hour["hr"], unit="h")
all_hours = pd.date_range("2011-01-01 00:00", "2012-12-31 23:00", freq="h")
missing = all_hours.difference(hour["time"])
```

`missing` is a `DatetimeIndex`. `missing.date` and `missing.hour` give you the day and the hour of each gap, ready for `pd.Series(...).value_counts()`.

</details>

### Task 3 · Ask a second source

`Readme.txt` and the dataset page also disagree about `temp`, the temperature. One says the values were divided by 41. The other says they were scaled from a range of −8 to +39 °C to a range of 0 to 1. Both cannot be right. A second source can decide: the weather API from the slide *APIs: JSON over HTTP*.

1. **Fetch** the daily mean temperature (`temperature_2m_mean`) for Washington, D.C. (`latitude=38.89`, `longitude=-77.03`) in 2011 and 2012 from the Open-Meteo archive API, with `timezone` set to `America/New_York`. Save the JSON response in `data/raw/`, and read it from there on later runs.
2. **Join** it to `day` on the date, as on the slide *Joining tables: merge*, with `validate=` and `indicator=True`. Which relationship do you expect? How many days match, and how many are left over?
3. **Convert** `temp` to °C with both formulas, and compare each with the API's temperature: the mean difference, the mean absolute difference, and a scatter plot with the line y = x (`ax.axline((0, 0), slope=1)`). Which description is right?
4. **Correlate.** Compute the correlation of both conversions with the API's temperature. Why are the two correlations equal? What can a correlation tell you about a conversion, and what not?
5. **Decide.** The dataset page says its formula holds "only in hourly scale". Check with `groupby()` and `np.allclose()` that each day's `temp` in `day` is the mean of its hours in `hour`: then the formula holds for both tables. `==` would fail, because `day.csv` rounds to six decimals. Add a column `temp_c` to both, with the formula that fits. Write down which description you trust for which column, and how you know. If you like, check `atemp`, the felt temperature, against the API's `apparent_temperature_mean` in the same way. On which day does it not fit at all?

<details>
<summary>Hint: the two formulas</summary>

Divided by 41: t = 41 · temp. Scaled from −8 to +39 °C: temp = (t − (−8)) / (39 − (−8)), so t = −8 + 47 · temp.

</details>

<details>
<summary>Hint: <code>You are trying to merge on datetime64[us] and str columns</code></summary>

The API sends its dates as text. Turn them into dates with `pd.to_datetime()` before you join.

</details>

<details>
<summary>Hint: time zones</summary>

With `timezone=America/New_York`, Open-Meteo returns local days, but it uses one UTC offset for the whole series: the one in force on the day you send the request. In December, that is UTC−5. In summer, Washington is on UTC−4, so each summer day of your series runs from 1 a.m. to 1 a.m. local time. Daily means fetched in summer can therefore differ from yours by a few tenths of a degree, but not enough to change your decision. What you had to align between two sources, such as units, time zones or granularity, is one of the questions at the World Café (Task 8).

</details>

## Part B · Analyse

### Task 4 · Three questions

Answer from `hour` unless a question says otherwise. For each answer, print the table it is based on, and write the answer as one sentence with a number in a Markdown cell.

1. **When do people ride?** Compute the mean number of rentals for each hour of the day, separately for working days and other days, with `pivot_table()`. At which hours are the peaks? What do they tell you about who rides on working days?
2. **Who rides?** `casual` counts rentals by casual users, `registered` by members. What share of all rentals comes from casual users on working days, and on other days: the sum of `casual` divided by the sum of `cnt`? Then bring both columns into long format with `melt()`: two rows for every row of `hour`, one per user type, 34,758 rows in all. Compare the hourly profiles of the two groups in a line chart with `hue=` (slide *Wide and long: melt and pivot*).
3. **In what weather?** For each weather situation (`weathersit`), compute the number of hours and the mean and the median number of rentals, with named aggregation (slide *groupby in practice*). What do you notice about situation 4? Then sort the days of `day` into temperature bands of 5 °C with `pd.cut()`, `temp_c` and `bins=range(-10, 40, 5)`, and check that no day is left out. In which band is the mean number of rentals per day highest? How many days does each band have?
4. **The same in NumPy.** Make a table of the mean rentals per weekday and hour with `pivot_table()`, 7 rows and 24 columns, and turn it into an array with `to_numpy()`. From here on, use NumPy only. Find the busiest hour of each weekday with `argmax()` along the right axis (slide *Aggregating along an axis*). Divide each row by its sum to get the share of each hour in its day (slide *Broadcasting: arrays of different shapes*), and check with `np.allclose()` that every row sums to 1. Which share of a Wednesday's rentals falls between 8 and 9 a.m., and which share of a Sunday's?

<details>
<summary>Hint: dividing each row by its sum</summary>

`M.sum(axis=1)` has the shape `(7,)`, which does not fit `(7, 24)` from the right. `M.sum(axis=1, keepdims=True)` keeps the axis and has the shape `(7, 1)`: NumPy stretches it over the 24 columns.

</details>

### Task 5 · Test your answers with statistics

1. **Mean or median?** Compute the mean and the median of the hourly rentals, and draw a histogram with three different numbers of bins (slide *Distributions: the bin width matters*). Which of the two numbers describes a typical hour better, and why?
2. **Correlation.** How strongly do the daily rentals go with `temp_c`? Compute Pearson's and Spearman's r, and the p-value with `stats.pearsonr()` (slide *Correlation*).
3. **Regression.** Fit `cnt ~ temp_c` on `day` with statsmodels, then `cnt ~ temp_c + C(yr)` (slide *Linear regression with statsmodels*). How many more rentals per day does one degree more go with in each model, with which 95 % confidence interval (`model.conf_int()`)? What does the coefficient of `C(yr)` say, and why does R² jump when you add it?
4. **The wrong description.** Fit the first model again with the Readme's conversion, `cnt ~ I(41 * temp)`. Which numbers change, and which do not? Would any statistic have warned you?
5. **Look at it.** Plot the daily rentals against `temp_c` with `sns.regplot()`, once with the straight line and once with `lowess=True`, a line that follows the data. Where does the straight line fail? (slide *Why statistics are not enough*)
6. **Unusual days.** Apply the IQR rule (slide *Outliers: the IQR rule*) to the daily rentals. How many outliers does it find? If none, why not? Then apply it to `model.resid` of `cnt ~ temp_c + C(yr)`: the part of each day's rentals that temperature and year do not explain. Which days do you find now? Look up three of them. Are they errors? What do you do with them?

## Part C · Visualise and present

### Task 6 · Three charts, three findings

The lecture's lab slide asks for three charts, *each with a title that states the finding*. Draw them with seaborn or matplotlib, and give each a title that says what you see, not what you plotted:

1. **Two years**: the daily rentals of 2011 and 2012, with a 30-day rolling mean (slide *Dates and time series*).
2. **A week, hour by hour**: a heatmap of your weekday × hour table from Task 4, with weekday names instead of numbers and a sequential palette (slides *Correlation heatmap* · *Colour with a purpose*).
3. **Temperature**: the daily rentals against `temp_c`, coloured by year, with marker shape as a second cue (slide *Relationships: scatter plots*), or as small multiples, one panel per year (slide *Small multiples: one panel per group*).

Then look at your three titles: could each of them be wrong? A title that cannot be wrong, such as *Rentals by hour*, states no finding.

### Task 7 · One chart that explains

The charts of Task 6 were for you. Now pick one finding of Parts A and B, and draw one chart for people who have not seen the data, as on the slides *A chart from the notebook: what is wrong?* and *The same data, explained*.

1. **Message and audience.** Write down your message in one sentence, and who will see the chart: for example, your classmates at the World Café, or readers of a city newspaper.
2. **Form.** Choose the form that fits the message (slide *Which chart for which question?*).
3. **Checklist.** Go through the slide *Before you present a chart*: one message, stated in the title; the right form; honest axes; labels with units, and direct labels instead of a legend where you can; colour on purpose, safe for colour-blind readers, with a second cue and grey for context; and a source line with the data, its licence, your download date and n.
4. **Save it from code** as PNG with `dpi=300` and as SVG, in `labs/08/figures/` (slide *Styling and saving figures*). `savefig()` does not create the folder: create it first, for example with `Path("figures").mkdir(exist_ok=True)` after `from pathlib import Path`. Show the exploratory version and the explanatory version one below the other in your notebook.
5. **Five-second test.** Show your chart for five seconds to a classmate who has not seen your notebook. What did they read from it? Write down their answer, and what you changed afterwards.

<details>
<summary>Hint: direct labels and a source line</summary>

```python
ax.text(18.5, 500, "working days", color="#C25A43", va="center")    # next to the line, not in a legend
ax.text(0, -0.22, "Data: Capital Bikeshare 2011–2012, via UCI (CC BY 4.0), downloaded 11.12.26",
        transform=ax.transAxes, fontsize=9, color="grey")
```

With `transform=ax.transAxes`, (0, 0) is the bottom left corner of the axes and (1, 1) the top right, so the source line sits below the axes, whatever your data. Move it further down if it touches the axis label. `fig, ax = plt.subplots(layout="constrained")` makes room for it.

</details>

## Part D · Your project

### Task 8 · Your dataset at the World Café

On 18.12.26, your team splits up over four tables, one for each stage of your pipeline. After each of three rounds, everybody moves on to the next table. At every table you visit, you pitch your team's work in one minute: what you did, one number, one problem. Each of you visits three of the four tables, so each of you must be able to give every pitch, not only the one for the part you built. Two tables ask for exactly what this lab practises. At table C, *Integration*, you show the key you join on and your match rate: how many rows matched, and how many were left over. At table D, *The dataset*, you show its profile: what one row is, how many rows and columns, which time span. Prepare both in your team's repository, the way lab 3 taught you: on a branch, as a pull request that a teammate reviews. As a team, you also do what the lecture's lab slide asks: research questions answered with `groupby()` or `pivot_table()`, and charts that state their finding, one of each per person.

1. **Split the work.** Agree who prepares the profile (step 2) and who the join check (step 3). Each of you also takes one research question from your roadmap (steps 4 and 5), each a different one.
2. **Profile.** In your team's notebook, after the step that builds your dataset: what one row is, the number of rows and columns, the time span, whether every column has the type you intended, the share of missing values per column and why they are missing, `describe()` of the columns that measure something (not of codes or IDs), and the frequencies of your most important categories, with n. Summarise it at the top in two or three sentences, starting with *One row is …*
3. **Joins.** Give every `merge()` of your pipeline the relationship you expect, with `validate=`, and `indicator=True`. Report the match rate of each join: how many rows matched, how many were left over on each side, and why. If `validate=` stops your notebook, a key is not unique where you thought it was: fix the data, not the check. If you stack tables with `pd.concat()`, check that their columns match, and add a column that says where each row came from (slide *Stacking tables: pd.concat*). Write down what else you had to align between your sources, such as units, time zones or granularity, as in Task 3.
4. **Your question.** Answer your research question with `groupby()` or `pivot_table()`. Print the table, and write the answer as one sentence with a number. Check the n of every group before you compare them.
5. **Your chart.** Draw one chart for your question with the checklist of Task 7, and save it from code in your repository.
6. **Review.** Open a pull request for your steps, and request a review from a teammate. Review one of theirs: Does the title of the chart state the finding? Are the axes honest and labelled, with units? Is there a source? Does the number in the sentence match the table? Comment on at least one line, then approve or request changes.
7. **Your pitches.** Write `labs/08/README.md` in your own lab repository: links to your pull request and to the one you reviewed, and two one-minute pitches, one for table C and one for table D, built on your team's join check and profile: what your team did, one number, one problem. Rehearse them together: at the World Café, any of you may have to give either.

No team repository, or no dataset yet? Pick one dataset from the lecture's list other than Bike Sharing, and work in `labs/08/project.ipynb`: acquire it with code and note where it comes from, as in Task 1, profile it as in step 2, and answer one question with one chart, as in steps 4 and 5. In `labs/08/README.md`, write your pitch for table D.

<details>
<summary>Hint: <code>validate=</code> and <code>indicator=True</code></summary>

```python
merged = left.merge(right, on="key", how="left", validate="many_to_one", indicator=True)
merged["_merge"].value_counts()
```

`validate="many_to_one"` allows many rows per key on the left and at most one on the right. If a key appears twice on the right, `merge()` raises a `MergeError` instead of quietly duplicating rows. `_merge` says for every row whether it was found in both tables (`both`) or only in the left one (`left_only`). With `how="outer"`, you also see the rows of the right table that found no partner (`right_only`).

</details>

<details>
<summary>Hint: my profile shows numbers as text, or dates as text</summary>

Then the problem started when you read the file. German files often use `;` as separator, a decimal comma and a dot for thousands, and are not encoded in UTF-8. Read them again with `sep=";"`, `decimal=","`, `thousands="."`, `encoding="latin-1"` and `parse_dates=[…]` with `dayfirst=True`, as on the slides *read_csv: always check what you got* and *A German CSV file*. Then check `dtypes` again.

</details>

<details>
<summary>Hint: first look at the datasets of the lecture's list</summary>

Checked on 05.10.26. The files for Adult, Heart Disease and Car Evaluation are on the dataset pages, under **Download**, as zip archives: read them with `zipfile`, as in Task 1.

| Dataset | Read it | Rows × columns | Watch out for |
| --- | --- | --- | --- |
| [Adult](https://archive.ics.uci.edu/dataset/2/adult) | `adult.data` and `adult.test` with `header=None`, column names from `adult.names`, `skipinitialspace=True` and `na_values="?"`; `adult.test` also with `skiprows=1` | 32,561 + 16,281 = 48,842 × 15 | Missing values are written `" ?"`, with a space in front: without `skipinitialspace=True`, pandas finds none. In `adult.test`, the labels end with a full stop: `>50K.` |
| [Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease) | `processed.cleveland.data` with `header=None`, column names from `heart-disease.names`, and `na_values="?"` | 303 × 14 | `heart-disease.names` says missing values are `-9.0`, but the file writes `?`, 4 times in `ca` and twice in `thal`. About the target `num`, it contradicts itself: its section *Attribute Information* gives the values 0 and 1, its section *Relevant Information* 0 to 4, where 1 to 4 all mean disease. The file has 0 to 4. Most other columns are codes, too. |
| [Car Evaluation](https://archive.ics.uci.edu/dataset/19/car+evaluation) | `car.data` with `header=None`, column names from `car.names` | 1,728 × 7 | Every column is text, so `describe()` only counts. Its levels have an order that pandas does not know: use an ordered `pd.Categorical`, with the levels spelled as in the data. `car.names` writes `v-high`, `5-more` and `v-good`, the data `vhigh`, `5more` and `vgood`: levels copied from `car.names` turn those values into NaN. Each combination of features occurs exactly once; only `class` is unbalanced. |
| [Inside Airbnb](https://insideairbnb.com/get-the-data/), Berlin | `listings.csv.gz`, the detailed listings of the latest snapshot | 12,776 × 90 in the snapshot of 26.06.26 | `price` is text such as `$160.71`, although the prices are in euros, and a third of them are missing: do not fill them with 0. Host names, and sometimes names and addresses in `license`: personal data. The site asks you to download the data once and not to republish it. |
| [COVID-19](https://catalog.ourworldindata.org/garden/covid/latest/compact/compact.csv), Our World in Data | the file at the link, with `parse_dates=["date"]` and only the columns you need (`usecols=`) | 617,667 × 61 on 05.10.26 | 182 MB, updated every two weeks: download once. Among the 262 entities are continents, income groups and the World: `continent.notna()` keeps the 239 countries. Many countries report weekly, so `new_cases` is 0 on six days and the whole week on the seventh. |
| [World Happiness](https://worldhappiness.report/data-sharing/) | `WHR26_Data_Figure_2.1.xlsx` with `pd.read_excel(url, sheet_name=0, storage_options={"User-Agent": "Mozilla/5.0"})`, after `pip install openpyxl` | 2,116 × 13 | Without the `User-Agent`, the server answers 403. 2011 to 2025, but 2013 is missing, and the columns that explain the score are empty before 2019. Swaziland (until 2020) and Eswatini (from 2021) are one country. |

Licences differ, too. UCI publishes its three datasets under CC BY 4.0. Inside Airbnb names CC BY 4.0 at the top of its page and waives all rights at the bottom of the same page. Our World in Data licenses its own data under CC BY, but each column keeps the licence of its source (`compact.meta.json`). The World Happiness Report asks you to cite it, but states no licence. Write down what you found, as in Task 1.

</details>

## Optional challenges

Work on them in `labs/08/`, in `bikes.ipynb` or in a notebook or script of their own. Downloads go to `data/raw/`.

**A · A model against a baseline, and against the future.** The fifth step of the lecture's lab slide: predict the daily rentals with scikit-learn from `temp_c`, `workingday`, `weathersit`, `mnth` and `yr`, as on the slide *The scikit-learn recipe*. Use the codes as they are, as numbers. Compare a `LinearRegression` and a `RandomForestRegressor(random_state=42)` with a [`DummyRegressor`](https://scikit-learn.org/stable/modules/generated/sklearn.dummy.DummyRegressor.html), which always predicts the mean of the training data (slide *Three models — and a baseline*). Use the mean absolute error and R² from `sklearn.metrics`. First split at random with `train_test_split(test_size=0.2, random_state=42)`. Then split by time: train on 2011, test on 2012. What happens to all three models, and why? Which split matches the way the model would be used?

**B · Back to the source.** Capital Bikeshare publishes every single trip in its [system data](https://capitalbikeshare.com/system-data): `2011-capitalbikeshare-tripdata.zip` (25 MB, one CSV file) and `2012-capitalbikeshare-tripdata.zip` (43 MB, four quarterly files, to stack with `pd.concat()`). Save both in `data/raw/`. Count the trips per day by the day they started, and compare with `cnt` in `day.csv`. On how many days do the two agree? Read the system data page to find out why. Which version would you cite in a report? Then read the [data licence agreement](https://capitalbikeshare.com/data-license-agreement): may you publish your own daily counts as a dataset? Compare it with the licence of the UCI dataset.

**C · Interactive.** Install plotly with `pip install plotly nbformat`: without nbformat, plotly cannot show its charts in a notebook. Draw the daily rentals with plotly express (slide *Interactive charts with plotly*), with the date, the temperature and the weather situation in the hover text, and save the chart with `write_html()`. The file contains all of plotly, about 5 MB; with `include_plotlyjs="cdn"`, it shrinks to about 50 kB, but then it needs an internet connection to show the chart. Hover over the deepest dips: which days are they? When would you send someone this file instead of your chart from Task 7?

**D · Your lab 5 scraper as a spider.** After `pip install scrapy`, rewrite your NHL scraper from lab 5 as a Scrapy spider, `labs/08/nhl_spider.py` (slide *Scrapy: a framework for crawling*): obey `robots.txt`, wait one second between requests, send your own `USER_AGENT`, and switch on `HTTPCACHE_ENABLED`, so that a second run sends no request to the site. Scrapy keeps this cache in `.scrapy/`: add that folder to your `.gitignore`. Take the column names from the table header, and follow every link in `ul.pagination`: Scrapy's duplicate filter drops the pages it has already seen. Export with `scrapy runspider nhl_spider.py -O nhl_scrapy.csv`, and compare the result with your `nhl.csv` from lab 5, after sorting both by `Year` and `Team Name`. Do you get 582 rows? If you get more, compare the first two `Crawled` lines of the log, and read what the [documentation of `start()`](https://docs.scrapy.org/en/latest/topics/spiders.html#scrapy.Spider.start) says about `start_urls`. How long do the first and the second run take? Careful: many tutorials and chatbots still begin a spider with `def start_requests(self)`. Scrapy 2.19 no longer calls it when there is no `start()`, and the spider scrapes nothing, without a warning. Write `async def start(self)` instead.

**E · Ask a chatbot.** Ask a chatbot what `season = 1` means in the UCI Bike Sharing dataset, and how to convert `temp` to degrees Celsius. Compare its answer with what you found in Tasks 2 and 3. Which description did it follow? Ask it for its source, and check the source. Log it in your `AI_USAGE.md`.

## Submission

> [!IMPORTANT]
> Commit these files:
>
> ```text
> <username>/data-integration-labs/
> └── labs/08/
>     ├── .gitignore         # data/raw/ and .venv/
>     ├── requirements.txt   # Task 1
>     ├── bikes.ipynb        # Tasks 1–7, with outputs
>     ├── figures/           # Task 7: your chart as PNG and SVG
>     ├── README.md          # Task 8: your pull requests and your pitches
>     ├── project.ipynb      # Task 8, only without a team repository or dataset
>     ├── data/raw/          # your downloads: not committed
>     └── .venv/             # your environment: not committed
>
> <your team>/<project>/
> └── …                      # Task 8: profile, joins, questions and charts, through reviewed pull requests
> ```
>
> Before you commit, check that:
>
> - `bikes.ipynb` runs from top to bottom after a kernel restart, and a second run downloads nothing,
> - every `assert` passes, and every answer is in a Markdown cell next to the code it is based on,
> - every chart of Tasks 6 and 7 has a title that states a finding, and your chart from Task 7 has units, a source and both files in `figures/`,
> - `git status` lists neither `data/raw/` nor `.venv/`,
> - your pull request has a review, and you have reviewed one (unless you have no team repository),
> - your `AI_USAGE.md` has an entry if you used AI tools.
>
> Finish the lab before the World Café on 18.12.26: your profile, your match rate and your charts are what you show at the tables.

## Resources

- pandas: [User Guide](https://pandas.pydata.org/docs/user_guide/index.html) · [Group by: split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html) · [Merge, join, concatenate and compare](https://pandas.pydata.org/docs/user_guide/merging.html) · [Reshaping and pivot tables](https://pandas.pydata.org/docs/user_guide/reshaping.html) · [Time series](https://pandas.pydata.org/docs/user_guide/timeseries.html)
- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [seaborn tutorial](https://seaborn.pydata.org/tutorial.html) · [matplotlib quick start](https://matplotlib.org/stable/users/explain/quick_start.html) · [plotly express](https://plotly.com/python/plotly-express/)
- [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html) · [statsmodels: formulas](https://www.statsmodels.org/stable/example_formulas.html) · [scikit-learn: Getting started](https://scikit-learn.org/stable/getting_started.html)
- Jake VanderPlas: [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) · Claus O. Wilke: [Fundamentals of Data Visualization](https://clauswilke.com/dataviz/), both free online
- The data: [Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) at UCI, [doi:10.24432/C5W894](https://doi.org/10.24432/C5W894) · Fanaee-T & Gama (2013): [Event labeling combining ensemble detectors and background knowledge](https://doi.org/10.1007/s13748-013-0040-3) · [Capital Bikeshare system data](https://capitalbikeshare.com/system-data) · [Open-Meteo historical weather API](https://open-meteo.com/en/docs/historical-weather-api), data under CC BY 4.0
