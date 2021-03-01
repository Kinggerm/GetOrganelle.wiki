To take a glimpse of how GetOrganelle works and what the output files look like, in this part, we use GetOrganelle to assemble the _Arabidopsis thaliana_ chloroplast genome from [a simulated mini-dataset](https://github.com/Kinggerm/GetOrganelleGallery/tree/master/Test/reads).

 Computational Resource | Requirements
---- | ----
 System | Linux/MacOS
 Memory | ~600 MB
 CPU time | ~60 sec


## Quickstart

Let's download the reads using `wget`:

    wget https://github.com/Kinggerm/GetOrganelleGallery/raw/master/Test/reads/Arabidopsis_simulated.1.fq.gz
    wget https://github.com/Kinggerm/GetOrganelleGallery/raw/master/Test/reads/Arabidopsis_simulated.2.fq.gz
    # use gitlab if above connection fails
    # wget https://gitlab.com/Kinggerm/GetOrganelleGallery/-/raw/master/Test/reads/Arabidopsis_simulated.1.fq.gz
    # wget https://gitlab.com/Kinggerm/GetOrganelleGallery/-/raw/master/Test/reads/Arabidopsis_simulated.2.fq.gz

then check the integrity of downloaded file using `md5sum`:

    md5sum Arabidopsis_simulated.*.fq.gz
    # 935589bc609397f1bfc9c40f571f0f19  Arabidopsis_simulated.1.fq.gz
    # d0f62eed78d2d2c6bed5f5aeaf4a2c11  Arabidopsis_simulated.2.fq.gz
    # Please re-download the reads if md5 values unmatched

then do the plastome assembly:

    get_organelle_from_reads.py -1 Arabidopsis_simulated.1.fq.gz -2 Arabidopsis_simulated.2.fq.gz -t 1 -o Arabidopsis_simulated.plastome -F embplant_pt -R 10

    # Flag	Value				Illustration
    # -1	Arabidopsis_simulated.1.fq.gz	Input file with the forward paired-end reads (*.fq/.gz/.tar.gz)
    # -2	Arabidopsis_simulated.2.fq.gz	Input file with the reverse paired-end reads (*.fq/.gz/.tar.gz)
    # -t	1				Maximum threads to use. Default: 1
    # -o	Arabidopsis_simulated.plastome	Output directory
    # -F	embplant_pt			Target organelle genome type(s)
    # -R	10				Maximum extension rounds


## Running log

After entering the command following the [Quickstart](#Quickstart), there's nothing else you need to do before it finishes, or crashes abnormally.

Now, you are expected to see the screen information as follows. You don't need (and not recommended) to redirect the screen loggings to a new file using `>`, because `get_organelle_from_reads.py` automatically records them to the output directory, in this case, [Arabidopsis_simulated.plastome/get_org.log.txt](https://github.com/Kinggerm/GetOrganelleGallery/blob/master/Test/results/Arabidopsis_simulated.plastome/get_org.log.txt). Let's print the log file by:

    cat Arabidopsis_simulated.plastome/get_org.log.txt 
> 
> GetOrganelle <a href=#, title="the version">v1.7.0-beta3     # file names changed according to 1.7.4-pre</a>
> 
> get_organelle_from_reads.py assembles organelle genomes from genome skimming data.<br>
> Find updates in `https://github.com/Kinggerm/GetOrganelle` and see README.md for more information.
> 
> Python 3.6.10 |Anaconda, Inc.| (default, Mar 25 2020, 23:51:54)  [GCC 7.3.0]<br>
> PYTHON LIBS: <a href=#, title="required">numpy</a> 1.18.1; <a href=#, title="required">sympy</a> 1.5.1; <a href=#, title="required">scipy</a> 1.4.1; <a href=#, title="optional">psutil 5.7.0</a><br>
> DEPENDENCIES: <a href=#, title="required">Bowtie2</a> 2.3.5.1; <a href=#, title="required">SPAdes</a> 3.12.0; <a href=#, title="required">Blast</a> 2.9.0; <a href=#, title="optional">Bandage</a> 0.8.1<br>
> WORKING DIR: /home/data1<br>
> /root/.pyenv/versions/miniconda3-4.3.30/bin/get_organelle_from_reads.py -1 Arabidopsis_simulated.1.fq.gz -2 Arabidopsis_simulated.2.fq.gz -t 1 -o Arabidopsis_simulated.plastome -F embplant_pt -R 10<br>
>
> 2020-05-24 20:36:30,994 - INFO: Pre-reading fastq ...<br>
> 2020-05-24 20:36:30,994 - INFO: <a href=#, title="The first rough estimation (Tasting) on how many raw reads could help ensure an expected organelle coverage (set by '--reduce-reads-for-coverage'). Only partial data will be used if there were too many raw reads. This dataset is too small and remain unchanged.">Estimating reads to use ...</a> (to use all reads, set '<a href=#, title="Infinite - no coverage limit for output organelle genome. If '--reduce-reads-for-coverage inf' used, no matter how many reads are given (and allowed by '--max-reads'), use them all">--reduce-reads-for-coverage inf</a>')<br>
> 2020-05-24 20:36:31,748 - INFO: Estimating reads to use finished.<br>
> 2020-05-24 20:36:31,748 - INFO: Unzipping reads file: Arabidopsis_simulated.1.fq.gz (8796915 bytes)<br>
> 2020-05-24 20:36:31,926 - INFO: Unzipping reads file: Arabidopsis_simulated.2.fq.gz (9067061 bytes)<br>
> 2020-05-24 20:36:32,094 - INFO: Counting read qualities ...<br>
> 2020-05-24 20:36:32,216 - INFO: Identified quality encoding format = Illumina 1.8+<br>
> 2020-05-24 20:36:32,218 - INFO: Trimming bases with qualities (0.00%): 33..33  !<br>
> 2020-05-24 20:36:32,276 - INFO: Mean error rate = 0.0019<br>
> 2020-05-24 20:36:32,277 - INFO: Counting read lengths ...<br>
> 2020-05-24 20:36:32,485 - INFO: <a href=#, title="post trimming value, not the raw read length">Mean = 150.0 bp, maximum = 150 bp</a>.<br>
> 2020-05-24 20:36:32,485 - INFO: Reads used = <a href=#, title="Number of reads used for downstream analysis. There will be a second estimation in the 'Checking seed reads and parameters' step. There will be a note if number of reads is further reduced.">91563+91563</a><br>
> 2020-05-24 20:36:32,485 - INFO: Pre-reading fastq finished.<br>
>
> 2020-05-24 20:36:32,485 - INFO: Making seed reads ...<br>
> 2020-05-24 20:36:32,486 - INFO: Seed bowtie2 index existed!<br>
> 2020-05-24 20:36:32,487 - INFO: Mapping reads to seed bowtie2 index ...<br>
> 2020-05-24 20:36:41,854 - INFO: Mapping finished.<br>
> 2020-05-24 20:36:41,855 - INFO: Seed reads made: Arabidopsis_simulated.plastome/seed/embplant_pt.initial.fq (14144302 bytes)<br>
> 2020-05-24 20:36:41,855 - INFO: Making seed reads finished.<br>
>
> 2020-05-24 20:36:41,856 - INFO: Checking seed reads and parameters ...<br>
> 2020-05-24 20:36:41,856 - INFO: The automatically-estimated parameter(s) do not ensure the best choice(s).<br>
> 2020-05-24 20:36:41,856 - INFO: If the result graph is not a circular organelle genome, <br>
> 2020-05-24 20:36:41,856 - INFO:   you could adjust the value(s) of '-w'/'-R' for another new run.<br>
> 2020-05-24 20:36:44,801 - INFO: Pre-assembling mapped reads ...<br>
> 2020-05-24 20:36:50,128 - INFO: Pre-assembling mapped reads finished.<br>
> 2020-05-24 20:36:50,128 - INFO: <a href=#, title="This value is important for estimation of word size(s) and number of reads to be used in the extending+assembly process. In this case, due to the base-coverage (38.07) is estimated to be lower than the expectation (500, the value following '--reduce-reads-for-coverage'), the program kept the number of reads unchanged (no extra notice). ">Estimated embplant_pt-hitting base-coverage = 38.07</a><br>
> 2020-05-24 20:36:50,128 - INFO: Estimated word size(s): 86<br>
> 2020-05-24 20:36:50,128 - INFO: Setting '-w 86'<br>
> 2020-05-24 20:36:50,129 - INFO: Setting '--max-extending-len inf'<br>
> 2020-05-24 20:36:50,200 - INFO: Checking seed reads and parameters finished.<br>
>
> 2020-05-24 20:36:50,200 - INFO: Making read index ...<br>
> 2020-05-24 20:36:51,337 - INFO: Mem 0.284 G, <a href=#, title="unique reads for extending used for speeding up extending step, while the extended reads used for assembly will keep duplicated reads.">178623</a> candidates in all <a href=#, title="=number_of_reads=91563+91563">183126 reads</a><br>
> 2020-05-24 20:36:51,338 - INFO: Pre-grouping reads ...<br>
> 2020-05-24 20:36:51,338 - INFO: Setting '--pre-w 86'<br>
> 2020-05-24 20:36:51,352 - INFO: <a href=#, title="Current memory usage. If python lib psutil was installed, get_organelle_from_read.py will record every memory usage peak.">Mem</a> 0.284 G, 4074/4074 used/duplicated<br>
> 2020-05-24 20:36:51,673 - INFO: Mem 0.284 G, 427 groups made.<br>
> 2020-05-24 20:36:51,683 - INFO: Making read index finished.<br>
>
> 2020-05-24 20:36:51,683 - INFO: Extending ...<br>
> 2020-05-24 20:36:51,683 - INFO: Adding initial words ...<br>
> 2020-05-24 20:36:53,534 - INFO: AW 1199618<br>
> 2020-05-24 20:36:55,607 - INFO: Round 1: 178623/178623 <a href=#, title="Current accepted number of unique reads">AI 40466</a> <a href=#, title="Current accepted number of words. This number highly correlates the memory usage and primary assembly size before slimming. Ideally it should be similar to organelle genome size, however, due to the sequencing error and sequence similarity among nuclear and organelle chromosomes, it's usually hundreds to thousands larger. Use '--max-n-words' to set the limit but risk incomplete target genome. ">AW 1215886</a> <a href=#, title="Current memory usage. If python lib psutil was installed, get_organelle_from_read.py will record every memory usage peak.">Mem 0.391</a><br>
> 2020-05-24 20:36:56,650 - INFO: Round 2: 178623/178623 AI 40485 AW 1216028 Mem 0.391<br>
> 2020-05-24 20:36:57,698 - INFO: Round 3: 178623/178623 AI 40485 AW 1216028 Mem 0.391<br>
> 2020-05-24 20:36:57,698 - INFO: <a href=#, title="There are 5 terminating criteria: &#10;1) no more target reads found, &#10;2) meet the round limit set by '-R', &#10;3) meet the number of words limit set by '--max-n-words', &#10;4) meet the extending length set by '--max-extending-len', &#10;5) one-time keyboard interupt (ctrl+c). &#10;All those criteria (including keyboard interupt) will only stop extending process but not the whole run.">No more reads found and terminated ...</a><br>
> 2020-05-24 20:36:58,111 - INFO: Extending finished.<br>
>
> 2020-05-24 20:36:58,119 - INFO: Separating extended fastq file ... <br>
> 2020-05-24 20:36:58,237 - INFO: Setting '-k 21,55,85,115'<br>
> 2020-05-24 20:36:58,237 - INFO: Assembling using SPAdes ...<br>
> 2020-05-24 20:36:58,245 - INFO: spades.py -t 1  -1 Arabidopsis_simulated.plastome/extended_1_paired.fq -2 Arabidopsis_simulated.plastome/extended_2_paired.fq --s1 Arabidopsis_simulated.plastome/extended_1_unpaired.fq --s2 Arabidopsis_simulated.plastome/extended_2_unpaired.fq -k 21,55,85,115 -o Arabidopsis_simulated.plastome/extended_spades<br>
> 2020-05-24 20:37:21,710 - INFO: Insert size = 499.355, deviation = 9.90921, left quantile = 487, right quantile = 512<br>
> 2020-05-24 20:37:21,710 - INFO: Assembling finished.<br>
>
> 2020-05-24 20:37:22,807 - INFO: Slimming Arabidopsis_simulated.plastome/extended_spades/K115/assembly_graph.fastg finished!<br>
> 2020-05-24 20:37:23,859 - INFO: Slimming Arabidopsis_simulated.plastome/extended_spades/K85/assembly_graph.fastg finished!<br>
> 2020-05-24 20:37:24,883 - INFO: Slimming Arabidopsis_simulated.plastome/extended_spades/K55/assembly_graph.fastg finished!<br>
> 2020-05-24 20:37:24,883 - INFO: <a href=#, title="K21 was skipped for the resulting graph will be too repetitive for most organelle genome. But a k-mer gradient (such as the default '-k 21,55,85,115') is still highly recommended because SPAdes combines the assemblies from multiple k-mers.">Slimming assembly graphs finished.</a><br>
>
> 2020-05-24 20:37:24,883 - INFO: Extracting embplant_pt from the assemblies ...<br>
> 2020-05-24 20:37:24,884 - INFO: Disentangling Arabidopsis_simulated.plastome/extended_spades/K115/assembly_graph.fastg.extend-embplant_pt-embplant_mt.fastg</a> as a circular genome ... <br>
> 2020-05-24 20:37:25,168 - INFO: Vertex_3128 #copy = 1<br>
> 2020-05-24 20:37:25,169 - INFO: Vertex_3158 #copy = 2<br>
> 2020-05-24 20:37:25,169 - INFO: Vertex_3160 #copy = 1<br>
> 2020-05-24 20:37:25,169 - INFO: Average embplant_pt kmer-coverage = 10.2<br>
> 2020-05-24 20:37:25,169 - INFO: Average embplant_pt base-coverage = 42.4<br>
> 2020-05-24 20:37:25,169 - INFO: Writing output ...<br>
> 2020-05-24 20:37:25,216 - WARNING: More than one circular genome structure produced ...<br>
> 2020-05-24 20:37:25,217 - WARNING: Please check the final result to confirm whether they are simply <a href=#, title="In this case: yes. Both the two paths are usable and equivalent. Please refer to JF Walker et al. 2015. Sources of inversion variation in the small single copy (SSC) region of chloroplast genomes">flip-flop configurations</a>!<br>
> 2020-05-24 20:37:25,853 - INFO: Detecting large repeats (>1000 bp) in PATH1 with IRs detected, Total:LSC:SSC:Repeat(bp) = 154478:84170:17780:26264<br>
> 2020-05-24 20:37:25,853 - INFO: Writing PATH1 of complete embplant_pt to Arabidopsis_simulated.plastome/embplant_pt.K115.complete.graph1.1.path_sequence.fasta<br>
> 2020-05-24 20:37:25,855 - INFO: Writing PATH2 of complete embplant_pt to Arabidopsis_simulated.plastome/embplant_pt.K115.complete.graph1.2.path_sequence.fasta<br>
> 2020-05-24 20:37:25,855 - INFO: Writing GRAPH to Arabidopsis_simulated.plastome/embplant_pt.K115.complete.graph1.selected_graph.gfa<br>
> 2020-05-24 20:37:26,025 - INFO: Writing GRAPH image to <a href=#, title="Generated when Bandage was added to the $PATH (optional)">Arabidopsis_simulated.plastome/embplant_pt.K115.complete.graph1.selected_graph.png</a><br>
> 2020-05-24 20:37:26,026 - INFO: <a href=#, title="Successful result">Result status of embplant_pt: circular genome</a><br>
> 2020-05-24 20:37:26,045 - INFO: Please check the produced assembly image or manually visualize Arabidopsis_simulated.plastome/extended_K115.assembly_graph.fastg.extend-embplant_pt-embplant_mt.fastg using <a href=#, title="Tips for Bandage visualization: &#10;1) The coverage is kmer-coverage not base-coverage. &#10;2) The contig size contains overlap, so the real single copy region is actually shorter than the single-copy contig in the graph. &#10;3) The concomitant cognominal *.csv file provides not only 'database' but also 'loci' and other information under the 'Node labels - CSV data', which helps manual completion.">Bandage</a> to confirm the final result.<br>
> 2020-05-24 20:37:26,045 - INFO: Writing output finished.<br>
> 2020-05-24 20:37:26,046 - INFO: Extracting embplant_pt from the assemblies finished.<br>
>
> <br>
> Total cost 55.57 s<br>
> Thank you!

Explanations are added to highlighted items where you can put your mouse upon to see.


## Output files


You will see the following files in the output directory `Arabidopsis_simulated.plastome` to be the main output files. In samples with IRs, two isomeric plastome sequences will be generated, differing in the orientation of SSC. These two isomers both exist in the plant ([Palmer 1983](https://doi.org/10.1038%2F301092a0); [JF Walker et al. 2015](https://bsapubs.onlinelibrary.wiley.com/doi/full/10.3732/ajb.1500299)) and are both usable. In practice, people usually arbitrarily use the one with a commonly-used order (e.g. [_Arabidopsis thaliana_ NC_000932.1](https://www.ncbi.nlm.nih.gov/nuccore/NC_000932.1/)). 

  * **embplant_pt.K115.complete.graph1.<a href=#, title="isomer 1">1</a>.path_sequence.fasta** &nbsp;&nbsp;&nbsp;&nbsp; assembled genome
    > \>3160-,3158-,<a href=#, title="reverse direction of contig 3128">3128-</a>,3158+(circular)<br>
    > ATGGGCGAACGACGGGAATTGAACCCGCGATGGTGAA ..
  * **embplant_pt.K115.complete.graph1.<a href=#, title="isomer 2">2</a>.path_sequence.fasta** &nbsp;&nbsp;&nbsp;&nbsp; assembled genome
    > \>3160-,3158-,<a href=#, title="forward direction of contig 3128">3128+</a>,3158+(circular)<br>
    > ATGGGCGAACGACGGGAATTGAACCCGCGATGGTGAA ..
  * **embplant_pt.K115.complete.graph1.selected_graph.gfa** &nbsp;&nbsp;&nbsp;&nbsp; organelle genome assembly graph
    > S	3160	CTGTGACACGTTCACTAAAA ..<br>
    > S	3158	AATGATCCTCTTTTTTTTTT ..<br>
    > S	3128	GATGAATTCCACGTTCGAAC ..<br>
    > L	3160	-	3158	-	115M<br>
    > L	3160	+	3158	-	115M<br>
    > L	3158	-	3128	-	115M<br>
    > L	3158	-	3128	+	115M
  * **embplant_pt.K115.complete.graph1.selected_graph.png** &nbsp;&nbsp;&nbsp;&nbsp; <a href=#, title="Tips for Bandage visualization: &#10;1) The coverage is kmer-coverage not base-coverage. &#10;2) The contig size contains overlap, so the real single copy region is actually shorter than the single-copy contig in the graph. &#10;3) The concomitant cognominal *.csv file provides not only 'database' but also 'loci' and other information under the 'Node labels - CSV data', which helps manual completion.">Bandage-visualized</a>
![](https://github.com/Kinggerm/GetOrganelleGallery/blob/master/Test/results/Arabidopsis_simulated.plastome/embplant_pt.K115.complete.graph1.selected_graph.png)
    This file will be generated when `Bandage` was added to the $PATH (optional).
  * **get_org.log.txt** &nbsp;&nbsp;&nbsp;&nbsp; the log file
  * **extended_<a href=#, title="resulting from kmer 115, depending on which kmer generated the complete organelle genome">K115</a>.assembly_graph.fastg** &nbsp;&nbsp;&nbsp;&nbsp; the original assembly graph file produced by SPAdes
  * **extended_K115.assembly_graph.fastg.<a href=#, title="Indicating that this file keeps all target associated contigs (target-hitting contigs and their connected contigs).&#10;In this chloroplast genome assembly case, it keep both plastome and mitogenome associated contigs for downstream separation">extend-embplant_pt-embplant_mt</a>.fastg** slimmed intermediate assembly graph &nbsp;&nbsp;&nbsp;&nbsp;
  * **extended_K115.assembly_graph.fastg.extend-embplant_pt-embplant_mt.<a href=#, title="A TAB-formatted file with the extension '.csv' to be in conformity with Bandage, recording the contig label table">csv</a>** &nbsp;&nbsp;&nbsp;&nbsp; 

Besides, you will find lots of temporary files that you can delete them after a successful assembly:

  * seed &nbsp;&nbsp;&nbsp;&nbsp; subfolder of seed reads and parameter estimation temp files
    * embplant_pt.initial.sam &nbsp;&nbsp;&nbsp;&nbsp; mapping alignment
    * embplant_pt.initial.fq &nbsp;&nbsp;&nbsp;&nbsp; seed reads used for read extending
    * embplant_pt.initial.fq.spades &nbsp;&nbsp;&nbsp;&nbsp; used for parameter estimation, draft assembly
  * extended_1_paired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - paired forward
  * extended_1_unpaired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - unpaired forward
  * extended_2_paired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - paired reverse
  * extended_2_unpaired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - unpaired reverse
  * extended_spades &nbsp;&nbsp;&nbsp;&nbsp; subfolder of SPAdes assemblies
    * scaffolds.paths
    * assembly_graph_with_scaffolds.gfa
    * assembly_graph.fastg
    * spades.log**
    * K115
      * assembly_graph.fastg.extend-embplant_pt-embplant_mt.fastg
      * assembly_graph.fastg.extend-embplant_pt-embplant_mt.csv
      * (other files)
    * K85
      * assembly_graph.fastg.extend-embplant_pt-embplant_mt.fastg
      * assembly_graph.fastg.extend-embplant_pt-embplant_mt.csv
      * (other files)
    * K55
      * assembly_graph.fastg.extend-embplant_pt-embplant_mt.fastg
      * assembly_graph.fastg.extend-embplant_pt-embplant_mt.csv
      * (other files)
    * (other files) &nbsp;&nbsp;&nbsp;&nbsp; K21, input_dataset.yaml, contigs.fasta, scaffolds.fasta, etc.