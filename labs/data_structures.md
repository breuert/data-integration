# Lab 6 · Data Structures

> [!NOTE]
> In the lecture, you met the structures in which Python holds data while a program works with it: lists, tuples, sets and dictionaries, classes of your own, and the DataFrame. In this lab, you choose between them and put them to work. First you go back to the dungeon of lab 2, and this time you build parts of the game yourself: its inventory, its treasures and its monsters. On the way, you find a bug that the game owes to a single choice of data structure. Then you answer the lecture's questions about the Citi Bike trips of Jersey City with nothing but Python's standard library, check your answers with pandas, and measure what your choice costs in time and memory.

## What you practise

| Task | What you do | Slides to look at again |
| --- | --- | --- |
| 1 | Predict what eight snippets do, then run and fix them | *Names are references, not boxes* · *Mutable vs. immutable* · *Common pitfalls with lists* · *Tuples: immutable sequences* · *Immutable — but only one level deep* · *A concrete class: Student* |
| 2 | Turn the game's inventory into lists and dictionaries, and find the game's bug | *The four built-in collections at a glance* · *Sorting: sort() vs. sorted()* · *Anatomy of a comprehension* · *Sets: unique elements, no order* · *Counting and grouping* |
| 3 | Rebuild treasures, potions and monsters as classes | *Anatomy of a class* · *Encapsulation: protect the object’s state* · *Inheritance: an EBook is a Book* · *Polymorphism: one interface, many types* · *Abstract classes: define the interface* · *Your own data structure: a Stack class* |
| 4 | Answer the lecture's Citi Bike questions with the standard library | *Practice: Citi Bike with plain Python* · *Records: a list of dictionaries* · *Sets in practice: comparing datasets* · *Counting and grouping* · *Dataclasses: classes for records* |
| 5 | Check your answers with pandas, and measure what your choice costs | *From built-ins to pandas* · *Selecting data: columns, loc and iloc* · *Filtering, sorting and counting* · *Why the choice matters* · *Time complexity at a glance* |

## Before you start

- You need Python 3.11 or newer and Jupyter. Up to the end of Task 4, you need nothing but Python's standard library: import only what comes with Python, such as `collections`, `csv`, `dataclasses` and `datetime`. Task 5 adds pandas: both pandas 2 and pandas 3 work.
- Run the shell commands of this lab in a terminal: Git Bash on Windows, and your terminal on macOS and Linux. Where a task asks for the output of a shell command, paste the command and its output into a Markdown cell of your notebook.
- Work in `labs/06/` in your lab repository `data-integration-labs`. Part A goes into `dungeon.ipynb`, Part B into `citibike.ipynb`. Create the file `labs/06/.gitignore` with this line:

  ```gitignore
  data/
  ```

- Download a fresh copy of the game and the lecture's trip data into `data/raw/`:

  ```bash
  cd labs/06
  mkdir -p data/raw
  cd data/raw
  curl -fL -O https://gitlab.com/slackermedia/bashcrawl/-/archive/master/bashcrawl-master.zip
  curl -fL -O https://s3.amazonaws.com/tripdata/JC-202410-citibike-tripdata.csv.zip
  unzip -q bashcrawl-master.zip
  unzip -q JC-202410-citibike-tripdata.csv.zip
  cd ../..
  ```

  You get the game in `data/raw/bashcrawl-master/` and the trips in `data/raw/JC-202410-citibike-tripdata.csv`. Ignore the folder `__MACOSX`: the Mac that packed the trip data added it. Leave the copy of the game that you played in lab 2 alone: while you played, the game renamed rooms and you built portals, so it no longer looks like the original.
- Chatbots and coding agents are allowed, as everywhere in this course: try it yourself first, then ask, and log what you used in your `AI_USAGE.md`. An agent writes `add_to_inventory()` in seconds. Whether its version changes your dictionary behind your back is for you to check: Task 1 shows you what to look for.
- You may write your answers in English or German.

## Part A · Back in the dungeon

Remember bashcrawl? In lab 2, you played it in the shell. Its rooms are directories, its scrolls are text files, and its treasures and monsters are scripts. What you carry and how healthy you are, the game keeps in two variables of your shell: your health points in `HP`, and your inventory in `I`, a single string of items separated by commas. This time, you build parts of the game yourself, in Python. Work in `dungeon.ipynb`.

The paths of the game's files in this part, such as `cellar/treasure`, start in `data/raw/bashcrawl-master/entrance`. To read a script, use `less`, or `grep -v '^$'` and the path: the game pads its scripts with hundreds of empty lines, so that `cat` shows only their end. Read the files, but run none of them except the one `./treasure` in Task 2: most scripts change the game, for example by revealing hidden rooms.

### Task 1 · Predict, then run

Each of these snippets does something its author did not mean. For each one:

1. Write down what you expect it to print, in a Markdown cell, before you run it.
2. Run it, and explain what happened in one or two sentences, with the words of the lecture: name, object, reference, copy, mutable, immutable, hashable.
3. Fix it, so that it does what its author meant.

```python
# 1 · The backpack
inventory = ["torch", "rope"]
backpack = inventory
backpack.append("sword")
print(inventory)
```

```python
# 2 · The backup
party = [["torch"], ["rope"]]
backup = party.copy()
backup[0].append("sword")
backup.append(["amulet"])
print(party)
```

```python
# 3 · The grid
dungeon = [["."] * 3] * 3
dungeon[1][1] = "@"
print(dungeon)
```

```python
# 4 · Coins out
loot = ["coin", "coin", "ruby", "coin", "dagger"]
for item in loot:
    if item == "coin":
        loot.remove(item)
print(loot)
```

```python
# 5 · Picking up
def pick_up(item, bag=[]):
    bag.append(item)
    return bag

alice = pick_up("torch")
bob = pick_up("sword")
print(alice, bob)
```

```python
# 6 · Where have I been?
visited = {(0, 0): "entrance"}
position = [0, 1]
visited[position] = "cellar"
print(visited)
```

```python
# 7 · The hero
hero = ("Alice", ["torch"])
hero[1].append("sword")
print(hero)
hero[1] = ["shield"]
print(hero)
```

```python
# 8 · One item
items = ("amulet")
for item in items:
    print(item)
```

Then answer: Which two snippets stop with an error, and which six run without complaint and give a wrong result? Which of the two kinds of bug would you rather find in a script that cleans your project's data, and why?

<details>
<summary>Hint: copies of nested lists</summary>

`list.copy()`, `list(x)` and `x[:]` copy the outer list only. The inner lists are not copied: both lists hold references to the same inner lists. `copy.deepcopy()` from the module `copy` copies everything, all the way down.

</details>

<details>
<summary>Hint: running a snippet that stops with an error</summary>

Wrap it in `try`/`except`, so that your notebook still runs from top to bottom, and print the error:

```python
try:
    ...                        # the snippet
except Exception as error:
    print(type(error).__name__, error)
```

</details>

### Task 2 · Your inventory

At the end of the game, a player who had followed every instruction typed `echo $I` and got this:

```python
I = "armour,emerald,platinum,goblet,goldcoins,bracelet,silverkeys,7432,1765,2712,rags,coins,sword,amulet,,"
```

Your own inventory is in `labs/02/shell.md`, from lab 2. If it is not there, use `"crown,rags,fish,diamonds,sword,sword,amulet,"`, the inventory of a player who typed one command twice. Work with both. Steps 3 to 5 are classic exercises from Al Sweigart's book *Automate the Boring Stuff with Python*.

1. **From text to a list.** Split `I` at the commas. How many parts do you get, and how many items? Where do the empty parts come from? One of them comes from the game's first inventory command, `export I=amulet,$I`: why? Find the command that adds the other, with `grep -rn "export I=" data/raw/bashcrawl-master/entrance` in your terminal. Then write a function `parse_inventory(text)` that returns the items as a list, without the empty parts, with a list comprehension (slide *Anatomy of a comprehension*). Three items of the sample are numbers: the game asks you to remember them for a padlock. Split the items into numbers and things, with two comprehensions and `str.isdigit()`.
2. **The game's bug.** How does a treasure know that you have taken it already? Read `cellar/armoury/chamber/treasure`: after the comments, it searches your inventory with, in essence, `grep coins <<< $I`, that is, for the text `coins` anywhere in the string. Now take a player who opened the mausoleum in the graveyard before ever entering the chamber, and let them meet its treasure, in your terminal:

   ```bash
   cd data/raw/bashcrawl-master/entrance/cellar/armoury/chamber
   I="goldcoins,bracelet,silverkeys,7432,1765,2712,crystal,rags,sword,amulet,," ./treasure
   cd -
   ```

   What does the treasure tell them? In your notebook, store their inventory as `early`, and compare `"coins" in early` with `"coins" in parse_inventory(early)`. Could other items run into the same problem? Find every pair of items in which one name is part of the other, with a single comprehension that has two `for` clauses, in the sample and in your own inventory. Which data structure would have prevented this bug? Name two advantages that a set would have here.
3. **Count and show.** Count how often each item occurs: first by hand, with a dictionary and `get()`, then with a `Counter` (slide *Counting and grouping*). Then write `display_inventory(inventory)`, the book's *Fantasy Game Inventory*: it takes any dictionary of counts and prints it like this, here for the dictionary `stuff`:

   ```python
   stuff = {"rope": 1, "torch": 6, "gold coin": 42, "dagger": 1, "arrow": 12}
   ```

   ```text
   Inventory:
     42 gold coin
     12 arrow
      6 torch
      1 dagger
      1 rope
   Total number of items: 62
   ```

   The most frequent item comes first, and items with the same count are sorted alphabetically. Show your own inventory this way, too.
4. **Comma code.** Write `comma_code(items)`, the book's *Comma Code*, which turns a list into an English enumeration. These checks must pass:

   ```python
   assert comma_code([]) == ""
   assert comma_code(["amulet"]) == "amulet"
   assert comma_code(["sword", "amulet"]) == "sword and amulet"
   assert comma_code(["coins", "sword", "amulet"]) == "coins, sword, and amulet"

   items = ["coins", "sword", "amulet"]
   comma_code(items)
   assert items == ["coins", "sword", "amulet"], "comma_code() must not change its argument"
   ```

   Then print *You carry …* with the things in your own inventory, without the numbers.
5. **Loot, without side effects.** Write `add_to_inventory(inventory, added_items)`, the book's *List-to-Dictionary Loot Conversion*: it adds the items of a list to a dictionary of counts. Yours returns a new dictionary and leaves its argument alone:

   ```python
   inv = {"gold coin": 42, "rope": 1}
   dragon_loot = ["gold coin", "dagger", "gold coin", "gold coin", "ruby"]
   new_inv = add_to_inventory(inv, dragon_loot)
   assert new_inv == {"gold coin": 45, "rope": 1, "dagger": 1, "ruby": 1}
   assert inv == {"gold coin": 42, "rope": 1}, "add_to_inventory() must not change its argument"
   display_inventory(new_inv)
   ```

   Then write it a second time, in one line, with `Counter`. Many solutions on the web change `inventory` in place and return it. What would `inv is add_to_inventory(inv, dragon_loot)` give for them, and how could that bite you?

<details>
<summary>Hint: sorting by two things at once</summary>

`sorted()` compares the keys you give it, and tuples are compared element by element. So `key=lambda pair: (-pair[1], pair[0])` sorts the pairs of `items()` by their count, the highest first, and pairs with the same count by name.

</details>

<details>
<summary>Hint: numbers aligned to the right</summary>

An f-string pads a value to a width: `f"{42:>4}"` gives `"  42"`, four characters, aligned to the right.

</details>

### Task 3 · Treasures, potions and monsters

The game's encounters are scripts with rules. Read three of them: `cellar/treasure`, `cellar/armoury/potion` and `cellar/armoury/chamber/statue`. Then rebuild them as classes, with these simpler rules:

| Class | Its rule |
| --- | --- |
| `Treasure(item)` | The first meeting puts its item into the player's inventory. Every later one returns *This treasure has already been taken.* |
| `Potion()` | The first meeting heals the player by 5 HP. Every later one returns *You checked that bottle already.* |
| `Monster(name, damage, weapon)` | Every meeting with a monster that is not defeated costs the player `damage` HP. If the player survives and carries `weapon`, the monster is defeated, and later meetings cost nothing. |

1. **An inventory that guards itself.** Write a class `Inventory` that keeps a `Counter` in the protected attribute `_counts` (slide *Encapsulation: protect the object’s state*). It has the methods `add(item)` and `remove(item)`, and `remove()` raises a `ValueError` with a clear message if the item is not there. Give it special methods, as on the slide *Your own data structure: a Stack class*: `len(inv)` gives the number of items, duplicates included; `item in inv` tells whether an item is there; `for item in inv` walks through the names in alphabetical order; and `repr(inv)` shows the counts, such as `Inventory({'amulet': 1, 'sword': 2})`. `Inventory()` creates an empty inventory, `Inventory(["amulet", "sword"])` one with two items. Beware of snippet 5 of Task 1.
2. **A player with health.** Write `Player(name, hp=10)`, with an `Inventory` of its own in the attribute `inventory`. From outside, the health points can only be read, through the property `hp`. Only the methods `hurt(points)` and `heal(points)` change them, and they keep them between 0 and 15. A property `alive` tells whether the player has any health points left.
3. **Encounters.** Write an abstract class `Encounter` with a name and the abstract method `meet(player)`, which returns what happens as a string (slide *Abstract classes: define the interface*). Then write the three subclasses of the table. Each keeps its own state: has the treasure been taken, the bottle been checked, the monster been defeated?
4. **Play.** Run this game, and check how it ends:

   ```python
   def new_dungeon():
       return {
           "cellar": [Treasure("amulet")],
           "armoury": [Potion(), Treasure("sword")],
           "chamber": [Monster("statue", damage=5, weapon="sword"), Treasure("coins")],
       }

   ada = Player("Ada")
   dungeon = new_dungeon()
   for visit in [1, 2]:
       for room, encounters in dungeon.items():
           for encounter in encounters:
               print(f"{room:>8}: {encounter.meet(ada)}")

   assert ada.hp == 10
   assert list(ada.inventory) == ["amulet", "coins", "sword"]
   ```

   The loop calls `meet()` without ever asking what kind of encounter is in front of it. Which idea of the lecture is that? What would you have to change to add a fourth kind, say a `Trap`? Then show, with `try`/`except`, that `ada.hp = 100` and `Encounter("trap")` fail, and quote what Python answers.
5. **A second player.** Let Bob play in Ada's `dungeon`, after her. What happens to him, and why does every player need a dungeon of their own? Then give Bob a `new_dungeon()` of his own, in which he skips the armoury and enters the chamber twice. What should your loop do when a player dies?

<details>
<summary>Hint: an abstract class and a read-only property</summary>

```python
from abc import ABC, abstractmethod


class Encounter(ABC):
    def __init__(self, name):
        self.name = name

    @abstractmethod
    def meet(self, player):
        """What happens when the player meets this encounter, as a string."""
```

A subclass calls `super().__init__(name)` in its own `__init__`, as `EBook` does on the slide *Inheritance: an EBook is a Book*. For `hp`, look at the property `copies` on the slide *Encapsulation: protect the object’s state*: a property without a setter can be read, but not assigned.

</details>

## Part B · Citi Bike with plain Python

In the lecture, every question about the Citi Bike trips of Jersey City in October 2024 took a single line of pandas. Its practice slide asks you to answer them with nothing but the standard library first, and then to check your answers with pandas. That shows you what pandas does for you, and what your choice of structure costs. Work in `citibike.ipynb`.

### Task 4 · The lecture's questions, with the standard library

Up to the end of this task, import nothing that does not come with Python.

1. **Records.** Read `data/raw/JC-202410-citibike-tripdata.csv` with `csv.DictReader` into a list of dictionaries (slide *Records: a list of dictionaries*). How many trips are there? Of which type are the values of `start_lat` and `started_at`? How many trips have no start station, and how many no end station? The hints on the practice slide tell you what a missing station looks like.
2. **Stations as sets.** How many different start stations and end stations are there? Count them once with and once without the empty name. Which end stations never appear as a start station, and how many are they? Look at the first five in alphabetical order: where are they? Is there a start station that never appears as an end station? (Slide *Sets in practice: comparing datasets*.)
3. **Counting with tuples.** Find the five busiest start stations with a `Counter`. Then count the routes: the pairs of start and end station, with a tuple as the key, without the trips that lack a station. How many different routes are there, and which three are the most frequent? How many trips end where they started? Why can a route be a tuple, but not a list?
4. **A dataclass for trips.** Write a dataclass `Trip` (slide *Dataclasses: classes for records*), with at least the ride ID, the bike type, the start and end station, the start and end time as `datetime`, and whether the rider is a member. Give it a method `duration()`, which returns the minutes. Write a function `to_trip(row)` that turns one dictionary into a `Trip`, with `datetime.fromisoformat()` and `None` for a missing station, and build a list of all trips. Then:
   - Which are the shortest and the longest trip? Use `min()` and `max()` with a `key=`.
   - How many trips last longer than a day? What do they have in common?
   - How many trips started before 1 October? Compare the earliest start time with the earliest end time: which trips does the October file contain?
5. **Grouping.** Compute the mean and the median duration per bike type, with a `defaultdict(list)` and the module `statistics`, and then per type of rider. Why do the mean and the median differ so much? How do the means change without the trips that last longer than a day?

<details>
<summary>Hint: dates and durations</summary>

```python
from datetime import datetime

start = datetime.fromisoformat("2024-10-10 14:54:24.572")
end = datetime.fromisoformat("2024-10-10 15:04:07.657")
(end - start).total_seconds() / 60    # 9.718…
```

Subtracting two `datetime` objects gives a `timedelta`. Comparing the times as strings would work here, too, because ISO 8601 sorts like the dates it stands for, but only as long as every time is written exactly the same way.

</details>

<details>
<summary>Hint: a field that may be missing</summary>

In a dataclass, the type hint `end: str | None` says that the field holds a string or `None`. Python does not check type hints: they document what you mean.

</details>

### Task 5 · Check with pandas, and measure

1. **The same answers?** Read the file with `pd.read_csv()`, and answer the questions of steps 2, 3 and 5 of Task 4 again, with the methods on the slide *From built-ins to pandas* and with `groupby()`. Compare each answer with your answer from Task 4, with `assert`. Where do they differ at first, and why? What does pandas make of an empty field, and what do `nunique()`, `unique()` and `value_counts()` do with it?
2. **Label or position?** Sort the trips by `started_at`, and compare `loc[0]` with `iloc[0]` of the sorted table, as in the last question of the lecture's quiz. Which trip is each of them (slide *Selecting data: columns, loc and iloc*)?
3. **Speed.** Did any ride ID of November 2024 already appear in October? Download `JC-202411-citibike-tripdata.csv.zip` into `data/raw/` and unzip it, as you did with October's file. First check with a list of October's ride IDs: time the first 1,000 of November's IDs with `time.perf_counter()`, and estimate how long all of them would take. Then check all of them with a set, and time that, including the time it takes to build the set. How many ride IDs appear in both months? How many times faster is the set on your computer? The slide *Why the choice matters* measured a single lookup in a list of one million numbers and found the set about 170,000 times faster: why is your factor different? Explain with the slide *Time complexity at a glance* why the set wins, and why its lead grows with the size of the data.
4. **Memory.** How much memory do the October trips take as a list of dictionaries, and how much as a DataFrame? Measure the list with `tracemalloc` while you read the file, and the DataFrame with `memory_usage(deep=True)`. Compare both with the size of the file. What do `sys.getsizeof()` of your list and `memory_usage()` without `deep=True` measure, and what do they leave out (slide *Names are references, not boxes*)? If your pandas stores text with the package `pyarrow`, its two numbers are the same: why?

<details>
<summary>Hint: comparing decimal numbers</summary>

`statistics.mean()` and pandas add up the durations in different ways, so the last digit of a mean can differ. Compare decimal numbers with `math.isclose()`, not with `==`.

</details>

<details>
<summary>Hint: measuring time and memory</summary>

```python
import time
import tracemalloc

t0 = time.perf_counter()
...                                    # the code you want to time
print(f"{time.perf_counter() - t0:.3f} s")

tracemalloc.start()
...                                    # read the file
current, peak = tracemalloc.get_traced_memory()
tracemalloc.stop()
print(f"{current / 1e6:.0f} MB")
```

Your numbers depend on your computer, your Python and your pandas, and even on how you built your list. Compare orders of magnitude, not decimals.

</details>

## Submission

> [!IMPORTANT]
> Commit these files:
>
> ```text
> <username>/data-integration-labs/
> └── labs/06/
>     ├── .gitignore        # data/
>     ├── dungeon.ipynb     # Tasks 1–3, with outputs
>     ├── citibike.ipynb    # Tasks 4–5, with outputs
>     └── data/raw/         # the game and the trip data: not committed
> ```
>
> Before you commit, check that:
>
> - both notebooks run from top to bottom after a kernel restart, every `assert` passes, and every answer is in a Markdown cell next to the code it is based on,
> - `dungeon.ipynb` and Task 4 import nothing but Python's standard library,
> - your predictions in Task 1 are the ones you wrote before you ran the snippets: a wrong prediction that you explain is worth more than a right one,
> - `git status` lists no folder named `data`,
> - your `AI_USAGE.md` has an entry if you used AI tools.
>
> Finish the lab before 11.12.26: the Data Science Packages lab continues with pandas.

## Resources

- Python: the tutorial on [data structures](https://docs.python.org/3/tutorial/datastructures.html) and on [classes](https://docs.python.org/3/tutorial/classes.html) · [`collections`](https://docs.python.org/3/library/collections.html) · [`dataclasses`](https://docs.python.org/3/library/dataclasses.html) · [`abc`](https://docs.python.org/3/library/abc.html) · [`copy`](https://docs.python.org/3/library/copy.html) · [`csv`](https://docs.python.org/3/library/csv.html) · [`datetime`](https://docs.python.org/3/library/datetime.html) · [`statistics`](https://docs.python.org/3/library/statistics.html) · [`time`](https://docs.python.org/3/library/time.html) · [`tracemalloc`](https://docs.python.org/3/library/tracemalloc.html) · [`pathlib`](https://docs.python.org/3/library/pathlib.html)
- [TimeComplexity](https://wiki.python.org/moin/TimeComplexity), the Big-O of Python's built-in operations
- Al Sweigart: *Automate the Boring Stuff with Python*, 3rd edition, free online, chapters [Lists](https://automatetheboringstuff.com/3e/chapter6.html) and [Dictionaries and Structuring Data](https://automatetheboringstuff.com/3e/chapter7.html), with the practice programs of Task 2
- pandas: [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
- The data: [bashcrawl](https://gitlab.com/slackermedia/bashcrawl), under the GNU GPL 3.0 · [Citi Bike system data](https://citibikenyc.com/system-data), under the [Citi Bike data sharing policy](https://citibikenyc.com/data-sharing-policy): you may analyse the data and publish your results, but not the data themselves as a dataset
