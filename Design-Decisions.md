# Design Decisions

## Search Engine
For simplicity, this project uses Postgres Full Text Search. We are already using Postgres as DB anyway. If you want to integrate another search engine like Elastic Search, consider looking at [HayStack][haystack].


[haystack]: http://haystacksearch.org.