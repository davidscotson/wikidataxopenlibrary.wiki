Notes on how and why to connect OpenLibrary with Wikidata.

## Super short version:

### How

Use Wikidata for Web extension in your browser <https://github.com/fuddl/wd>

### Why

Wikidata is excellent on covering multiple languages

Wikidata has connections to many other databases of library-related content and allows cross-checking between them.

Wikidata provides a bridge to not-directly-book-related data e.g. books turned into oscar winning films.

Comparing data and spotting inconsistencies, duplicates and gaps compared with OpenLibrary can make Wikidata better and vice versa.

## Long version

Is the rest of the notes in this wiki when they get written. The basic strategy is

1. Connect items in the two databases (progress report: 225,525 authors, 15,881 works, 96,238 editions linked)

2. Spot gaps, duplicates and inconsistancies
* [Open Library IDs that don't look like Open Library IDs](https://www.wikidata.org/wiki/Wikidata:Database_reports/Constraint_violations/P648#%22Format%22_violations)
* [Open Library IDs attached to two different Wikidata IDs](https://www.wikidata.org/wiki/Wikidata:Database_reports/Constraint_violations/P648#%22Unique_value%22_violations)
* [Wikidata items with multiple Open Library IDs](https://www.wikidata.org/wiki/Wikidata:Database_reports/Constraint_violations/P648#%22Single_value%22_violations)
* TODO write some similar regularly generated reports on the Open Library side

3. Fix the issues found

4. Repeat
