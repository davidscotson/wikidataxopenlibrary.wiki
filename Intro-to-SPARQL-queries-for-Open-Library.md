SPARQL queries and the [Wikidata Query Service] are real powertools for unlocking the data in Wikidata. They can be complicated, but luckily you can use them without having to write them from scratch.

## Using standard queries

Many useful standard queries can be accessed via the 'discuss' tab on a wikidata item. Anyone with occupation of 'writer' will automatically get some standard queries generated for you to click. They usually link to just the results, which have a slighly non-obvious menu on the right which lets you edit the query, download the data etc.

[Terry Pratchett's Discussion page](https://www.wikidata.org/w/index.php?title=Talk:Q46248&action=edit&redlink=1)

[A report on his co-authors](https://w.wiki/7Lps)

[His written works, ordered by how many different language wikipedias have articles about them](https://w.wiki/7Lpt)

## Modifying standard queries

Using the menu on the right, you can choose to edit the above results "visually". This gives you a point and click interface to adjust the current query. You can for example easily add a column that will display the Open Library ID if present to the report above about Terry Pratchett books, to do so:

1. Click "Edit Visually"
2. On the pop-up that appears click "+ Show"
3. In the text entry start typing "Open Library ID" and select it when it appears in the dropdown.

It should recalculate the results and display [Works by Terry Pratchett with Open Library IDs where available](https://w.wiki/7Lpu)

This (as of time of writing) reveals that:
1. Wyrd Sisters, Reaper Man & Men at Arms and several others have two Open Library IDs, one of which should be marked as a deprecated for the reason of being a redirect
2. The book with the most wiki links that doesn't yet have an Open Library ID is [The Unadulterated Cat](http://www.wikidata.org/entity/Q2068643)

This won't always work (trying similar with the list of co-authors will just give a nasty error message) but adding or changing fields can get you a long way without needing to actually write any "code".

## Build simple queries

The [Wikidata Query Builder](https://query.wikidata.org/querybuilder/) lets you build some queries via a UI.

For example [list of winners of any kind of Literary Award who are Humans](https://w.wiki/7LqN)

Similar to the prebuilt queries above, you can edit this with the menu on the right, to also show open library ids:

[list of winners of any kind of Literary Award who are Humans, with OLID if available](https://w.wiki/7LqU)


## Build complicated queries

If the simple queries above don't quite meet your needs, you can edit them with SPARQL via the menu as well. SPARQL editing can get complicated, but if you're familiar with SQL then you probably only need a few hints to get started:

1. The Wikidata SPARQL tutorial and documentation is quite good: <https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial>
2. The documentation above has lots of examples built in that you can open in the editor and tweak
3. The visual editor will still work as long as the query isn't to complicated, letting you change pre-built queries
4. The online editor has autocomplete search, so if when typing using ctrl-space lets you search for Qnumbers by name.

More complex topics probably deserve their own wiki page.