# Lab 5 · Web Scraping

> [!NOTE]
> In the lecture, one request was enough: all 250 countries are on a single page. In this lab you scale up. The NHL team stats on [scrapethissite.com](https://www.scrapethissite.com/pages/forms/) are spread over many pages, so your scraper has to find and fetch all of them. Every one of those requests reaches a real server, so you check `robots.txt`, identify your scraper, pause between requests and download each page only once. Before you answer questions with pandas, you check that your data is complete. A second page loads its data with JavaScript, and there you call the JSON API the page itself uses. Finally, you check a source for your own project.
>
> In the Data Cleaning lab on 04.12.26, you continue with the NHL data you scrape today.

## What you practise

| Task | What you do | Slides to look at again |
| --- | --- | --- |
| 1 | Inspect the page, check `robots.txt` | *Browser developer tools* · *Checking robots.txt in Python* |
| 2 | Fetch all pages: politely, once, without knowing how many there are | *Pagination: many pages, one URL pattern* · *Robust requests: sessions, headers, errors* · *Fetch once, parse often* |
| 3 | Parse the table, save it as CSV | *Finding elements: find, find_all, select* · *The complete scraper* |
| 4 | Check that your data is complete, document where it comes from | *Common pitfalls* · *Shortcut for tables: pandas.read_html()* · *From scraper to dataset* |
| 5 | Answer questions with pandas | *A first example: store* |
| 6 | Use a hidden JSON API | *Static and dynamic pages* · *Find the hidden API in the Network tab* |
| 7 | Check a source for your project | *Before you scrape: climb the data ladder* · *Before you run your scraper: a checklist* |

## Before you start

- You need Python 3.11 or newer, Jupyter and the packages from the lecture. `pandas.read_html()` needs `lxml`.

  ```bash
  pip install requests beautifulsoup4 pandas lxml
  ```

- Work in a folder `labs/05/` in your GitHub repository. Create the file `labs/05/.gitignore` with this line, so the pages you download stay out of Git:

  ```gitignore
  data/raw/
  ```

- Coding agents are allowed, as everywhere in this course: try it yourself first, then ask, and log what you used in your `AI_USAGE.md`. An agent can draft the boilerplate, but you check its selectors against the real HTML and its output against the page.

## Part A · NHL team stats since 1990

Target: <https://www.scrapethissite.com/pages/forms/>, a sandbox built for practising web scraping. Work in a notebook `nhl.ipynb`.

### Task 1 · Look before you scrape

1. Open the page in your browser and inspect it with DevTools (F12). Find out:
   - which element holds one row of the table, and which classes its cells have,
   - where the column names are,
   - how the URL changes when you click through the pages, and when you use the search box.

   Write your findings in a Markdown cell at the top of your notebook: the selectors you will use and the URL pattern.
2. Check `robots.txt` in Python, as in the lecture: download the file yourself and pass it to `RobotFileParser.parse()`. Then use `can_fetch()` with your scraper's name to show that the NHL page is allowed and that `/lessons/` is not. Testing both tells you that the parser really works. Does the file set a `Crawl-delay`? Write down the date of your check.

### Task 2 · Fetch every page, politely and only once

1. **Identify yourself.** Send all requests through one `requests.Session` with a descriptive `User-Agent` and a timeout, and stop on errors with `raise_for_status()`. You may reuse `fetch()` from the lecture.
2. **Fetch once, parse often.** Write a function `get_page(n)` that returns the HTML of page `n`. It reads the page from `data/raw/` (e.g. `data/raw/forms_01.html`) if it is there. Otherwise it downloads the page, saves it and then pauses for 1–3 seconds. Reading from the cache needs no pause.
3. **Paginate.** Your code must find out by itself how many pages there are, so do not type in the number. Two of the stop signals from the lecture work here: the highest page number in the pagination links, or the first page without rows. Stay with 25 rows per page. The URL also accepts `per_page`, but the point here is to practise pagination.
4. **Test small, then scale up.** Develop with a limit of two pages and remove it once everything works. Give every loop a hard upper limit (say, 100 pages), so that a bug can never send requests without end.
5. **Count your requests.** Print how many pages came from the server and how many from the cache. Run your notebook twice: the second run must not download a single page.

<details>
<summary>Hint: my loop does not stop</summary>

Open a page number that is too large in your browser. You get an empty table with status 200, not a 404. Your loop cannot rely on an error to stop.

</details>

### Task 3 · Parse the table and save it

1. Write a function `parse_page(html)` that returns the rows of one page, using Beautiful Soup.
2. Take the column names from the table header (`<th>`) instead of typing them. Then they are exactly as on the page.
3. Keep the text of each cell as it is, without the surrounding whitespace (`get_text(strip=True)`). Leave empty cells empty: do not fill in 0 or anything else. pandas converts the numbers when it reads the CSV file.
4. Save all rows of all pages as `nhl.csv`, with one header line and without the DataFrame index.

### Task 4 · Check your data, then document it

A scraper fails silently: a pagination bug or a changed layout gives you a wrong CSV file, not an error message. Write your checks as `assert` statements, so that your notebook stops when one of them fails:

1. Every page except the last has exactly 25 rows.
2. Every page has the same table header, and every row has one cell per column.
3. No team appears twice in the same season (`Team Name` and `Year`).
4. **Two parsers, one result.** Parse your cached pages a second time with `pandas.read_html()`, without downloading anything, and assert that the result equals `pd.read_csv("nhl.csv")`.
5. Pick three random rows with `sample(3)` and compare them with what your browser shows.

Which column has empty cells, and in which seasons? Write it down, but leave the cells empty. Missing values are a topic of the next lecture.

Then add a Markdown cell on the origin of your data: the URL, the date and time of the download, the number of pages, your `User-Agent`, what `robots.txt` said, and any terms of use you found on the site. The Data Cleaning lab turns this into a README.

<details>
<summary>Hint: comparing with <code>read_html()</code></summary>

```python
from io import StringIO

check = pd.concat(
    [pd.read_html(StringIO(get_page(n)))[0] for n in range(1, n_pages + 1)],
    ignore_index=True,
)
assert check.equals(pd.read_csv("nhl.csv")), "Beautiful Soup and read_html disagree"
```

`n_pages` is the number of pages your code found in Task 2. Since `get_page()` reads from the cache, this check sends no requests.

</details>

<details>
<summary>Hint: I have more rows than I should</summary>

Did you follow the `»` link from page to page? Look closely at where it points on the very first page.

</details>

### Task 5 · Answer with pandas

Load `nhl.csv` with pandas and answer with DataFrame methods instead of counting by hand:

1. Who had the most wins in 1990, 2000 and 2010?
2. How many teams played in 1991, 2001 and 2011?

Print the results and write each answer as one sentence in a Markdown cell.

<details>
<summary>Hint: useful pandas methods</summary>

Boolean indexing (`nhl[nhl["Year"] == 1990]`), `sort_values()`, `nlargest()`, `idxmax()`, `value_counts()` or `groupby().size()`. pandas gets a lecture of its own on 11.12.26. Until then, [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) covers what you need.

</details>

## Part B · Oscar winning films: a hidden API

### Task 6 · Look past the HTML

Target: <https://www.scrapethissite.com/pages/ajax-javascript/>. Continue in `nhl.ipynb`.

1. Show in your notebook that `requests` does not see the films: the page source contains no film titles.
2. Find the request that delivers the films: DevTools → *Network* → filter *Fetch/XHR* → click on a year. Write down its URL and parameters.
3. Read the available years from the year links in the page source instead of typing them.
4. Fetch the films of every year from the JSON endpoint with the same care as in Task 2: your session, a pause, and a cache such as `data/raw/films_2015.json`.
5. Combine all films in one DataFrame and check that their number matches the number of items in the page heading. Save the films as `oscars.csv`, as the API sent them, without cleaning.
6. Which film won the most Oscars? Which films won Best Picture, and how many Oscars did each of them win?

<details>
<summary>Hint: <code>best_picture</code></summary>

Look at the JSON closely: which films have a `best_picture` key at all?

</details>

## Part C · Your project

### Task 7 · Check a source

Milestone 2, your dataset, is due on 18.12.26, and web scraping is one of the ten criteria in the project rubric. Pick one website your team plans to scrape, and check it with the questions from the lecture's checklist. Answer in a few words each, in `labs/05/SOURCE_CHECK.md`:

1. **Source:** the URL, and which data you need from it.
2. **Data ladder:** is there a download or an API?
3. **robots.txt:** what does it say about the paths you need? On which date did you check?
4. **Terms of use:** what do they say? Is any of the data behind a login, a paywall or a CAPTCHA?
5. **Personal data:** does the data contain any? If so, how do you avoid or minimise it?
6. **Technique:** is the data in the page source, in a JSON request, or only in the rendered page? Which tool will you use?
7. **Effort:** how many requests does a full download need, and how long does it take with a pause of 2 seconds?
8. **Verdict:** scrape it, download it or use the API, ask the owner, or look for another source?

## Optional challenges

**A · Search and paginate.** The NHL page invites you to "build a web scraper that can conduct searches and paginate through the results". Write a function `search(query)` that sends the search form's query through the URL and follows the pagination of the results. Check that `search("New York")` returns exactly the rows that `nhl[nhl["Team Name"].str.contains("New York")]` finds in your CSV file. Your cache now has to tell different searches apart.

**B · Let an agent review your scraper.** Once your own version works, ask a coding agent to review your scraper, not to write a new one. Which suggestions do you accept, change or reject, and why? Log it in your `AI_USAGE.md`. Do not let the agent run the scraper unsupervised: every request it sends is your request.

## Submission

> [!IMPORTANT]
> Commit these files to your GitHub repository:
>
> ```text
> labs/05/
> ├── .gitignore        # contains data/raw/
> ├── nhl.ipynb         # Tasks 1–6, with outputs
> ├── nhl.csv
> ├── oscars.csv
> ├── SOURCE_CHECK.md   # Task 7
> └── data/raw/         # your cache: not committed
> ```
>
> Before you commit, check that:
>
> - your notebook runs from top to bottom without errors after a kernel restart, and a second run downloads nothing except `robots.txt`,
> - all `assert` checks pass, and your answers to Tasks 5 and 6 are in Markdown cells,
> - `git status` does not list `data/raw/`: anyone can rebuild it by running your notebook,
> - your `AI_USAGE.md` has an entry if you used AI tools.
>
> Finish Part A before 04.12.26: the Data Cleaning lab starts from your `nhl.csv`.

## Resources

- [requests](https://requests.readthedocs.io/en/latest/) · [session objects](https://requests.readthedocs.io/en/latest/user/advanced/#session-objects)
- [Beautiful Soup documentation](https://beautiful-soup-4.readthedocs.io/en/latest/)
- [`urllib.robotparser`](https://docs.python.org/3/library/urllib.robotparser.html)
- [`pandas.read_html()`](https://pandas.pydata.org/docs/reference/api/pandas.read_html.html) · [`pandas.DataFrame`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)
- Network tab: [Chrome DevTools](https://developer.chrome.com/docs/devtools/network) · [Firefox](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/)
- [The Carpentries: Introduction to web scraping](https://carpentries-incubator.github.io/lc-webscraping/), the lesson behind the lecture
