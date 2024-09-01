## Get combined summary report
```
mkdir -p Summary

cp *_output/03_*_KFN/*.euka Combined/
for i in $(ls Combined/*.euka | cut -d'/' -f2 | cut -d'.' -f1); do
        cat Combined/${i}.*.euka | awk '{print $1 "\t" $2 "\t" $3 "\t" $6 "\t" $7 "\t" $8}' > Combined/${i}.report;
done
files=$(ls Combined/*.report | tr '\n' ' ' | sed '$s/ $/\n/')
kraken-biom --max D --min S --fmt tsv --output_fp Combined/Summary_D_S_output.tsv $files
sed -i '1d' Combined/Summary_D_S_output.tsv
sed '1d' Combined/Summary_D_S_output.tsv | cut -f1 | taxonkit lineage > Combined/Summary_D_S_output.lineages
taxonkit reformat Combined/Summary_D_S_output.lineages | csvtk -H -t cut -f 1,3 | csvtk -H -t sep -f 2 -s ';' -R | csvtk add-header -t -n taxid,kingdom,phylum,class,order,family,genus,species | paste - Combined/Summary_D_S_output.tsv > Combined/Summary_D_S_output_full.tsv

```
