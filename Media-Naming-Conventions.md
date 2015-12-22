In order to increase the chance of success of correctly matching the metadata of a file, the file should follow a certain convention.

# Movies

* **omit** the names of actors and directors
* **include** the movie name and if possible the year of release at the end of the file name

For example **`The Hunger Games`**

Good:
```
The Hunger Games.ext
The.Hunger.Games.ext
The.Hunger.Games.2014.ext
```

Bad:
```
**Francis Lawrence** The Hunger Games.ext
The Hunger Games **Francis Lawrence**.ext
**2014**.The.Hunger.Games.ext
```

# TV Shows

* **omit** the names of actors and directors
* **include** the series name
* **if possible** include the year it started as well as the season and episode in the format `S01E01` (or `SEE / 101`)

For example **`Modern Family`**:

Good:
```
Modern Family 2009 S01E01.ext
Modern.Family.S01E01.ext
Modern.Family.101.ext
```
Bad:
```
Modern Family Steven **Levitan** s01e01.ext
Modern Family **season** 1 **episode** 1.ext
Modern Family **s1e1**.ext
```

------

Whilst it _is_ possible that the "bad" examples shown above can return correct matches, they often come from more expensive and rate-limited search, such as Google searches. Naming your files appropriately can speed up the identification process and increase the accuracy of it.