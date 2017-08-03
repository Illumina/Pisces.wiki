**Example command line call:**

dotnet Pisces.dll -BamPaths \\path\to\my_S1.bam,\\path\to\my_S2.bam -g \Genomes\Homo_sapiens\UCSC\hg19\Sequence\WholeGenomeFASTA 

**Notes:**

Arguments are now capitalization invariant. Some arguments from 5.1.5 are no longer supported.

**Key To Icons In The Table Below:**

Safety Category
* :white_check_mark: Required input parameter
* :sparkle: Optional input parameter
* :warning: Experimental or dev use only.

Parameter Category
* :mask: Causes variants to be marked as filtered in the (g)VCF.
* :no_entry_sign: Causes variants to be omitted from the (g)VCF.
* :wrench: The value is an internal algorithm parameter
* :baggage_claim: Sets input / output files or destinations


**Pisces Argument Table:**

|Argument|Type|Default|Description|Safe?|Category
| --- | --- | --- | --- | --- | --- 
|MinVariantQScore | Integer|20|Minimum variant quality score  needed to emit variant.|:sparkle: | :no_entry_sign:`omits variant` |
|B, Bam, BamPaths |String|None|File path(s) for input bam(s).  This can be a single value or comma-separated list of multiple file paths.|:white_check_mark:| :baggage_claim:`input` |
|MinBaseCallQuality, MinBQ | Integer|20|Minimum basecall quality for a base to contribute to variant calling. Note that as well as filtering base calls, this also drives Pisces internal noise model. (ie, if all bases are Q20 and above, Pisces has believes that the noise rate is 1/100, and uses that to drive decisions)	Must be between 0 and 50.|:white_check_mark: | :wrench:`parameter` |
|BAMFolder |String|None|Parent BAM Folder. Must be provided if –B, i.e BAMPath(s). is not specified.|:white_check_mark: |:baggage_claim:`input`|
|c, MinDepth, MinDP|Integer|10| Minimum coverage allowed. (variant will be omitted or converted to a nocall if in gVCF mode)|:sparkle:|:no_entry_sign:`omits variant`|
|CallMNVs|Boolean|FALSE|Whether or not to call MNVs.|:sparkle:|:wrench:`parameter`
|ChrFilter|String|None|Debug option to variant call just the specified chromosome|:sparkle:|:wrench:`parameter`|
|Collapse|Boolean|FALSE|Whether or not to collapse variants together, 'true' or 'false'.|:warning:|:wrench:`parameter`
|CoverageMethod|String|approximate|'approximate' or 'exact' .|:warning:|:wrench:`parameter`
|CrushVcf|Boolean|FALSE|Normally gVcfs are output in the "somatic" format, which has one line per allele. A crushed vcf is more standard in the germline world, with one line per genomic loci. Note: typically set to true in conjunction with the '-Ploidy diploid' option.|:sparkle:|:wrench:`parameter
|Debug|Boolean|FALSE|Whether or not to run in debug mode.  Debug mode produces extra files/logs.|:warning:|:wrench:`parameter`
|ForcedAlleles|String|Null|(vcf file path) Input a vcf file to force pisces to output specific supplied variants. Must turn off crushvcf.|:warning:|:baggage_claim:`input`
|DiploidGenotypeParameters|Float,Float,Float|0.20,0.70,0.80|Comma-separated list of three numbers A,B,C between 0 and 1.A = minimum allele frequency to be detected as 0/1. B = maximum allele frequency to be detected as 0/1. C= minimum value for the sum of alleles 1 and 2. Ie, if C is not met, the site is flagged as 'Multiallelic'|:warning:|:wrench:`parameter`
|MinimumFrequency,MinVF|Float|0.01|Minimum variant frequency allowed. Only affects somatic calling. Diploid calling uses a different parameter. Must be between 0 and 1.|:sparkle:|:no_entry_sign:`omits variant`
|VQFilter,VariantQualityFilter|Integer|30|Threshold for variant quality score filter, to report variant as filtered|:sparkle:|:mask:`filter`
|VFFilter, MinVariantFrequencyFilter|Float|None|FilteredVariantFrequency to report variant as filtered|:sparkle:|:mask:`filter`
|SSFilter, EnableSingleStrandFilter|Boolean|FALSE|Flag variants as filtered if coverage limited to one strand. If  all available reads go in one direction, this will filter everything.|:white_check_mark:|:mask:`filter`
|g, GenomePaths|String|None| Directory path for genome.  This can be a single value or a comma-separated list of multiple genome paths.The genome used must match the genome used to create the input bam file. If multiple paths provided, the number of paths must match the number of bam paths provided in –B. Must be single value if -BAMFolder is specified|:white_check_mark:|:wrench:`parameter`
|GQFilter, GenotypeQualityFilter|Integer|None|Filters variants if genotype quality is below the given threshold. Should be greater than 0.|:sparkle:|:mask:`filter`
|gVCF|Boolean|FALSE|Whether or not to produce genome vcfs, which include reference calls.|:sparkle:|:wrench:`parameter`
|i, IntervalPaths|String|None|File path for interval file.  This can be a single value or comma-separated list of interval paths. If provided, file path(s) must exist.  If multiple paths provided, the number of paths must match the number of bam paths provided in –B.  Must be single value if -BAMFolder is specified|:sparkle:|:baggage_claim:`input`
|MinDPFilter, MinDepthFilter|Integer|None|Filters variants if the total coverage depth is below the given threshold. Should be above the minimum coverage depth to emit a variant.|:sparkle:|:mask:`filter`
|MinMQ,MinMapQuality|Integer|1|Minimum alignment quality score, a.k.a. map score. Must be 0 or greater.|:sparkle:|:wrench:`parameter`
|MaxGapBetweenMNV, MaxRefGapInMnv|Integer|1|Maximum length of reference span contained in MNV. Must be 0 or greater.|:sparkle:|:wrench:`parameter`
|MaxGQ,MaxGenotypeQScore|Integer|100|Upper bound  for genotype Q score. Must be 0 or greater.|:sparkle:|:wrench:`parameter`
|MaxMNVLength|Integer|3|Maximum length for MNVs. Must be between 1 and 1000.|:sparkle:|:wrench:`parameter`
|MinGQ, MinGenotypeQScore|Integer|0|Lower bound for genotype Q score calculation. Must be 0 or greater.|:sparkle:|:wrench:`parameter`
|Mono|String|None|Explicit path to mono. When -ThreadingByChr on the linux cluster, mono might not be detectable on every node as an environment variable, or the preset mono might not be the same version called by the user at the command line. If you are plagued by mono issues, use this to explicitly set the mono path.|:warning:|:wrench:`parameter`
|NL, NoiseLevelForQModel|Integer|Same value as minimum basecall quality|By default, the noise level is taken to be the minimum basecall quality used, but it can be overridden here.  The noise level is then fed into the variant Q score algorithms to determine the change of a false positive. Must be 0 or greater|:warning:|:wrench:`parameter`
|NoiseModel|String|Flat|'window' or 'flat'.  If 'flat' is selected, the same noise level will be assumed for all loci when calculating the variant call Q score. By default, this is q20. If 'window' is selected, the average noise level in a window around the variant will be calculated based on local base call Q scores. (The window size is currently hard coded to 1). In practice, we have found keeping the applied noise level coupled to the minimum basecall quality to be the most effective.|:sparkle:|:wrench:`parameter`
|OutputSBFiles|Boolean|FALSE|Whether or not to output strand bias calculation files.|:sparkle:|:wrench:`parameter`
|Out,OutFolder|String|FALSE|Directory path in which to generate output and log files.|:sparkle:|:baggage_claim:`output`
|pp,OnlyUseProperPairs|Boolean|FALSE|Whether or not to only use alignments that are properly paired.|:sparkle:|:wrench:`parameter`
|Ploidy|String|'somatic'|Available ploidy models are 'somatic' or 'diploid' .  The ploidy model one input to determining the genotype of a variant. Note: '-CrushVcf true' should be used with this option to get the germline-standard formatted vcf, where co-located alleles show up on the same vcf line.|:sparkle:|:wrench:`parameter`
|PriorsPath|String|None|Path to vcf file containing known variants, used with -collapse to preferentially reconcile variants|:warning:|:wrench:`parameter`
|MaxVQ,MaxVariantQScore|Integer|100|Upper bound for variant qscore calculation. Must be greater than 0.  Must be greater than or equal to MinimumVariantQscore.|:sparkle:|:wrench:`parameter`
|RepeatFilter|Integer|None, off|Filters out indels, when the insertion or deletion is an exact match for the repeat element in a region of N repeats of the element. See the SDS for details. Should between 0 and 10|:sparkle:|:mask:`filter`
|ReportNoCalls|Boolean|FALSE|Whether or not to report fraction no calls in the vcf.|:sparkle:|:wrench:`parameter`
|ReportRcCounts|Boolean|FALSE|Debug option. When BAM files contain X1 and X2 tags, output read counts for duplex-stitched, duplex-nonstitched, simplex-stitched, and simplex-nonstitched.|:warning:|:wrench:`parameter`
|RMxNFilter|Integer,Integer (or set to FALSE to turn off)|5,9|Filters out indels, when the insertion or deletion is bookended by an exact match (of length <=M) for the repeat element in a region of >= N repeats of the element. SDS for details. Value must be bool or M,N format|:warning:|:mask:`filter`
|SBFilter, MaxAcceptableStrandBiasFilter|Float|0.5|Threshold for strand bias filter. IE, ForwardBias and ReverseBias must be less than this value. See SDS for calculation details.. Must be greater than 0. Note that the SB reported in the vcf is log scaled: StrandBias reported to vcf = 10 * Log10 Max( ForwardBias, ReverseBias )|:sparkle:|:mask:`filter`
|SBModel|String|Extended|Strand bias model. Must be ‘poisson’ or ‘extended’.|:sparkle:|:wrench:`parameter`
|t,MaxNumThreads|Integer|10|Maximum number of threads. Must be 1 or greater.|:sparkle:|:wrench:`parameter`
|ThreadByChr|Boolean|FALSE|Whether or not to parallel process by chromosome. Might require the -Mono argument on some cluster configurations.|:warning:|:wrench:`parameter`
|TrimMnvPriors|Boolean|FALSE|Whether or not to trim preceding base from MNVs in priors file.  COSMIC convention is to include preceeding base for MNV, which is NOT the Pisces convention. So, if you are using -collapse true and -priorsFile /mypriorsfile.vcf and your file defies Pisces MNV convention you need this.|:warning:|:wrench:`parameter`

