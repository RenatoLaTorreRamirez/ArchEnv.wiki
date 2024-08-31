## Read preprocess
```
reads1="/path/to/reads1"
reads2="/path/to/reads2"
prefix=""
threads=30
mkdir -p ${prefix}_output

AdapterRemoval --file1 $reads1 --file2 $reads2 --mm 3 --minlength 30 --trimns --trimqualities --minquality 30 --basename ${prefix}_output/$prefix --threads $threads --collapse --adapter1 AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC --adapter2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT
```
### Merge collapsed and singleton reads
```
cat ${prefix}_output/${prefix}.collapsed ${prefix}_output/${prefix}.collapsed.truncated ${prefix}_output/${prefix}.singleton ${prefix}_output/${prefix}.singleton.truncated > ${prefix}_output/${prefix}.col.s.fq
```
### Clean intermediate files
```
rm ${prefix}_output/${prefix}.singleton
rm ${prefix}_output/${prefix}.singleton.truncated
rm ${prefix}_output/${prefix}.collapsed
rm ${prefix}_output/${prefix}.collapsed.truncated
rm ${prefix}_output/${prefix}.discarded
rm ${prefix}_output/${prefix}.settings
```
### Trim residual adapters and poly A from collapsed and singleton reads
```
fastq-grep --invert-match "AAAAA$" --mismatches="${prefix}_output/kmer_${prefix}.col.s.mis.fq" ${prefix}_output/${prefix}.col.s.fq > ${prefix}_output/kmer_${prefix}.col.s.fq
fastq-grep --invert-match "^TTTTT" --mismatches="${prefix}_output/kmer2_${prefix}.col.s.mis.fq" ${prefix}_output/kmer_${prefix}.col.s.fq > ${prefix}_output/kmer2_${prefix}.col.s.fq
seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC" ${prefix}_output/kmer2_${prefix}.col.s.fq | fastq-grep --invert-match "AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC" --mismatches="${prefix}_output/adap1_kmer2_${prefix}.col.s.mis.fq" > ${prefix}_output/adap1_kmer2_${prefix}.col.s.fq
seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^ACACTCTTTCCCTACACGACGCTCTTCCGATCT" ${prefix}_output/adap1_kmer2_${prefix}.col.s.fq | fastq-grep --invert-match "ACACTCTTTCCCTACACGACGCTCTTCCGATCT" --mismatches="${prefix}_output/adap2_kmer2_${prefix}.col.s.mis.fq" > ${prefix}_output/adap2_kmer2_${prefix}.col.s.fq
```
### Trim residual adapters and poly A from paired end reads
```
fastq-grep --invert-match "AAAAA$" --mismatches="${prefix}_output/kmer_${prefix}.pair1.truncated.mis" ${prefix}_output/${prefix}.pair1.truncated > ${prefix}_output/kmer_${prefix}.pair1.truncated
seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC" ${prefix}_output/kmer_${prefix}.pair1.truncated | fastq-grep --invert-match "AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC" --mismatches="${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.mis" > ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated
fastq-grep --invert-match "^TTTTT" --mismatches="${prefix}_output/kmer_${prefix}.pair2.truncated.mis" ${prefix}_output/${prefix}.pair2.truncated > ${prefix}_output/kmer_${prefix}.pair2.truncated
seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT$" ${prefix}_output/kmer_${prefix}.pair2.truncated | fastq-grep --invert-match "AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT" --mismatches="${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.mis" > ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated
```
Separate unpaired reads and add to collapsed/singleton file
```
fastq_pair ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated
if [ -s ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.single.fq ]; then
        cat ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.single.fq >> ${prefix}_output/adap2_kmer2_${prefix}.col.s.fq;
fi
if [ -s ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.single.fq ]; then
        cat ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.single.fq >> ${prefix}_output/adap2_kmer2_${prefix}.col.s.fq;
fi
```
### Trim and recover discarded reads (collapsed and singleton)
```
scraps=""
if [ -s ${prefix}_output/kmer_${prefix}.col.s.mis.fq ]; then
        seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^AAAAA" ${prefix}_output/kmer_${prefix}.col.s.mis.fq | fastq-grep --trim_after --trim_match "AAAAA" > ${prefix}_output/kmer_${prefix}.col.s.mis.trim.fq;
        scraps=1;
fi
if [ -s ${prefix}_output/kmer2_${prefix}.col.s.mis.fq ]; then
        seqtk seq -r ${prefix}_output/kmer2_${PREFIX}.col.s.mis.fq | seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^AAAAA" | fastq-grep --trim_after --trim_match "AAAAA" | seqtk seq -r > ${prefix}_output/kmer2_${prefix}.col.s.mis.trim.fq;
        scraps=1;
fi
if [ -s ${prefix}_output/adap1_kmer2_${prefix}.col.s.mis.fq ]; then
        fastq-grep --trim_after --trim_match "AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC" ${prefix}_output/adap1_kmer2_${prefix}.col.s.mis.fq > ${prefix}_output/adap1_kmer2_${prefix}.col.s.mis.trim.fq;
        scraps=1;
fi
if [ -s ${prefix}_output/adap2_kmer2_${prefix}.col.s.mis.fq ]; then
        seqtk seq -r ${prefix}_output/adap2_kmer2_${prefix}.col.s.mis.fq | seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^ACACTCTTTCCCTACACGACGCTCTTCCGATCT" | fastq-grep --trim_after --trim_match "ACACTCTTTCCCTACACGACGCTCTTCCGATCT" > ${prefix}_output/adap2_kmer2_${prefix}.col.s.mis.trim.fq;
        scraps=1;
fi

if [ "$scraps" = 1 ]; then
        cat ${prefix}_output/*col.s.mis.trim.fq >> ${prefix}_output/adap2_kmer2_${prefix}.col.s.fq;
fi
```
### Trim and recover discarded reads (paired reads)
```
pscraps=""
if [ -s ${prefix}_output/kmer_${prefix}.pair1.truncated.mis ]; then
        seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^AAAAA" ${prefix}_output/kmer_${prefix}.pair1.truncated.mis | fastq-grep --trim_after --trim_match "AAAAA" > ${prefix}_output/kmer_${prefix}.pair1.truncated.mis.trim;
        pscraps=1;
fi
if [ -s ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.mis ]; then
        fastq-grep --trim_after --trim_match "AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC" ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.mis > ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.mis.trim;
        pscraps=1;
fi
if [ -s ${prefix}_output/kmer_${prefix}.pair2.truncated.mis ]; then
        seqtk seq -r ${prefix}_output/kmer_${prefix}.pair2.truncated.mis | seqkit grep --use-regexp --by-seq --invert-match --only-positive-strand --pattern "^AAAAA" | fastq-grep --trim_after --trim_match "AAAAA" | seqtk seq -r > ${prefix}_output/kmer_${prefix}.pair2.truncated.mis.trim;
        pscraps=1;
fi
if [ -s ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.mis ]; then
        seqtk seq -r ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.mis | fastq-grep --trim_after --trim_match "ACACTCTTTCCCTACACGACGCTCTTCCGATCT" | seqtk seq -r > ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.mis.trim;
        pscraps=1;
fi

if [ "$pscraps" = 1 ]; then
        cat ${prefix}_output/*kmer*.truncated.mis.trim | seqkit fx2tab | sed 's/^/S_/' | seqkit tab2fx >> ${prefix}_output/adap2_kmer2_${prefix}.col.s.fq;
fi
```
### Remove low complexity sequences
```
sga preprocess --remove-adapter-fwd=AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC --remove-adapter-rev=AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT --dust-threshold=4 --min-length=30 ${prefix}_output/adap2_kmer2_${prefix}.col.s.fq --out=${prefix}_output/adap2_kmer2_${prefix}.col.s.pp.fq
/data/vanessa/programs/bbmap/dedupe.sh in=${prefix}_output/adap2_kmer2_${prefix}.col.s.pp.fq csf=${prefix}_output/adap2_kmer2_${prefix}.col.s.pp.rmdup.fq.numbers.txt out=${prefix}_output/adap2_kmer2_${prefix}.col.s.pp.dedup.fq

sga preprocess --remove-adapter-fwd=AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC --remove-adapter-rev=AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT --dust-threshold=4 --min-length=30 --pe-mode=1 ${prefix}_output/adap1_kmer_${prefix}.pair1.truncated.paired.fq ${prefix}_output/adap1_kmer_${prefix}.pair2.truncated.paired.fq --out=${prefix}_output/adap1_kmer_${prefix}.pair12.truncated.paired.pp.fq


seqkit split2 --by-part 2 ${prefix}_output/adap1_kmer_${prefix}.pair12.truncated.paired.pp.fq
/data/vanessa/programs/bbmap/dedupe.sh in1=${PREFIX}_output/adap1_kmer_${PREFIX}.pair12.truncated.paired.pp.fq.split/adap1_kmer_${PREFIX}.pair12.truncated.paired.pp.part_001.fq in2=${PREFIX}_output/adap1_kmer_${PREFIX}.pair12.truncated.paired.pp.fq.split/adap1_kmer_${PREFIX}.pair12.truncated.paired.pp.part_002.fq ${PREFIX}_output/adap1_kmer_${PREFIX}.pair12

sed '2~4s/$/N/'  | sed '4~4s/$/9/' > ${PREFIX}_output/adap1_kmer_${PREFIX}_temp
paste -d '\n' ${PREFIX}_output/adap1_kmer_${PREFIX}_temp  | sed -n 'n;p;n;N;s/\n//p' > ${PREFIX}_output/adap1_kmer_${PREFIX}.pair12.truncated.paired.pp.pasted.fq
```
```
kraken2 --db /data/lastexpansion/Renato/Bioprograms/aMETA/aMeta/resources/KRAKEN2_PLUSPF/ --threads 20 --minimum-base-quality 20 --report merged.report --confidence 0.05 --minimum-hit-groups 3 --report-minimizer-data --classified-out merged.c.sequences --unclassified-out merged.unc.sequences --output merged.output Q1.pair12.fq 2>&1 | tee merged.log

#3344181 sequences (998.64 Mbp) processed in 22.006s (9118.1 Kseq/m, 2722.85 Mbp/m).
#  102780 sequences classified (3.07%)
#  3241401 sequences unclassified (96.93%)

kraken2 --db /data/lastexpansion/Renato/Bioprograms/aMETA/aMeta/resources/KRAKEN2_PLUSPF/ --threads 20 --minimum-base-quality 20 --report single.report --confidence 0.05 --minimum-hit-groups 3 --report-minimizer-data --paired --classified-out single#.c.sequences --unclassified-out single#.unc.sequences --output single.output Q1.pair1.fq Q1.pair2.fq 2>&1 | tee single.log

#3344181 sequences (995.30 Mbp) processed in 27.205s (7375.6 Kseq/m, 2195.14 Mbp/m).
#  126263 sequences classified (3.78%)
#  3217918 sequences unclassified (96.22%)
```