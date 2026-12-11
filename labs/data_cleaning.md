# Lab 7 · Data Cleaning

> [!NOTE]
> In the lecture, the data you scraped last week turned out to need more work than it seemed: numbers stored as text, gaps that mean different things, one team under two names. In this lab, you do that work. You turn your NHL table from lab 5 into a dataset you can trust: cleaned by a script that never touches the raw data, checked by rules that run as code, with a mapping table for the teams that moved, and documented in a README. On the way, your two files from lab 5 show you three kinds of empty. Then you parse the directory of all schools in North Rhine-Westphalia with regular expressions, first with grep and sed, then in Python. Its problems are real: a date that seven in ten schools share, a pattern from the lecture that rejects hundreds of real web addresses, a column whose meaning depends on another one. Finally, you clean a source of your own project.

## What you practise

| Task | What you do | Slides to look at again |
| --- | --- | --- |
| 1 | Inspect your NHL table, and write down what must be true | *Five steps, many rounds* · *Inspect: a first look at new data* · *Look at the rows, not just the summary* · *Validity rules: write down what must be true* |
| 2 | Clean it with a script that never touches the raw data | *Raw data is read-only* · *Everything starts as text* · *Putting it together: the NHL table* · *Putting it together: a cleaning log* |
| 3 | Turn your rules into code, and investigate the rules that fire | *Validity rules: write down what must be true* · *When a rule fires, investigate* · *Validation as code* |
| 4 | One franchise, two names: write a mapping table | *Same team, different names* · *Fuzzy matching: helpful — and dangerous* · *Integrating sources* |
| 5 | Treat three kinds of empty, and document your dataset | *Missing values come in many disguises* · *Not applicable is not unknown* · *Strategies: delete, impute — or keep* · *Before regex: whitespace, case, Unicode* · *Document what you did* |
| 6 | Parse the school directory of NRW on the command line | *Regex on the command line: grep and sed* · *Metacharacters and escaping* · *Quantifiers — greedy and lazy* · *Groups, alternation and backreferences* · *Dates: one day, many spellings* |
| 7 | Read, validate and parse it in Python | *Spreadsheet traps* · *Regex in pandas: the .str methods* · *Patterns you can read* · *URLs* · *Dirty data: a field guide* · *Better: join on standard codes* |
| 8 | Clean a source of your project, through a reviewed pull request | *Where cleaning fits in your project* · *Checklist for your milestone 2 dataset* · *Cleaning with a coding agent* |

## Part A · Your NHL table, cleaned

In lab 5, you saved the NHL team stats as the page showed them: 582 rows, one for each team and season from 1990 to 2011. Now you turn them into a dataset, as a small project of its own, laid out as on the slide *Raw data is read-only*:

```text
labs/07/nhl/
├── data/
│   ├── raw/             ← nhl.csv and oscars.csv from lab 5: unchanged, read-only
│   └── processed/       ← written by src/clean.py
├── src/
│   └── clean.py         ← Tasks 2–5
├── franchises.csv       ← Task 4: your mapping table
├── explore.ipynb        ← Tasks 1, 3 and 4: look, test, ask
└── README.md            ← Task 5: what anyone needs to use your data
```

Set it up in the terminal:

```bash
cd labs/07
mkdir -p nhl/data/raw nhl/src
cp ../05/nhl.csv ../05/oscars.csv nhl/data/raw/
chmod a-w nhl/data/raw/*
```

`chmod a-w` takes away the permission to write, for everyone: from now on, not even an accident can change your raw data. On Windows, `chmod` may have no effect: mark both files as read-only in File Explorer instead (right-click, **Properties**, **Read-only**).

<details>
<summary>Hint: no <code>nhl.csv</code> or <code>oscars.csv</code> from lab 5</summary>

Finish Part A of lab 5 first: this lab builds on it. If your scraper still does not work, one request gets you the same table. The page accepts the parameter `per_page`, and all 582 rows fit on one page of 600:

```python
from io import StringIO

import pandas as pd
import requests

r = requests.get("https://www.scrapethissite.com/pages/forms/", params={"per_page": 600},
                 headers={"User-Agent": "your User-Agent from lab 5"}, timeout=30)
r.raise_for_status()
pd.read_html(StringIO(r.text))[0].to_csv("nhl.csv", index=False)
```

Do not hand the URL to `pd.read_html()` directly: it fetches the page with Python's `urllib`, and the site answers that with 403 Forbidden. For `oscars.csv`, you need Task 6 of lab 5: the page source does not contain the films.

</details>

### Task 1 · Look before you clean

Work in `nhl/explore.ipynb`, on the raw file, before you change anything.

1. **The checklist.** Go through the eight questions of the slide *Inspect: a first look at new data*, in a few cells: rows and columns, types, gaps, key, values, ranges, dates, documentation. Which type did pandas infer for each column? pandas 3 calls a text column `str`, pandas 2 `object`. Why is `OT Losses` a float, although no team ever lost half a game?
2. **Look at the rows.** For each numeric column, look at the three smallest and the three largest rows, with `nsmallest()` and `nlargest()`, as on the slide *Look at the rows, not just the summary*. One season sits at the low end of four columns. Which one, and why? Search the web for the season and *NHL*.
3. **Two things are missing.** `isna()` finds one of them: which column has gaps, and in which seasons? The other one it cannot find, because it has no rows at all. Count the teams per season for every season from 1990 to 2011, with `reindex(range(1990, 2012))`. Which season is missing, and why?
4. **What is Win %?** Divide `Wins` by `Win %` for a few teams from different seasons. What do you get? Then add up wins, losses and OT losses for the same teams, and compare. In which seasons do they not add up, and what is missing from the table?
5. **Write down the rules.** In a Markdown cell, write down at least eight rules that this table must satisfy, each in one sentence, as on the slide *Validity rules: write down what must be true*. Cover types, ranges, the key, completeness, at least one rule that compares columns within a row, and at least one rule about all teams of a season together. Task 3 turns them into code.

<details>
<summary>Hint: rules about a whole season</summary>

Every game has two teams. What follows for the sums of a season: of the goals for and the goals against, of the wins and the losses? And what about the number of games that each team plays?

</details>

### Task 2 · Clean with a script

Write `nhl/src/clean.py`: a script that reads `data/raw/nhl.csv`, cleans it and writes `data/processed/nhl.csv`. Start from the script on the slide *Putting it together: the NHL table*, but read your CSV file instead of the lecture's JSON. Your file is not the lecture's: lab 5 already stripped the cells, and `read_csv()` already turned the numbers into numbers. What is left to do? Run the script in `labs/07/nhl` with `python src/clean.py`.

1. **Names that say what they mean.** Rename the columns to short names in snake_case. First, try a rule for all columns at once:

   ```python
   df.rename(columns=lambda c: re.sub(r"\W+", "_", c.lower()).strip("_"))
   ```

   What does it make of `Win %` and of `+ / -`? Did pandas complain? Then write the mapping out as a dictionary instead: `team`, `year`, `wins`, `losses`, `ot_losses`, `win_pct`, `goals_for`, `goals_against`, `goal_diff`. Check with `assert` that the result has exactly these columns.
2. **Types.** Convert `ot_losses` to pandas' nullable integer type `Int64` (slide *Everything starts as text*). Why not `int`, and why not 0 for the empty cells?
3. **What the table does not say.** Add two columns: `games`, computed from `wins` and `win_pct`, and `ties`, the games that a team neither won nor lost. Both are whole numbers. Mind the empty OT losses before 1999: how were games lost in overtime counted then?
4. **A log.** After every step that can change the number of rows, record the step and the number of rows, as on the slide *Putting it together: a cleaning log*. The script prints the log at the end. A log that shows the same number after every step is a result, too: no row was lost or doubled.
5. **Rebuild.** Delete `data/processed/`, and run the script again: it must rebuild everything. Then try to change the raw data with `echo "fix" >> data/raw/nhl.csv`. What does your shell answer? If the command succeeds, your raw data is not protected: copy `nhl.csv` from lab 5 again, and protect it.

<details>
<summary>Hint: overtime losses before 1999</summary>

Until the 1999–2000 season, a team that lost in overtime got a plain loss: those games are part of `losses`. So for computing `ties`, an empty `ot_losses` counts as 0, but the column itself stays empty.

</details>

### Task 3 · Rules as code

1. **Checks.** Turn your rules from Task 1 into a function `check_nhl(nhl)` in `clean.py`, with one `assert` and a message for each rule, and call it before the script writes its result (slide *Validation as code*). Among your rules, at least these:
   - one row per team and season, and every season from 1990 to 2011 except 2004,
   - `goals_for` minus `goals_against` is `goal_diff`,
   - `win_pct` is `wins` divided by `games`,
   - OT losses are missing before 1999, and present from 1999 on,
   - no negative ties, and no ties from 2005 on,
   - in every season, all teams play the same number of games, the wins add up to the losses plus the OT losses, and the goals for add up to the goals against.
2. **A rule fires.** Write the rule for `win_pct` first as `nhl["win_pct"] == (nhl["wins"] / nhl["games"]).round(3)`. For how many teams does it fail? Print their exact quotient `wins / games`. Is the data wrong, or the rule (slide *When a rule fires, investigate*)? Fix whichever is wrong.
3. **Can your checks fail?** A check that never fails proves nothing, as you saw in lab 4. In `explore.ipynb`, break a copy of the processed data on purpose, once for each of two rules: for example, add a row twice, or fill the OT losses with 0. Show that `check_nhl()` stops each of them with the right message.

<details>
<summary>Hint: using <code>check_nhl()</code> in your notebook</summary>

```python
import sys

sys.path.insert(0, "src")   # makes src/clean.py importable
from clean import check_nhl

nhl = pd.read_csv("data/processed/nhl.csv", dtype={"ot_losses": "Int64"})
broken = nhl.copy()
broken.loc[0, "goal_diff"] += 1
try:
    check_nhl(broken)
    print("not caught")
except AssertionError as error:
    print("caught:", error)
```

For the import to work, `clean.py` must not start cleaning when it is imported: put the steps of the script into a function `main()`, and call it at the end, inside `if __name__ == "__main__":`. A CSV file does not store types, so `dtype=` gives `ot_losses` its type back (Task 5 explains why). After you change `clean.py`, run it again, so that you test the current data, and restart the kernel before you import it again.

</details>

<details>
<summary>Hint: rules per season</summary>

`groupby()` makes one row per season, and each rule becomes one line:

```python
season = nhl.groupby("year").agg(games=("games", "nunique"))
assert (season["games"] == 1).all(), "every team plays the same number of games in a season"
```

`nunique` counts the different values: 1 means that all teams of the season played the same number of games. Add the sums that you need for the other rules to the same `agg()`.

</details>

<details>
<summary>Hint: comparing rounded numbers</summary>

A number rounded to three decimals differs from its exact value by up to half a unit in the third decimal: 0.0005. Floating-point arithmetic adds a tiny error on top, so `(a - b).abs() <= 0.0005` still fails for some rows. `np.isclose(a, b, atol=0.0005)` also allows a small relative difference, `rtol`, which absorbs that error.

</details>

### Task 4 · One franchise, two names

On the slide *Same team, different names*, six franchises appear under two names, and one name belongs to two different teams.

1. **Names and seasons.** List the 35 team names, each with its first and last season and its number of seasons. Which names do not span all seasons from 1990 to 2011, and why not? Some teams joined the league later; others changed their name or moved. Which name disappears for many seasons and then comes back?
2. **Let the computer guess.** Five names do not appear in 2011. For each of them, ask `difflib.get_close_matches()` for the most similar names of 2011: once with the default cutoff, once with `n=3` and `cutoff=0`. For how many does it put the right franchise first? And what would it make of the Winnipeg Jets of 1990? Compare with the slide *Fuzzy matching: helpful — and dangerous*.
3. **The mapping table.** Write `franchises.csv`: one row per name and period, with the columns `team`, `first_year`, `last_year` and `franchise`. Call each franchise by its name in 2011. Generate a first version from the data with `groupby()`, then add what the data cannot know. The Winnipeg Jets need two rows.
4. **Join it.** In `clean.py`, add the column `franchise`: join `franchises.csv` on `team`, then keep the rows whose year lies in the period. Check with `assert`: as many rows as before the join, one row per franchise and season, 30 franchises.
5. **Answer.** In `explore.ipynb`, from `data/processed/nhl.csv`: which franchise won the most games from 1990 to 2011? Rank the franchises by their wins, and rank the team names by theirs. Which franchise moves up the most, and why?

<details>
<summary>Hint: a join on a period</summary>

`merge()` cannot compare a year with a period, so join first, then filter:

```python
franchises = pd.read_csv("franchises.csv")
n = len(nhl)
nhl = nhl.merge(franchises, on="team", how="left")
nhl = nhl[nhl["year"].between(nhl["first_year"], nhl["last_year"])]
assert len(nhl) == n, "every row must lie in exactly one period of its name"
```

`validate="many_to_one"` would stop this merge: why? The length check does its job instead. A row lost means a gap between your periods, a row too many means two periods that overlap.

</details>

<details>
<summary>Hint: where the mapping comes from</summary>

The data cannot tell you that the Quebec Nordiques became the Colorado Avalanche. Wikipedia's [list of defunct and relocated NHL teams](https://en.wikipedia.org/wiki/List_of_defunct_and_relocated_National_Hockey_League_teams) can, and so can the history pages of the clubs. Check every row of your table that maps one name to another against such a source, and name the source in your README.

</details>

### Task 5 · Three kinds of empty, and a README

Your two files from lab 5 contain three kinds of empty, and each needs a different treatment (slides *Not applicable is not unknown* and *Strategies: delete, impute — or keep*).

1. **OT losses before 1999.** The cell is empty. What does that mean? Look up when the league started to count overtime losses. Keep the cells empty, and say why in the README.
2. **The season 2004.** There is no row at all. What happened? What goes wrong if someone computes the mean wins per season over the years, or draws a line chart of them, without knowing it?
3. **`best_picture`.** Open one of the JSON files that lab 5 cached in `labs/05/data/raw/`. What did the API send for the films that did not win Best Picture? So what does an empty cell in this column of `oscars.csv` mean?
4. **Clean the Oscars, too.** Extend `clean.py`, so that it also reads `data/raw/oscars.csv` and writes `data/processed/oscars.csv`:
   - Strip the titles (slide *Before regex: whitespace, case, Unicode*). How many titles had spaces around them, and from which year?
   - Turn `best_picture` into `True` and `False`. Try `astype(bool)` first, and count the Best Pictures. What went wrong? Fix it.
   - Add a function `check_oscars()`: one row per film and year, exactly one Best Picture per year, at least one award, and no more awards than nominations.
   - Add both files to your log.
5. **The README.** Write `nhl/README.md`, as on the slide *Document what you did*:
   - *Source:* both URLs, the date and time of your scrape, your `User-Agent` and what `robots.txt` said, from your provenance cell in lab 5, and that `data/raw/` holds lab 5's files unchanged. Your provenance cell covers the NHL page only: for the Oscars, take the dates of your cached JSON files (`ls -l labs/05/data/raw/`).
   - *Rebuild:* the commands that rebuild `data/raw/` and `data/processed/` from scratch.
   - *Cleaning:* the log of your script, with the number of rows after each step, and what your checks guarantee, one line per rule.
   - *Known issues:* what a user of your data must know: the empty OT losses, the missing season, the derived columns `games` and `ties`, and the two Winnipeg Jets. How many games did a team play in which season? Look up why one season was so much shorter than the others, and why there are ties until 2003, and none from 2005 on.
   - *Columns:* a data dictionary for both files, with the name, type, unit and meaning of each column.
   - *Mapping:* what `franchises.csv` contains, and your source for it.

<details>
<summary>Hint: <code>astype(bool)</code></summary>

What is `bool(float("nan"))`? `s.eq(True)` is True exactly where a cell says True, and False everywhere else.

</details>

<details>
<summary>Hint: my <code>Int64</code> column is a float again</summary>

Read `data/processed/nhl.csv` back, and `ot_losses` is `float64` again. A CSV file stores text, not types: the empty cells come back as NaN, and NaN is a float. Your data dictionary says which type each column has, and whoever reads the file passes it on: `pd.read_csv(…, dtype={"ot_losses": "Int64"})`.

</details>

## Part B · Regular expressions: the schools of North Rhine-Westphalia

The school ministry of North Rhine-Westphalia publishes the basic data of every school in the state as open data, updated every day: the school number, type, name, address, phone and fax, e-mail address and homepage, its legal form, its municipality code and its coordinates. Four key tables explain the codes. The dataset is [Schulgrunddaten NRW](https://open.nrw/dataset/schulgrunddaten_nrw_1572515479) on Open.NRW, published by the Ministerium für Schule und Bildung des Landes Nordrhein-Westfalen under the [Datenlizenz Deutschland – Namensnennung – Version 2.0](https://www.govdata.de/dl-de/by-2-0). It is contact information, like the made-up contacts of many regex exercises, but real: more than 5,000 rows from an official register.

Download the file and three of the key tables into `labs/07/data/raw/`, with a pause between the requests, as in lab 2:

```bash
cd labs/07
mkdir -p data/raw
base=https://www.schulministerium.nrw.de/BiPo/OpenData/Schuldaten
for f in schuldaten key_schulformschluessel key_schulbetriebsschluessel key_rechtsform; do
  curl -fL -o data/raw/$f.csv $base/$f.csv
  sleep 1
done
echo "$(date +"%Y-%m-%d %H:%M") $base -> data/raw/" >> data/raw/SOURCES.txt
```

The data change every day, so your numbers may differ slightly from those in this lab, which were checked on 06.10.26. Your answers show parts of the data in public, and the licence asks you to name the source: start `schools.md` and `schools.ipynb` with an attribution line (TASL: title, author, source, licence), as in lab 1, and the date of your download.

### Task 6 · On the command line

Work in `labs/07`. Answer in `labs/07/schools.md`: for each question, the commands, their output, shortened with `head` where it is long, and your answer in one or two sentences.

1. **First look.** Look at the file with `head -n 3`, `file` and `wc -l`. How many schools does it list? What is the first line for? Every line should have the same number of fields: count them with `awk -F';' '{print NF}' data/raw/schuldaten.csv | sort | uniq -c`. Which lines differ, and why? Then list the column names with their numbers, with `sed -n 2p data/raw/schuldaten.csv | tr ';' '\n' | cat -n`. You need the numbers for `cut`.
2. **Greedy.** Every value stands in double quotes. Compare `grep -o '^".*"'` with `grep -Eo '^"[^"]*"'` on the file, each with `| head -n 3`. What does each pattern match, and why (slide *Quantifiers — greedy and lazy*)? With `-E`, the `grep` of Git Bash and Linux knows no lazy quantifiers: there, `.*?` is as greedy as `.*`. A class such as `[^"]`, *anything but a quote*, does their job in every `grep`. Then check with `cut`, `sort` and `uniq -d` that no school number occurs twice.
3. **Not every row is a school.** Count the rows per code in the column `Schulform`, and look the codes up in `data/raw/key_schulformschluessel.csv`. Which rows do not describe schools? How many are they? Where you are not sure about a code, decide, and say why.
4. **Homepages.** Extract all homepage addresses with a single `grep -Eo`. How many schools give one, and how many of the addresses use `https`? Which top-level domains other than `.de` occur, and how often?
5. **A rule with a backreference.** Every e-mail address looks like the school number followed by `@schule.nrw.de`. Check this rule for every line with one `grep` and a backreference, as on the slide *Groups, alternation and backreferences*, and count the lines that break it. Which lines does your command report? Are they a problem?
6. **Str. or Straße?** How are the street names in the column `Strasse` written? Count the abbreviations `Str.` and `str.`, and the streets with *Straße* written out. Then write the abbreviations out with `sed -E` and a backreference that keeps the case: `Str.` becomes `Straße`, and `str.` becomes `straße`. Check that none is left. Why do you cut out the column first? Run the same `sed` on the whole file, and look at the column `Homepage` afterwards.
7. **Dates.** Turn the column `Schulbetriebsdatum` into ISO 8601 with `sed -E` (`\3-\2-\1`, as on the slide *Groups, alternation and backreferences*). Which date occurs most often, and how many schools share it? Which are the earliest and the latest dates? Why does `sort` find them only after the conversion? Look at the rows with the latest dates and at their `Schulbetriebsschluessel`, and look that code up in `data/raw/key_schulbetriebsschluessel.csv`. What does the date mean in these rows?

<details>
<summary>Hint: commands for this task</summary>

| Command | What it does |
| --- | --- |
| `tail -n +3 file` | the file from line 3 on: without its two header lines |
| `cut -d';' -f10 file` | field 10 of every line, with `;` as the separator. `-f3-5` takes fields 3 to 5 |
| `grep -o` · `-c` · `-v` · `-i` · `-E` | print only the match · count the matching lines · lines that do not match · ignore case · extended syntax, in which `+ ? \| {} ()` work without backslashes |
| `sed -E 's/(…)x/\1y/'` | replace, where `\1` stands for the text that group 1 matched |
| `sort \| uniq -c \| sort -rn` | count each value, the most frequent first |
| `diff a b` | the lines in which two files differ |

`cut` keeps the quotes: the code in field 2 is `"0A"`, not `0A`.

</details>

<details>
<summary>Hint: a backreference in <code>grep</code></summary>

`\1` matches the same text as group 1, wherever it comes later in the line. A pattern that starts with `^"([0-9]{6})";` captures the school number in the first field. What must follow later in the line for the rule to hold? Escape the dots, and use `-v` to see the lines that break the rule.

</details>

<details>
<summary>Hint: <code>file: command not found</code></summary>

Check the encoding with `iconv` instead, as in lab 2: `iconv -f UTF-8 -t UTF-8 data/raw/schuldaten.csv > /dev/null` prints nothing if the file is valid UTF-8, and an error message if it is not.

</details>

### Task 7 · In Python

Continue in `labs/07/schools.ipynb`.

1. **Read it right.** Read the file with `pd.read_csv(…, sep=";")` and nothing else, and look at `shape` and `columns`. What do you get? Fix it. Then look at `dtypes` and at the first rows: what happened to the area code `0234` and to the municipality code `05911000` (slide *Spreadsheet traps*)? Read every column as text, with `dtype=str`, and remove the empty last column. What did pandas do with the text `null` in the column `EPSG` (slide *Missing values come in many disguises*)? Check with `assert` that you have 24 columns and as many rows as `wc -l` counted, minus the two header lines.
2. **Rules as patterns.** Write a table of rules, as on the slide *Validity rules: write down what must be true*, and count the rows that break each one: with `str.fullmatch()` where a pattern can say it (slide *Regex in pandas: the .str methods*), and with `==` where the rule compares two columns:
   - the school number has six digits, and is unique,
   - the postcode has five digits and starts with 3, 4 or 5, as all postcodes in NRW do,
   - the municipality code has eight digits and starts with `05`, the code of NRW,
   - the area code is a 0 followed by two to four digits, or missing,
   - the e-mail address is the school number followed by `@schule.nrw.de`,
   - the date has the form `dd.mm.yyyy`,
   - the homepage matches the URL pattern on the slide *URLs*, or is missing.
3. **The rule that fires.** The URL rule rejects hundreds of addresses. Look at twenty of them, and sort them into groups by the reason. Count each group, with a pattern of its own or with `urllib.parse.urlparse()`. Which part of the lecture's pattern rejects each group? Were the addresses wrong, or the pattern? Write a rule that you would trust instead, with `urlparse()`.
4. **Several values in one field.** The column `Kurzbezeichnung` packs a place, an abbreviation of the school type and a short name into one field, such as `Köln, Gym Gymnasium Claudia Agrippina`. Extract the place with `str.extract()` and a named group, in a pattern written with `re.VERBOSE` and a comment for each part (slide *Patterns you can read*). Which rows does your pattern not parse? Compare the place with the column `Ort`: in how many rows do they differ, and why? `value_counts()` of the pairs shows it. How long can a `Kurzbezeichnung` be? Look at a few of exactly that length.
5. **Codes, kinds of rows, dates.** Join the key tables for `Schulform` and `Schulbetriebsschluessel` to the data, with `validate=` and `indicator=True`, as on the slide *Better: join on standard codes*. Does every code find its key? Remove the rows that are not schools (Task 6), and the schools that are not in operation: closed, not yet open, or resting. How many schools remain? Then parse `Schulbetriebsdatum` with `pd.to_datetime()` three times (slide *Dates: one day, many spellings*): without `format=`, inside `try`/`except`, so that you can print the error and your notebook still runs; with `format="mixed"`; and with the right format. In how many rows does `"mixed"` disagree with the right format? Which do you prefer: an error, or a wrong date? Finally, what does the date mean for each code of `Schulbetriebsschluessel`? Could you use it to find the oldest school in NRW?

<details>
<summary>Hint: <code>fullmatch()</code> and missing values</summary>

What does `str.fullmatch()` return for a missing value? In pandas 2 it returns NaN, and a column with NaN cannot select rows. In pandas 3 it returns False. Decide for every rule: `na=False` if a missing value breaks it, `na=True` if a missing value is allowed.

</details>

<details>
<summary>Hint: <code>re.VERBOSE</code></summary>

In a verbose pattern, Python ignores spaces and line breaks, and `#` starts a comment, as in the date pattern on the slide *Patterns you can read*. A space that you want to match must therefore be written as `\s` or as a class, `[ ]`. `str.extract()` accepts the compiled pattern, and turns each named group into a column of the same name.

</details>

<details>
<summary>Hint: joining on codes</summary>

The key tables have the same traps as the main file: read them the same way. Read the codes as text on both sides, because `"02"` and `2` never match. In `key_schulformschluessel.csv`, the codes are called `Schluessel`, and the column with the names is called `Schulform`, like the codes in the main file: rename both before you join, for example to `Schulform` and `Schulform_name`. `validate="many_to_one"` stops the merge if a code occurs twice in a key table, and `indicator=True` adds the column `_merge`, which tells you for each row whether its code was found.

</details>

## Part C · Your project

### Task 8 · Clean a source of your project

Milestone 2 asks for your dataset: cleaned, validated, documented, and rebuilt from the raw data by one script (slide *Checklist for your milestone 2 dataset*). On 11.12.26, lab 7 profiles your dataset and checks your joins for the World Café. Today you clean it, the way you cleaned the NHL table. Work in your team's repository, on a branch.

1. **Split the work.** Each of you takes one source from your roadmap, or one part of a big source.
2. **Raw stays raw.** Your source sits in `data/raw/`, as downloaded, read-only and out of Git. A script downloads it: your `get_data.sh` from lab 2, your scraper from lab 5, or a cell at the top of your notebook.
3. **Look, then write rules.** Go through the checklist of Task 1 with your source, and write down at least six rules: at least one about the key, one that compares columns, and one about missing values.
4. **Clean in code,** in a script or a notebook that runs from top to bottom and writes `data/processed/`: a log with the number of rows after every step; missing values counted, explained, and kept or flagged, never filled with 0 or invented; mapping tables as files in the repository; nothing edited by hand.
5. **Check in code.** Every rule is an `assert` with a message, at the end of the cleaning. Show for one rule that it can fail. Investigate every rule that fires: was the data wrong, or the rule?
6. **Document.** Add a section for your source to your project's README: where it comes from, how to rebuild it, the cleaning log with its counts, the known issues and a data dictionary.
7. **Review.** Open a pull request, and request a review from a teammate. Review one of theirs with the lecture's checklist: Does one command rebuild the processed data from the raw data? Is every removal in the log, with a count and a reason? Are the missing values explained? Has any raw data ended up in Git? Comment on at least one line, then approve or request changes.
8. **Report.** In `labs/07/README.md` in your lab repository, link your pull request and the one you reviewed, and write three to five sentences: which rule fired, what you found, and what you decided.

No team repository, or no data yet? Clean the Citi Bike trips of Jersey City from November 2024 in `labs/07/project/`, with the same steps: the file `JC-202411-citibike-tripdata.csv.zip` from the [Citi Bike system data](https://citibikenyc.com/system-data). The lecture cleaned October.

<details>
<summary>Hint: <code>Multiple files found in ZIP file</code></summary>

The archive of November 2024 contains a second, hidden file, `__MACOSX/._JC-202411-citibike-tripdata.csv`, which a Mac added when the archive was made. So `pd.read_csv()` does not know which file to read. Open the archive with Python's `zipfile` module, and name the file:

```python
import zipfile

with zipfile.ZipFile("data/raw/JC-202411-citibike-tripdata.csv.zip") as z:
    trips = pd.read_csv(z.open("JC-202411-citibike-tripdata.csv"))
```

</details>

<details>
<summary>Hint: my source hardly needs cleaning</summary>

Then your rules are your evidence. A rule that passes on every row tells a user something true about your data, as long as you have shown that it can fail. And look closer: for missing rows, as in the season 2004, for codes without a key table, and at both ends of every numeric column.

</details>

<details>
<summary>Hint: cleaning with an agent</summary>

Give it the rules from the slide *Cleaning with a coding agent* and your team's `AGENTS.md` from lab 4: the agent writes code and never edits data, prints the number of rows after every step, and flags instead of dropping. Review its diff as you would review a teammate's, and log it in your `AI_USAGE.md`.

</details>

## Optional challenges

**A · Let an agent clean it.** Copy `nhl/data/raw/` into a new folder, start your coding agent there in the mode that asks before acting, and give it the prompt from the slide *Cleaning with a coding agent*, adapted to the NHL table. Do not tell it what you found. Compare its script with yours: Did it fill the OT losses with 0? Did it notice the missing season, the ties, the two Winnipeg Jets? Run your `check_nhl()` on its result. Log it in your `AI_USAGE.md`.

**B · Clean without code.** Install [OpenRefine](https://openrefine.org/download) and open `schuldaten.csv` in it: set the separator, skip the first line, and keep every cell as text. Explore the columns `Ort` and `Schulform` with text facets, and cluster `Schulbezeichnung_1` (slide *OpenRefine: cleaning without code*). Which clusters does OpenRefine propose, and which would you merge? Write out the street abbreviations of Task 6 with a GREL expression. Then export the history of your operations as JSON, save it as `labs/07/openrefine-history.json`, and compare it with your `sed` command: which of the two would you rather run again on tomorrow's file?

**C · Integrate the countries.** The lecture joined the 250 countries of the page that lecture 5 scraped, [scrapethissite.com/pages/simple/](https://www.scrapethissite.com/pages/simple/), with the country list of the World Bank (slides *Matching by name: 177 of 250* to *Even codes need cleaning*). Scrape the page once, and rebuild the join on the ISO codes in the flags, with both fixes, for Norway and for Namibia. Then explain every country that is left without a partner, on both sides: which are territories that the World Bank does not list, and which World Bank entry covers two of the scraped ones? Finally, add the population of the latest year from the World Bank's indicator `SP.POP.TOTL` (`https://api.worldbank.org/v2/country/all/indicator/SP.POP.TOTL?format=json&mrv=1&per_page=400`), and compare it with the scraped population. Which ten countries differ the most, in percent? What does that tell you about the timeliness of the scraped data (slide *Data quality: six dimensions*)?

**D · Fourteen years, one table.** The city of Cologne publishes its bike counts as one file per year, from 2009 to 2022: the optional challenge B of lab 2 shows how to find all links. Clean them into one tidy table with the columns `year`, `month`, `station` and `cyclists` (slide *Tidy data: one shape for every dataset*). Read each file with the right encoding, separator and thousands separator, turn the stations from columns into rows with `melt()`, and stack the years with `pd.concat()`. Check every totals row against the sum of its months: how many disagree? Find the file whose header names the wrong year, the station whose counts repeat a whole year, and the two months of 2020 in which one station reports the numbers of another. How many stations count in each year?

## Submission

> [!IMPORTANT]
> Commit these files:
>
> ```text
> <username>/data-integration-labs/
> └── labs/07/
>     ├── .gitignore            # data/
>     ├── nhl/
>     │   ├── src/clean.py      # Tasks 2–5
>     │   ├── franchises.csv    # Task 4
>     │   ├── explore.ipynb     # Tasks 1, 3 and 4, with outputs
>     │   ├── README.md         # Task 5
>     │   └── data/             # raw/ from lab 5, processed/ from clean.py: not committed
>     ├── schools.md            # Task 6
>     ├── schools.ipynb         # Task 7, with outputs
>     ├── README.md             # Task 8: your pull requests and what you found
>     ├── project/              # Task 8, only without a team repository or data
>     └── data/raw/             # the school data: not committed
>
> <your team>/<project>/
> └── …                         # Task 8: cleaning, rules and README section, through a reviewed pull request
> ```
>
> Before you commit, check that:
>
> - after you delete `nhl/data/processed/`, `python src/clean.py` in `labs/07/nhl` rebuilds it, and every `assert` passes,
> - `explore.ipynb` and `schools.ipynb` run from top to bottom after a kernel restart, and every answer is in a Markdown cell next to the code it is based on,
> - every answer in `schools.md` shows the commands and their output, and `schools.md` and `schools.ipynb` start with the attribution line,
> - `git status` lists no folder named `data`,
> - your pull request has a review, and you have reviewed one (unless you have no team repository),
> - your `AI_USAGE.md` has an entry if you used AI tools.
>
> Finish the lab before 11.12.26: the Data Science Packages lab profiles and joins the data that you clean in Task 8, and milestone 2 is due on 18.12.26.

## Resources

- Erhard Rahm and Hong Hai Do (2000): [Data cleaning: problems and current approaches](http://sites.computer.org/debull/A00DEC/A00DEC-CD.pdf), IEEE Data Engineering Bulletin 23(4), pages 3–13 · Hadley Wickham (2014): [Tidy data](https://doi.org/10.18637/jss.v059.i10)
- pandas: [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html) · [Nullable integer data type](https://pandas.pydata.org/docs/user_guide/integer_na.html) · [Working with text data](https://pandas.pydata.org/docs/user_guide/text.html) · [`read_csv()`](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
- Regular expressions: Python's [Regular Expression HOWTO](https://docs.python.org/3/howto/regex.html) and [`re`](https://docs.python.org/3/library/re.html) · [RegexOne](https://regexone.com/), interactive lessons · [regex101](https://regex101.com/), to test and explain a pattern: choose the Python flavour
- Python's [`difflib`](https://docs.python.org/3/library/difflib.html) and [`urllib.parse`](https://docs.python.org/3/library/urllib.parse.html)
- [OpenRefine](https://openrefine.org/), with its [clustering methods](https://openrefine.org/docs/technical-reference/clustering-in-depth) · [The Quartz guide to bad data](https://github.com/Quartz/bad-data-guide)
- The data: [NHL team stats](https://www.scrapethissite.com/pages/forms/) and [Oscar winning films](https://www.scrapethissite.com/pages/ajax-javascript/) on scrapethissite.com · [Schulgrunddaten NRW](https://open.nrw/dataset/schulgrunddaten_nrw_1572515479), Ministerium für Schule und Bildung NRW, [Datenlizenz Deutschland – Namensnennung – Version 2.0](https://www.govdata.de/dl-de/by-2-0) · [Citi Bike system data](https://citibikenyc.com/system-data) · [World Bank Indicators API](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation)
