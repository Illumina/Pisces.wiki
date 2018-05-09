
## Recent preprint
https://www.biorxiv.org/content/early/2018/04/16/291641

## Data used in paper
[https://basespace.illumina.com/s/6vuFN2Cn0Ems](https://basespace.illumina.com/s/6vuFN2Cn0Ems)

## Suggested configuration
Somatic and germline Pisces settings below were used for the Amplicon data in the paper above. The ultra low freq command is typically used with a UMI-collapsed BAM, and is included with the caveat that although this will find your variants, it will also call a lot of noise, so further filtering is suggested.

* Somatic:
-bam {Bams} -CallMNVs false -g {genome folder} -gVCF false -i {interval file} -OutFolder {outfolder} -RMxNFilter 5,9,0.35

* Germline: 
-bam {Bams} -CallMNVs false -crushvcf true -g {genome folder} -gVCF false -i {interval file} -ploidy diploid -OutFolder {outfolder} -RMxNFilter 5,9,0.35

* Ultra low freq: 
-bam {Bams} -g {genome folder} -OutFolder {outfolder} -MinVF 0.0005 -SSFilter false -MinBQ 65 -MaxVQ 100 -MinDepthFilter 500 -MinVQ 0 -VQFilter 20 -ReportNoCalls True -CallMNVs False -RMxNFilter 5,9,0.35 -MinDepth 5 -ReportRcCounts True -threadbychr true

* High Speed: (To get results on a exome / WGS bam fast as possible)
-bam {Bams} -CallMNVs false -g {genome folder} -gVCF false -OutFolder {outfolder} -ThreadByChr True


