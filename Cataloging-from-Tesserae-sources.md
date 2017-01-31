The Tesserae project has a useful list with information about the sources for its digital editions [here](http://tesserae.caset.buffalo.edu/sources.php).  We have copied that page as a tab-delimited file as `cataloging/tesserae_catalog_page.tsv`.  The list does not include the short identifiers used to identify passages in the [Tesserae github repository](https://github.com/tesserae/tesserae).

The miracle of regular expressions (especially in their perl form) and *nix I/O redirection generates a list of unique strings used in the `texts` directory from this incantation:

    cut -f1 -d'>' *tess | perl -pe 's/[ \t][^ \t]+$/\n/' - | perl -pe 's/<//' - | sort | uniq > tesserae_gh_works.txt

This list is checked in to the `cataloging` directory as `tesserae_gh_works.txt`.  280 unique strings are used to identify works in the Tesserae data sets.  

We are beginning by mapping both the human-readable catalog information in `tesserae_catalog_page.tsv` and the abbreviations used in the tesserae data files to CTS URNs.  This mapping is in the file `catalog_from_tesserae.csv`.  For identifying works in Latin, we are beginning with the URN catalog from the Perseus project, checked in to this repository as `perseus_works_catalog.xml` (retrieved from the Perseus CTS service using [http://www.perseus.tufts.edu/hopper/CTS?request=GetCapabilities](http://www.perseus.tufts.edu/hopper/CTS?request=GetCapabilities)).  We have extracted work-level identifiers for notional works from this XML using the script `parsePerseus.scala`, and have added to the repository as `perseus_works.tsv`.

To summarize the contents of the `cataloging` directory:

- `tesserae_catalog_page.tsv` : 611 entries from the Tesserae catalog page
- `tesserae_gh_works.txt` : 280 strings used to identify works in the Tesserae github data
- `perseus_works.tsv` : CTS URNs for 1180 notional works from the Perseus project.
- `catalog_from_tesserae.csv` : catalog resolving 611 entries from the Tesserae archive to CTS URNs
