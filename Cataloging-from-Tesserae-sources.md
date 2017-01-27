

    cut -f1 -d'>' *tess | perl -pe 's/[ \t][^ \t]+$/\n/' - | perl -pe 's/<//' - | sort | uniq > tesserae_works.txt