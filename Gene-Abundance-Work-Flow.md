# 1. Setup
```
mkdir gene_abundance
cd gene_abundance
```

# 2. MegaHit
```
megahit -1 name_of_forward_reads -2 name_of_the_reverse_reads -o output
```

# 3. Build index
```
bowtie2-build megahit_output.fna assembly.fna
```

# 4. Map reads
```
bowtie2 -p 8 -x assembly.fna \
  -1 reads_R1.fastq -2 reads_R2.fastq \
  -S assembly.map.sam
```

# 5. Convert and sort
```
samtools view -S -b assembly.map.sam > assembly.bam
samtools sort -n assembly.bam -o assembly_name_sorted.bam
```

# 6. Generate GFF using Prokka
Either step 6 or 7

Do step 6 if you don't have GTF file

if you have GTF file go ahead with 7 unless you want to create a gff from your fna file.
```
prokka fna_file_from_megahit -outdir path_to_output_dir
```

# 7. Convert GFF to GTF
```
bash gfftogtf.sh assembly.gff > assembly.gtf
awk -F'\t' -vOFS='\t' '{ gsub("-1", "-", $7) ; print }' assembly.gtf > assembly.gtf.tmp1
awk -F'\t' -vOFS='\t' '{ gsub("1", "+", $7) ; print }' assembly.gtf.tmp1 > assembly.gtf.final
```

# 8. Count reads
```
htseq-count -r name -s no -t CDS -f bam \
  assembly_name_sorted.bam assembly.gtf.final \
  > assembly.count
```

# 9. Get gene lengths
```
cut -f4,5,9 assembly.gtf.final | \
  sed 's/gene_id //g' | \
  gawk '{print $3,$2-$1+1}' | \
  tr ' ' '\t' \
  > assembly.genelengths
```

# 10. Calculate read length
```
cat reads_R1.fastq | awk '{if(NR%4==2) print length($1)}' > readlengths.txt
awk '{ total += $1 } END { print total/NR }' readlengths.txt > avg_readlength.txt
```

# 11. Calculate TPM (replace 219 with your actual average)
```
python tpm_table.py \
  -n sample_name \
  -c assembly.count \
  -i <(echo -e "sample_name\t219") \
  -l assembly.genelengths \
  > assembly.tpm
```

# 12. Reorganize file for the R workflow
```
cut -f9 TC3_megahit.gff > TC3_megahit.gff.copy
awk -F";" '$1=$1' OFS="\t" TC3_megahit.gff.copy > TC3_megahit.gff.copy1
```