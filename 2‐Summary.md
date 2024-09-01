## Get combined summary report
```
mkdir -p Summary

cp *_output/03_*_KFN/*.euka Summary/
for i in $(ls Summary/*.euka | cut -d'/' -f2 | cut -d'.' -f1); do
        cat Summary/${i}.*.euka | awk '{print $1 "\t" $2 "\t" $3 "\t" $6 "\t" $7 "\t" $8}' > Summary/${i}.report;
done
files=$(ls Summary/*.report | tr '\n' ' ' | sed '$s/ $/\n/')
kraken-biom --max D --min SS --fmt tsv --output_fp Summary/Summary_D_S_output.tsv $files
sed -i '1d' Summary/Summary_D_S_output.tsv
sed '1d' Summary/Summary_D_S_output.tsv | cut -f1 | taxonkit lineage > Summary/Summary_D_S_output.lineages
taxonkit reformat Summary/Summary_D_S_output.lineages | csvtk -H -t cut -f 1,3 | csvtk -H -t sep -f 2 -s ';' -R | csvtk add-header -t -n taxid,kingdom,phylum,class,order,family,genus,species | paste - Summary/Summary_D_S_output.tsv > Summary/Summary_D_S_output_full.tsv
```
