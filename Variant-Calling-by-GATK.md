# RNAseq short variant identification
## **Full List of Tools**:
* hisat2
* GATK4
* Picard Tools
* Samtools
* SnpEff
* bcftools


## **Main Steps**:
### Step1 &nbsp; **Validate Sam or Bam files** <br />
Tool   : Picard <br />
Input  : Sam or Bam file <br />
Output:&nbsp; Sam or Bam file <br />
```
Command: 
java -jar /usr/local/bin/picard.jar ValidateSamFile I=Input.sam MODE=SUMMARY
```
### Step2&nbsp; **Alignment – Map to Reference** <br />
Tools :&nbsp; hisat2 and Samtools <br />
Input :&nbsp; fastq files and Reference Genome <br />
Output :&nbsp; aligned_reads.sam <br />

```
Command: 
hisat2 -f -x referenceGenome_indexed -1 reads_R1.fq -2 reads_R2.fq -S aligned.sam| samtools view -bS aligned.sam > aligned.bam 
```

### Step3&nbsp; **AddOrReplaceReadGroups** <br />
Tool :&nbsp; Picard <br />
Input :&nbsp; .bam file <br />
Output :&nbsp; .bam file <br />
```
Command:
java -jar /usr/local/bin/picard.jar AddOrReplaceReadGroups I=input.bam O=output.bam RGID=4 RGLB=lib1 RGPL=illumina RGPU=unit1 RGSM=20

RGID=Read-Group ID
RGLB=Read-Group library
RGPL=Read-Group platform (e.g. ILLUMINA, SOLID)
RGPU=Read-Group platform unit (eg. run barcode)
RGSM=Read-Group sample name
```
###Note:&nbsp; If .bam file without read groups in the header, so I am trying to correct this by using picard tools AddOrReplaceReadGroups.

### Step4&nbsp; **Prepare a genome fasta file to use as reference** <br />
Tool :&nbsp; Picard <br />
Input :&nbsp; ReferenceGenome.fasta <br />
Output :&nbsp; ReferenceGenome.dict <br />
```
Command:
java -jar /usr/local/bin/picard.jar CreateSequenceDictionary R=ReferenceGenome.fasta O=ReferenceGenome.dict
```
### Step5&nbsp; **Creating fasta index file** <br />
Tool :&nbsp; Samtools <br />
Input :&nbsp; ReferenceGenome.fasta <br />
Output :&nbsp; ReferenceGenome.fa <br />
```
Command:
samtools faidx ReferenceGenome.fasta

```
### Step6&nbsp; **MarkDuplicates** <br />
Tools :&nbsp; GATK4 MarkDuplicates <br />
Input :&nbsp; .bam file <br />
Output :&nbsp; marked_duplicates.bam, marked_dup_metrics.txt <br />
```
Command:
java -jar /usr/local/bin/picard.jar MarkDuplicates I=input.bam O=marked_duplicates.bam M=marked_dup_metrics.txt

```
### Step6&nbsp; **BuildBamIndex**  <br /> 
Tool :&nbsp; Picard <br />
Input :&nbsp; marked_duplicates.bam <br />
Output :&nbsp; marked_duplicates.bai <br />
***

***

```
Command:
java "Xmx16G"-jar /usr/local/bin/picard.jar BuildBamIndex I=marked_duplicates.bam
```

### Step7&nbsp; **HaplotypeCaller** <br />
Tool :&nbsp; GATK4 <br />
Input :&nbsp; marked_duplicates.bam, ReferenceGenome.fa <br />
Output :&nbsp; marked_duplicates.g.vcf.gz, marked_duplicates.g.vcf.gz.tbi  <br />
```
Command:
gatk --java-options -Xmx64G HaplotypeCaller -R ReferenceGenome.fa -I marked_duplicates.bam -O marked_duplicates.g.vcf.gz -G StandardAnnotation -ERC GVCF -G AS_StandardAnnotation

G=One or more groups of annotations to apply to variant calls
ERC=Mode for emitting reference confidence scores (For Mutect2, this is a BETA feature)
```

### Step7&nbsp; **Merged multiple samples** <br />
Tool :&nbsp; GATK4 <br />
Input :&nbsp; marked_duplicates.g.vcf.gz, ReferenceGenome.fa <br />
Output:&nbsp; merged.g.vcf.gz, merged.g.vcf.gz.tbi  <br />
```

Command:
gatk CombineGVCFs -R ReferenceGenome.fa  --variant marked_duplicates.g.vcf.gz --variant marked_duplicates.g.vcf.gz -O merged.g.vcf.gz
```
### Step8&nbsp; **GenotypeGVCFs for variants calling** <br />
Input :&nbsp; ReferenceGenome.fa, merged.g.vcf.gz<br />
Output :&nbsp; merged.vcf.gz <br />
```

Command:
gatk --java-options -Xmx64g GenotypeGVCFs -R ReferenceGenome.fa -V merged.g.vcf.gz -O merged.vcf.gz
V=A VCF file containing variants
```
### Step9&nbsp; **Selectvariants for SNPs selection** <br />
Tool :&nbsp; GATK4 <br />
Input :&nbsp; merged.vcf.gz <br />
Output :&nbsp; merged_SNPs.vcf.gz, merged_SNPs.vcf.gz.idx <br />
```

Command:
gatk --java-options -Xmx16g SelectVariants -V merged.vcf.gz  -select-type SNP -O merged_SNPs.vcf.gz
```
### Step10&nbsp; **Variantfiltration** <br />
Tool :&nbsp; GATK4 <br />
Input :&nbsp; merged_SNPs.vcf.gz  <br />
Output :&nbsp; merged_SNP_filtered.vcf, merged_SNP_filtered.vcf.idx  <br />
```

Command:
gatk --java-options -Xmx16g VariantFiltration -V merged_SNPs.vcf.gz -filter "MQ >40.0" --filter-name "MQ40" -filter "QUAL >30.0" --filter-name "QUAL30" -filter "DP >=100" --filter-name "DP100" -filter "FS <40.0" --filter-name "FS40" -O  merged_SNP_filtered.vcf
V=A VCF file containing variants
MQ=RMSMappingQuality (MQ) 40.0
QUAL=A parameter value for QUAL in GATK. Low quality. (default=50)
DP=A parameter value for DP in GATK. Low depth. (default=5)
FS=A parameter value for FS in GATK. FisherStrand. (default=30.0)
```

### Step11&nbsp; **Filtering using bcftools** <br />
Tool :&nbsp; bcftool <br />
Input :&nbsp; merged_SNP_filtered.vcf <br />
Output :&nbsp; merged_bcf_SNP_filtered.vcf <br />
```

Command:
bcftools view -f "PASS" merged_SNP_filtered.vcf > merged_bcf_SNP_filtered.vcf 
```
### Step12&nbsp; **Count number of SNPs per chromosome** <br />
Input :&nbsp; merged_bcf_SNP_filtered.vcf <br />
Output :&nbsp; Chromosome_wise_SNP.text <br />
```
Command:
grep -v "^#" input.vcf | cut -f 1 | sort | uniq -c > Chromosome_wise_SNP.text
```
### Step13&nbsp; **Count number of SNPs per Gene** <br />
Script :&nbsp Python3
Input :&nbsp merged_bcf_SNP_filtered.vcf and gemone.gff file
Output :&nbsp ENSBTAG00000009496    15 (No. of SNPs)
```
Script:
#!/usr/bin/python3
gff = open("genome.gff").read().splitlines()
vcf = open("merged_bcf_SNP_filtered.vcf").read().splitlines()

for gene in gff:
    nos = 0
    gchr = gene.split("\t")[0]
    gstrt = gene.split("\t")[3]
    gend = gene.split("\t")[4]
    gname = gene.split("\t")[8].split(";")[0].split(":")[1]
    for snp in vcf:
        if not snp.startswith("#"):
            schr = snp.split("\t")[0]
            spos = snp.split("\t")[1]
            if gchr == schr and int(spos) > int(gstrt) and int(spos) < int(gend):
                nos += 1
    print(gname+"\t"+str(nos))
```
### Step14&nbsp; **Retrieve common SNPs b/w two vcf files** <br />
Tool :&nbsp; bcftools <br />
Input :&nbsp; 1.vcf.gz, 2.vcf.gz <br />
Output :&nbsp; Common_SNP.vcf <br />
```
Command:
bcftools isec -p dir -n=2 1.vcf.gz  2.vcf.gz > Common_SNP.vcf      
```
### Step15&nbsp; **Retrieve Unique SNPs b/w multiple vcf files** <br />
Tool :&nbsp bcftools <br />
Input :&nbsp 1.vcf 2.vcf 3.vcf <br />
Output :&nbsp Unique_SNPs.vcf <br />
```
Command:
bcftools isec -C 1.vcf 2.vcf 3.vcf > 1.unique.vcf 
Note- Rather than finding the intersection and filtering it out, I think you could do the filtering in one step with bcftools isec -C 1.vcf 2.vcf 3.vcf > 1.unique.vcf, and repeat that for the other.
```


***
