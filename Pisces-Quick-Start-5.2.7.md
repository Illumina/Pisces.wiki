
## Recent preprint
https://www.biorxiv.org/content/early/2018/04/16/291641

## Data used in paper
[https://basespace.illumina.com/s/6vuFN2Cn0Ems](https://basespace.illumina.com/s/6vuFN2Cn0Ems)

## Suggested configuration
(settings used in the paper)

Somatic:
-bam {Bams} -CallMNVs false -g {genome folder} -gVCF false -i {interval file} -OutFolder {outfolder} -RMxNFilter 5,9,0.35

Germline: 
-bam {Bams} -CallMNVs false -crushvcf true -g {genome folder} -gVCF false -i {interval file} -ploidy diploid -OutFolder {outfolder} -RMxNFilter 5,9,0.35

Ultra low freq

