# evo-watch

Interactive index of wild plant populations sampled over time, starting with *Arabidopsis thaliana*.

Page: https://evo-watch.github.io/

## Files

- `index.html`: the page. A map of the populations, a chart of the sampled years by latitude, and the list of collections with their sources. One file; coastlines and borders are embedded.
- `data/populations.tsv`: one row per population. Position with its source and expected accuracy, sampled years, plants per year (`NA` where the sources give no count), data types, read archive accession, notes.
- `data/collections.tsv`: one row per collection. Citation, DOI, data deposits, design and notes.
- `og.png`: preview image for links to the page.

## Sources

Positions, years and numbers of plants come from the papers, supplements, data deposits and stock lists cited on the page and in `data/collections.tsv`. The notes of each collection say where a value is uncertain or where two sources disagree.

Corrections and additions: please open an issue.

## Credits

Coastlines and borders: Natural Earth (public domain), from the world-atlas package. Drawing: D3 and TopoJSON, loaded from cdnjs. Font: Figtree.
