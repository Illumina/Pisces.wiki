# Overview

The Stitcher takes paired reads from a bam, stitches them, and writes out a new bam.  Reads that cannot be stitched are left unchanged.  A stitched read is a single read that has been bioinformatically stitched from a pair of reads. The stitched read contains one consensus sequence of base calls, one consensus sequence of base call qualities, one consensus cigar string, and one direction tag, which gives the original directions of the contributing reads.  Optionally, The Stitcher filters out reads that will not be used downstream, such as PCR duplicates or poorly mapped reads, in order to save on future processing time.

* * *

# [Glossary](https://confluence.illumina.com/display/PICS/Glossary)

* * *

# Configuration

The Stitcher supports configuration of parameters so that its behavior can be fine tuned depending on the application context.

<table class="wrapped"><colgroup><col><col></colgroup>

<tbody>

<tr>

<th>SDS ID</th>

<th>Specification</th>

</tr>

<tr>

<td>SDS-1</td>

<td>

The Stitcher shall accept command line arguments as a whitespace-separated list of name and value pairs.  For example:

Format: Stitcher.exe [-options]

Example: Stitcher.exe –Bam C:\test.bam –OutFolder C:\OutFolder

</td>

</tr>

<tr>

<td>SDS-2</td>

<td>If an invalid command is given, the Stitcher shall exit with an error message describing the failed argument, the reason for failure, and the list of valid commands.</td>

</tr>

<tr>

<td>SDS-3</td>

<td>The Stitcher command line shall be capitalization invariant.</td>

</tr>

<tr>

<td>

SDS-4

</td>

<td>

The Stitcher shall require the command line arguments listed below.

<table class="wrapped">

<tbody>

<tr>

<th>Argument Name</th>

<th colspan="1">Type</th>

<th colspan="1">Default value</th>

<th>Description</th>

</tr>

<tr>

<td>

-Bam

</td>

<td colspan="1">

string

</td>

<td colspan="1">

none

</td>

<td>

File path for input bam

</td>

</tr>

<tr>

<td colspan="1">-OutFolder</td>

<td colspan="1">string</td>

<td colspan="1">none</td>

<td colspan="1"><span>Output destination for output bam</span></td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td colspan="1">

SDS-5

</td>

<td colspan="1">

The Stitcher shall optionally support the command line arguments listed below.

<table class="wrapped">

<tbody>

<tr>

<th>Argument Name</th>

<th colspan="1">Type</th>

<th colspan="1">Default value</th>

<th>Description</th>

</tr>

<tr>

<td colspan="1">-MinBaseCallQuality</td>

<td colspan="1">integer</td>

<td colspan="1">20</td>

<td colspan="1">In case of a stitching conflict, bases with qscore less than this value will automatically be disregarded in favor of the mate's bases.</td>

</tr>

<tr>

<td colspan="1">-FilterMinMapQuality</td>

<td colspan="1">integer</td>

<td colspan="1">1</td>

<td colspan="1">Reads with map quality less than this value shall be filtered</td>

</tr>

<tr>

<td colspan="1">-FilterDuplicates</td>

<td colspan="1">bool</td>

<td colspan="1">true</td>

<td colspan="1">Whether reads marked as duplicate reads shall be filtered</td>

</tr>

<tr>

<td colspan="1">-FilterForProperPairs</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether reads marked as not proper pairs shall be filtered</td>

</tr>

<tr>

<td colspan="1">-FilterUnstichablePairs</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether reads pairs with incompatible cigar strings shall be filtered</td>

</tr>

<tr>

<td colspan="1">-NifyUnstitchablePairs</td>

<td colspan="1"> bool</td>

<td colspan="1">true</td>

<td colspan="1">Whether read pairs with incompatible CIGAR strings shall be N-ified.</td>

</tr>

<tr>

<td colspan="1">-NifyDisagreement</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">

Whether or not to turn high-quality disagreeing overlap bases to Ns.

</td>

</tr>

<tr>

<td colspan="1">-UseSoftClippedBases</td>

<td colspan="1">bool</td>

<td colspan="1">true</td>

<td colspan="1">Whether to allow bases soft clipped from the (non-probe) ends of reads to inform stitching.</td>

</tr>

<tr>

<td colspan="1">-NifyDisagreement</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether to turn high-quality disagreeing overlapping bases to Ns.</td>

</tr>

<tr>

<td colspan="1">-Debug</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether to run in debug (verbose) mode.</td>

</tr>

<tr>

<td colspan="1">-LogFileName</td>

<td colspan="1">string</td>

<td colspan="1">StitcherLog.txt</td>

<td colspan="1">Name for stitcher log file.</td>

</tr>

<tr>

<td colspan="1">-ThreadByChr</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether to thread by chromosome (beta).</td>

</tr>

<tr>

<td colspan="1">-DebugSummary</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether we should output statistics at the end of the process summarizing overall read stitching outcomes.</td>

</tr>

<tr>

<td colspan="1">-StitchProbeSoftclips</td>

<td colspan="1">bool</td>

<td colspan="1">false</td>

<td colspan="1">Whether to allow probe softclips taht overlap the mate to contribute to a stitched direction.</td>

</tr>

<tr>

<td colspan="1">-MaxReadLength</td>

<td colspan="1">int</td>

<td colspan="1">1024</td>

<td colspan="1">The maximum expected length of individual reads, used to determine the maximum expected stitched read length (2*len - 1). For optimal performance, set as low as appropriate (i.e. the actual single-read length) for your data.</td>

</tr>

<tr>

<td colspan="1">-v / -ver</td>

<td colspan="1">flag</td>

<td colspan="1">N/A</td>

<td colspan="1">Displays version information.</td>

</tr>

</tbody>

</table>

</td>

</tr>

</tbody>

</table>

# Input

The Stitcher requires as input one BAM file.  The BAM file is assumed to be sorted, i.e. alignment reads should be sorted by mapped reference position.  This assumption allows The Stitcher to process BAMs in one pass without a large memory footprint.  Most standard aligners produce sorted BAM files.  Positions in BAM files are expected to use 0-based coordinate system.

<table class="wrapped"><colgroup><col><col></colgroup>

<tbody>

<tr>

<th>SDS ID</th>

<th>Specification</th>

</tr>

<tr>

<td>SDS-6</td>

<td>The Stitcher shall require as input one bam.</td>

</tr>

<tr>

<td colspan="1">SDS-7</td>

<td colspan="1">

The Stitcher shall require as input an accompanying BAI file with the same file name in the same directory.

</td>

</tr>

</tbody>

</table>

# Output

The Stitcher outputs one (stitched) BAM file. The stitched file name shall be <original bam file name>.stitched.bam. 

<table class="wrapped"><colgroup><col><col></colgroup>

<tbody>

<tr>

<th>SDS ID</th>

<th>Specification</th>

</tr>

<tr>

<td>SDS-8</td>

<td>The Stitcher shall output one stitched bam.</td>

</tr>

<tr>

<td colspan="1">SDS-9</td>

<td colspan="1">The output bam name shall be <original bam file name>.stitched.bam.</td>

</tr>

<tr>

<td class="highlight-red" colspan="1" data-highlight-colour="red">SDS-10</td>

<td class="highlight-red" colspan="1" data-highlight-colour="red"><span>The output bam shall be sorted.</span> NOT IMPLEMENTED IN THIS VERSION. (Workaround: samtools in pipeline).</td>

</tr>

<tr>

<td class="highlight-red" colspan="1" data-highlight-colour="red">SDS-11</td>

<td class="highlight-red" colspan="1" data-highlight-colour="red">

The Stitcher shall output an accompanying BAI file with the corresponding file name (<original bam file name>.stitched.bam.bai) in the same directory. <span>NOT IMPLEMENTED IN THIS VERSION. (Workaround: samtools in pipeline).</span>

</td>

</tr>

<tr>

<td colspan="1">SDS-24</td>

<td colspan="1">

The output bam shall contain a single, merged read for each read pair that was successfully stitched. The original read pair shall not be outputted. Reads that were not successfully stitched should be outputted as their original read pair unless filtering unstitchable pairs is enabled. Singletons shall be outputted in their original form.

</td>

</tr>

<tr>

<td colspan="1">SDS-25</td>

<td colspan="1">M<span style="line-height: 1.42857;">erged reads in the bam outputted by the Stitcher shall be flagged as:</span>

*   Read 1
*   **NOT** properly paired (it is a single read)

Unmerged reads shall retain their original flags.

</td>

</tr>

<tr>

<td colspan="1">SDS-26</td>

<td colspan="1">

Merged reads shall inherit the following from the Read1 of the pair:

*   Name
*   RefID

They shall inherit the following from the component reads:

* Read position - based on the minimum of the start positions of the component reads
* Map quality - based on the maximum of the map qualities of the component reads
* IsDuplex - set to true if either component read IsDuplex Note: duplex tag data is not preserved in merged reads in this version.

They shall be assigned the following as a result of stitching: Read sequence, Qualities, CIGAR, New tags - XD (Cigar Directions).

Unless otherwise explicitly mentioned above, all existing tags will be removed from the component reads in the merged read, as it would be unclear how to fairly and consistently reconcile tags from the two component reads.

Unmerged reads shall retain their existing tags.

</td>

</tr>

</tbody>

</table>

# Design

The Stitcher streams through the bam, holding on to each eligible read until its mate is found. Once the mate is found, the read and its mate shall be stitched.  

Alignments that are not proper pairs, are duplicates, or which fail mapping quality thresholds shall optionally be filtered. Unmapped or supplementary alignments will be automatically skipped.

Pairs of reads are processed once the pair is deemed **complete**. Complete pairs are those for which Read1, Read2, and any expected supplementary alignments have been collected. (Note: as a result, reads having supplementary alignments will never be processed and will either be outputted separately or not at all, depending on configuration settings. Supplementary reads are always skipped). Reads which do not overlap and reads which are improperly paired are optionally treated as incomplete. 

Stitching is then attempted on complete pairs. Paired reads that successfully stitch will be reconciled into one consensus read to be used for downstream processing.  The XD tag is used to give the directions of the stitched read. Read pairs which cannot be successfully stitched together will be outputted separately as their original alignments, or skipped if filtering unstitchable pairs.

Unpaired reads and incomplete pairs will be flushed at the end of each chromosome. Read pairs that represent fusions (i.e. reads are on different chromosomes) will not be stitched.

### Process Flow

<ac:link><ri:attachment ri:filename="Stitcher AlignmentPairFilter Implementation.pptx"></ri:attachment></ac:link>

<div>The bulk of the processing behavior in the Stitcher is defined by the BamRewriter class, which itself calls an AlignmentPairFilter (in our case, the StitcherPairFilter) to collect alignments into pairs and determine which ones to keep, as well as a PairHandler to evaluate and manipulate a successfully matched pair.</div>

#### BamRewriter

<ac:image ac:height="400"><ri:attachment ri:filename="image2016-11-28 13:25:10.png"></ri:attachment></ac:image>

#### StitcherPairFilter

Schematic of AlignmentPairFilter.TryPair functionality, with notes indicating the specific StitcherPairFilter behaviors in green.

<ac:image ac:height="400"><ri:attachment ri:filename="image2016-11-28 13:25:36.png"></ri:attachment></ac:image>

### Detailed Design

#### Filtering

<table class="wrapped"><colgroup><col><col></colgroup>

<tbody>

<tr>

<th colspan="1">SDS ID</th>

<th>Specification</th>

</tr>

<tr>

<td colspan="1">SDS-13</td>

<td colspan="1"> The Stitcher shall filter reads with map quality less than FilterMinMapQuality from the final bam.</td>

</tr>

<tr>

<td colspan="1">SDS-14</td>

<td colspan="1">The Stitcher shall optionally filter out duplicate reads.</td>

</tr>

<tr>

<td colspan="1">SDS-15</td>

<td colspan="1">The Stitcher shall optionally filter out any reads not marked as proper pairs.</td>

</tr>

<tr>

<td colspan="1">SDS-16</td>

<td colspan="1">The Stitcher shall optionally filter out any reads that have incompatible cigar strings with its mate (i.e. "unstitchable" pairs).</td>

</tr>

</tbody>

</table>

#### Processing Proper Pairs

A) If the pairs simply do not overlap, they are outputted separately.

B) If the pairs do overlap, they are tested for compatibility, where compatible means the cigar strings match such that indels on one read do not overlap with match/mismatch segments on the other, or with disagreeing indels.

*   Compatibility is evaluated for each overlapping base.
*   An overlapping base is deemed incompatible if: it is an indel on one read and is either a match/mismatch on the other, or is the opposite type of indel (i.e. Read1 shows an insertion and Read2 shows a deletion at this position). 
*   Softclips are not considered disagreements.

_Getting StitchedPositions Representations_

The two reads are abstracted into an array of StitchedPositions, each of which can have cigar sub-strings for mapped (i.e. M or D) and unmapped (i.e. I or S) bases for each mate.

_Redistributing Softclips_

"Bookending" softclips (at either end of the component reads) are then redistributed so that they match up with the further-extending positions on the opposite read. In this way, the softclipped bases can be used to support match/mismatch and inserted bases on the opposite read. Optionally, softclipped bases can also support deletions – if allowing terminal softclips to support overlapping deletions, and if in the process of redistributing softclips we get to a deletion in the opposite read has mapped bases after it, we can "kick over" the softclip so that it supports the mapped bases on the other side, thereby also supporting the deletion. 

_Reconciling StitchedPositions Between Reads_

For each StitchedPosition in the combined representation of the two reads, the cigar operations for both reads are reconciled. Cigar operations are deemed to be compatible if they are the same for both read, empty for one of the reads, or softclips for one of the reads. If either read has an insertion while the opposite has no unmapped bases (insertion or softclipped), stitching has failed. Successfully reconciled softclips count toward stitched support only if configured to use softclipped bases, and only if it is not on the probe-end of the read or we are not ignoring probe softclips. The result of the reconciling step is a stitched CIGAR and directions array. Finally, if the stitching has created an internal softclip, we assert that stitching has failed (overlapping internal softclips are too nebulous for us to confidently call even the rest of the stitched read).

If the reads are compatible, they are reconciled into one consensus read as described in the section below.

#### Generating Consensus Reads

If the paired reads are compatible and successfully stitch into a merged read, the Stitcher will assemble a consensus sequence and qualities array based on the component reads. 

Worked examples with results directly from this release are given here<ac:link><ri:page ri:content-title="Read Stitcher 5.1.6 Stitching Scenarios"><ac:plain-text-link-body></ac:plain-text-link-body></ri:page></ac:link>

<table class="wrapped"><colgroup><col><col><col></colgroup>

<tbody>

<tr>

<th colspan="1">SDS ID</th>

<th colspan="2">Specification</th>

</tr>

<tr>

<td>

**Region**

</td>

<td>

**Rules**

</td>

</tr>

<tr>

<td colspan="1">SDS-17</td>

<td colspan="1">Positions preceding overlap region</td>

<td colspan="1">Use upstream read sequence, qscores, and direction.</td>

</tr>

<tr>

<td colspan="1">SDS-18</td>

<td>

Positions within overlap region

</td>

<td>

For each position:

<table class="wrapped">

<tbody>

<tr>

<td>

**Condition**

</td>

<td>

**Base**

</td>

<td>

**Qscore**

</td>

</tr>

<tr>

<td>

Bases agree

</td>

<td>

Read1

</td>

<td>

Sum(read1, read2)

</td>

</tr>

<tr>

<td colspan="1">Bases disagree and configured to "Nify" disagreements</td>

<td colspan="1"><span>“N”, i.e. no call</span></td>

<td colspan="1">0</td>

</tr>

<tr>

<td>

Bases disagree, not Nifying disagreements, and both qscores ≥ minimum basecall quality configured

</td>

<td>

Read1 if read1 qscore <span>≥ read2basecall quality, otherwise read2</span>

</td>

<td>

0

</td>

</tr>

<tr>

<td colspan="1">

<ac:inline-comment-marker ac:ref="30bef5e8-aac0-4b51-9217-20863380dfb6">Bases disagree, not Nifying disagreements, and both qscores < minimum basecall quality</ac:inline-comment-marker>

</td>

<td colspan="1">

Read1 if read1 qscore ≥ read2basecall quality, otherwise read2

</td>

<td colspan="1">Qscore corresponding to read for which base was extracted</td>

</tr>

<tr>

<td>

Bases disagree, not Nifying disagreements, and either qscores < minimum basecall quality configured

</td>

<td>

Read1 if read1 qscore ≥ read2 basecall quality, otherwise read2

</td>

<td>

Qscore corresponding to read for which base was extracted

</td>

</tr>

</tbody>

</table>

Direction is "stitched".

</td>

</tr>

<tr>

<td colspan="1">SDS-22</td>

<td>

Positions trailing overlap region

</td>

<td>

Use downstream sequence, qscores, and direction.

</td>

</tr>

</tbody>

</table>

The consensus read shall have have a new XD tag. The rules for the XD tag are as follows:

<table class="wrapped"><colgroup><col><col><col></colgroup>

<tbody>

<tr>

<th>SDS ID</th>

<th>specification</th>

</tr>

<tr>

<td rowspan="4">SDS-23  

</td>

<td>**base category**</td>

<td>**XD item**</td>

</tr>

<tr>

<td>N consecutive forward bases</td>

<td>NF</td>

</tr>

<tr>

<td colspan="1">N consecutive reverse bases</td>

<td colspan="1">NR</td>

</tr>

<tr>

<td colspan="1">N consecutive stitched</td>

<td colspan="1">NS</td>

</tr>

</tbody>

</table>

All bases relevant to the stitched cigar string must have a direction.  This includes all bases in the stitched sequence, but also gaps (such as deletions or strings of N's that might result from reads that do not stitch easily). All these bases shall have a direction and shall be available to contribute to (directional) coverage counts made by Pisces.

For example, the following pair of reads, would yield the following stitched cigar string and XD tag:

Read pair:

<table class="wrapped"><colgroup><col> <col> <col> <col><col><col><col><col><col><col><col><col><col><col></colgroup>

<tbody>

<tr>

<td colspan="1">Cigar</td>

<td colspan="1">Direction</td>

<td>Coordinate -></td>

<td>1</td>

<td>2</td>

<td>3</td>

<td>4</td>

<td>5</td>

<td>6</td>

<td>7</td>

<td>8</td>

<td>9</td>

</tr>

<tr>

<td>read1</td>

<td colspan="1">2M2D4M</td>

<td colspan="1">Forward</td>

<td class="highlight-yellow" data-highlight-colour="yellow">x</td>

<td class="highlight-yellow" data-highlight-colour="yellow">x</td>

</tr>

<tr>

<td>read2</td>

<td colspan="1">1M2D5M</td>

<td colspan="1">Reverse</td>

<td class="highlight-blue" data-highlight-colour="blue">x</td>

<td class="highlight-blue" data-highlight-colour="blue">x</td>

</tr>

</tbody>

</table>

Stitched read:

<table class="wrapped"><colgroup><col> <col> <col> <col><col><col><col><col><col><col><col><col><col><col></colgroup>

<tbody>

<tr>

<td>Cigar</td>

<td colspan="1">XD tag</td>

<td colspan="1">Coordinate -></td>

<td>1</td>

<td>2</td>

<td>3</td>

<td>4</td>

<td>5</td>

<td>6</td>

<td>7</td>

<td>8</td>

<td>9</td>

</tr>

<tr>

<td>stitched read</td>

<td>2M2D5M</td>

<td colspan="1">1F7S1R</td>

<td class="highlight-green" data-highlight-colour="green">x</td>

<td class="highlight-green" data-highlight-colour="green">x</td>

</tr>

</tbody>

</table>

#### Incompatible Reads

For reads that are completely un-stitchable (incompatible cigar strings), The Stitcher

*   If (FilterUnstichablePairs=TRUE), the Stitcher shall not try to stitch these reads. These reads are omitted from the final bam.

*   Otherwise:
    *   Easy Case: dont stitch these reads. Treat them as unpaired reads.  

    *   Medium Case:  

        *   if reads are not inconsistent (collapseble indels, softclips,)  

            *   push it together and N-ify disagreements.  

        *   if reads are inconsistent (can't even come up with an insertion length that makes sense)  

            *   If one read is bad throughout the overlap (by mapping or by basecall q score), stitch, but take the other read through the overlap. Qscore and direction corresponding to the read that was taken.
            *   If both reads are bad, or have some mix of acceptable data in the overlap (by mapping and basecall q score), stitch, but make the overlap entirely N. Score for each base is 0 and direction is "stitched".

*   *   Hard Case:
        *   TBD, probably involves some local realignment.  

<table class="wrapped"><colgroup><col><col></colgroup>

<tbody>

<tr>

<th>SDS ID</th>

<th>Specification</th>

</tr>

<tr>

<td>SDS-24</td>

<td>

If (FilterUnstichablePairs=FALSE) The Stitcher shall treat un-stitchable reads as unpaired reads.

(if FilterUnstichablePairs=TRUE, see SDS-16)

</td>

</tr>

</tbody>

</table>

# Limitations

By design, the stitched read will contribute 1x coverage to down stream variant calling.  Any overlapping read pair shall contribute 1x to coverage, as this is a more accurate reflection of what is happening on a molecular level. This might be counter-intuitive to the user, who expects 2x coverage in the "overlap" region of the stitched read. Correspondingly, any unpaired reads included in the output bam will therefore count x2 to coverage, or be double-weighted relative to stitched reads.

It is possible that an MNV begins on a base with one read direction and ends on a base with another read direction. In this case, the MNVs direction should be considered stitched by the downstream variant caller (which exempts it from the strand bias filter).

The Stitcher does not do any form of indel realignment.

The Stitcher does not implement its own PCR duplicate detection algorithms, and as such is subject to errors made upstream in in the detection of PCR duplicates. (This is known to happen in the case of low-frequency variants and shot gun sequencing). The Stitcher optionally filters duplicates, when marked in the bam by an upstream duplicate-marking tool. The stitcher presumes if one read is a duplicate, so is its mate. (ie, if one read in a pair is a duplicate, both reads are considered duplicates.) This should always be true biologically, but is not a requirement of the mark duplicate tool.

The Stitcher is not multi-threaded by sample. Its expected that the calling pipeline will handle this, submitting 1 job per bam.

The Stitcher does not include indexing or sorting the output bam. This may be done with Samtools.  

The Stitcher expects that input bams are sorted and indexed.

The Stitcher is not able to correctly process BAMs which have basecall quality scores of >46 (this is highly unlikely to occur, but may happen in the case of some kind of basecall quality post-processing). This limitation is due to the fact that Stitcher sums basecall qualities for agreeing overlapping bases between R1 and R2. The Phred formatting used in BAM quality score encoding does not support values over 93, so having a quality score of >46 in both agreeing bases would lead to invalid BAM quality encoding.