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
### Trim and recover discarded reads
```

```
