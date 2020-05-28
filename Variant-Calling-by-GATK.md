                                          ** # RNAseq short variant discovery**
## **Full List of Tools**:
* hisat2
* GATK4
* Picard Tools
* Samtools
* SnpEff
* bcftools


## **Main Steps**:
### Step1 &nbsp; **Validate Sam or Bam files** <br />
Tool:         Picard <br />
Input:        Sam or Bam file <br />
Output:       Sam or Bam file <br />
Command:    **java -jar /usr/local/bin/picard.jar ValidateSamFile I=Input.sam MODE=SUMMARY**

###** Step2**   **Alignment – Map to Reference**
Tools   hisat2 and Samtools
Input   .fastq files and Reference Genome
Output   aligned_reads.sam
Command  **hisat2 -f -x referenceGenome_indexed -1 reads_R1.fq -2 reads_R2.fq -S aligned.sam| samtools view -bS aligned.sam > aligned.bam** 

**### Step3    AddOrReplaceReadGroups**
Tool   Picard
Input   .bam file
Output  .bam file
Command  **java -jar /usr/local/bin/picard.jar AddOrReplaceReadGroups I=input.bam O=output.bam RGID=4 RGLB=lib1 RGPL=illumina RGPU=unit1 RGSM=20**
Note   If.bam file without read groups in the header, so I am trying to correct this by using picard tools AddOrReplaceReadGroups.

**### Step4   Prepare a genome fasta file to use as reference**
Tool   Picard
Input  ReferenceGenome.fasta
Output ReferenceGenome.dict
Command **java -jar /usr/local/bin/picard.jar CreateSequenceDictionary R=ReferenceGenome.fasta O=ReferenceGenome.dict**

**### Step5   Creating fasta index file**
Tool   Samtools
Input  ReferenceGenome.fasta
Output ReferenceGenome.fa
Command **samtools faidx ReferenceGenome.fasta**

**### Step6   MarkDuplicates**
Tools   GATK4 MarkDuplicates
Input   .bam file
Output  marked_duplicates.bam, marked_dup_metrics.txt
Command j**ava -jar /usr/local/bin/picard.jar MarkDuplicates I=input.bam O=marked_duplicates.bam M=marked_dup_metrics.txt**

**### Step6   BuildBamIndex**   
Tool   Picard
Input  marked_duplicates.bam
Output marked_duplicates.bai
Command **java "Xmx16G"-jar /usr/local/bin/picard.jar BuildBamIndex I=marked_duplicates.bam**

**### Step7   HaplotypeCaller**
Tool   GATK4
Input  marked_duplicates.bam, ReferenceGenome.fa
Output marked_duplicates.g.vcf.gz, marked_duplicates.g.vcf.gz.tbi 
Command **gatk --java-options -Xmx64G HaplotypeCaller -R ReferenceGenome.fa -I marked_duplicates.bam -O marked_duplicates.g.vcf.gz -G StandardAnnotation -ERC GVCF -G AS_StandardAnnotation**

**### Step7   Merged multiple samples**
Tool   GATK4
Input  marked_duplicates.g.vcf.gz, ReferenceGenome.fa
Output merged.g.vcf.gz, merged.g.vcf.gz.tbi 
Command **gatk CombineGVCFs -R ReferenceGenome.fa  --variant marked_duplicates.g.vcf.gz --variant marked_duplicates.g.vcf.gz -O merged.g.vcf.gz**

**### Step8   GenotypeGVCFs for variants calling**
Input   ReferenceGenome.fa, merged.g.vcf.gz
Output  merged.vcf.gz
Command **gatk --java-options -Xmx64g GenotypeGVCFs -R ReferenceGenome.fa -V merged.g.vcf.gz -O merged.vcf.gz**

**### Step9   Selectvariants for SNPs selection**
Tool   GATK4
Input  merged.vcf.gz
Output merged_SNPs.vcf.gz, merged_SNPs.vcf.gz.idx
Command  **gatk --java-options -Xmx16g SelectVariants -V merged.vcf.gz  -select-type SNP -O merged_SNPs.vcf.gz **

**### Step10   Variantfiltration**
Tool   GATK4
Input  merged_SNPs.vcf.gz 
Output merged_SNP_filtered.vcf, merged_SNP_filtered.vcf.idx 
Command **gatk --java-options -Xmx16g VariantFiltration -V merged_SNPs.vcf.gz -filter "MQ >40.0" --filter-name "MQ40" -filter "QUAL >30.0" --filter-name "QUAL30" -filter "DP >=30" --filter-name "DP100" -filter "FS <40.0" --filter-name "FS40" -O  merged_SNP_filtered.vcf**

**### Step11   Filtering using bcftools**
Tool   bcftool
Input  merged_SNP_filtered.vcf
Output merged_bcf_SNP_filtered.vcf
Command **bcftools view -f "PASS" merged_SNP_filtered.vcf > merged_bcf_SNP_filtered.vcf**

**### Step12   Count number of SNPs per chromosome**
Input   merged_bcf_SNP_filtered.vcf
Output  Chromosome_wise_SNP.text
Command **grep -v "^#" input.vcf | cut -f 1 | sort | uniq -c > Chromosome_wise_SNP.text**

**### Step13   Retrieve common SNPs b/w two vcf files**
Tool   bcftools
Input  1.vcf.gz, 2.vcf.gz
Output Common_SNP.vcf
Command **bcftools isec -p dir -n=2 1.vcf.gz  2.vcf.gz > Common_SNP.vcf **       


