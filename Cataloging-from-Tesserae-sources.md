The Tesserae project has a list of sources with useful information about sources [here].

The list is not quite identical to the works cited in the `texts` directory of the Tesserae github repository.


    cut -f1 -d'>' *tess | perl -pe 's/[ \t][^ \t]+$/\n/' - | perl -pe 's/<//' - | sort | uniq > tesserae_works.txt