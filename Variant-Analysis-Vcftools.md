### Common filtering of VCF file by using vcftools

1. Output allele frequency for all sites in the input vcf file from chromosome 1

   vcftools --gzvcf input_file.vcf.gz --freq --chr 1 --out chr1_analysis

2. Output a new vcf file from the input vcf file that removes any indel sites

    vcftools --vcf input_file.vcf --remove-indels --recode --recode-INFO-all --out SNPs_only
    --recode : The  output file has the suffix ".recode.vcf" 
    --recode-INFO-all : will keep all info from original file

3. Output file comparing the sites in two vcf files
    vcftools --gzvcf input_file1.vcf.gz --gzdiff input_file2.vcf.gz --diff-site --out in1_v_in2

4. Output a new vcf file to standard out without any sites that have a filter tag, then compress it with gzip

   vcftools --gzvcf input_file.vcf.gz --remove-filtered-all --recode --stdout | gzip -c > output_PASS_only.vcf.gz

5. Output a Hardy-Weinberg p-value for every site in the bcf file that does not have any missing genotypes

   vcftools --bcf input_file.bcf --hardy --max-missing 1.0 --out output_noMissing

6. Output nucleotide diversity at a list of positions

   zcat input_file.vcf.gz | vcftools --vcf - --site-pi --positions SNP_list.txt --out nucleotide_diversity
7. to select Bi allelic alleles
   vcftools --vcf final_OnlySNP.recode.vcf --min-alleles 2 --max-alleles 2 --recode --out final_biallelicSNP


#### GENOTYPE VALUE FILTERING  
```
         --min-meanDP : Includes only sites with mean depth values (all included individuals) greater than/equal 
         --max-meanDP : Similar
         --hwe : Assesses sites for Hardy-Weinberg Equilibrium using an exact test. Sites with a p-value below  
                 the threshold defined by this option are taken to be out of HWE, and therefore excluded.
         --max-missing: Exclude  sites  on  the  basis of the proportion of missing data (between 0 and 1) where     
                        0 allows sites that are completely missing and 1 indicates no missing data allowed.
         --max-missing-count: Exclude sites with more than this number of missing genotypes over all individuals.
         --phased: Excludes all sites that contain unphased genotypes.
```
8. Multiple filtering together: site level
   vcftools --vcf DP100_JerseyKashmiri_finalSNP.vcf --out D100 --remove-filtered-all --max-missing-count 0  
   --minDP 10 --minQ 10 --maxDP 1000 --maf 1.0 --recode --recode-INFO-all

8. Multiple filtering together: genotype level
   vcftools --vcf DP100_JerseyKashmiri_finalSNP.vcf --out D100 --remove-filtered-geno-all --max-missing-count 0  
   --minDP 10 --minQ 10 --maxDP 1000 --maf 1.0 --recode --recode-INFO-all