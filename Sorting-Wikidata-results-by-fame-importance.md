One quick and dirty measure of the importance of a person in wikidata is the number of statements, external ids, or linked wikipedia articles that it has.

Some experimentation shows they're all fairly interchangeable, but I like to use external ids, as various national libraries have their own connections and so it seems to work well for authors.

Even with the author isn't 'famous' the number of external links is a good guide to how easy it is to find some more information about them to crosscheck who they are and what books they've written.

[A sample of 500 items with Open Library IDs, with counts of statements, external ids and wikipedia site links](
https://query.wikidata.org/embed.html#SELECT%20%3Fitem%20%3FitemLabel%20%3FitemDescription%20%3Fvalue%20%3Fst%20%3Fids%20%3Fsl%0AWHERE%0A%7B%0A%20%20SERVICE%20bd%3Asample%20%7B%20%3Fitem%20wdt%3AP648%20%3Fvalue.%20bd%3AserviceParam%20bd%3Asample.limit%2042%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fitem%20wikibase%3Astatements%20%3Fst%20%3B%20wikibase%3Aidentifiers%20%3Fids%20%3B%20wikibase%3Asitelinks%20%3Fsl%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22.%20%7D%0A%7D)