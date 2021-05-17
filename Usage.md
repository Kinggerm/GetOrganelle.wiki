
- [Main scripts](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#main-scripts)
  * [get_organelle_from_reads.py](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#get_organelle_from_readspy)
  * [get_organelle_from_assembly.py](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#get_organelle_from_assemblypy)
- [Utilities](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#utilities)
  * [slim_graph.py](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#slim_graphpy)
  * [summary_get_organelle_output.py](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#summary_get_organelle_outputpy)

## Main scripts

### get_organelle_from_reads.py

The minimal recipe of assembling an organelle genome (e.g. chloroplast genome) from reads is:

    get_organelle_from_reads.py -1 forward.fq -2 reverse.fq -o plastome_output -R 15 -k 21,45,65,85,105 -F embplant_pt 

A **brief** introduction of frequently-used arguments can be found by:

    get_organelle_from_reads.py -h

<table>
<tbody>

<tr>
<td id="gor-b-options-1" nowrap="nowrap"><code>-1</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with forward paired-end reads (*.fq/.gz/.tar.gz).</td></tr>

<tr>
<td id="gor-b-options-2" nowrap="nowrap"><code>-2</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with reverse paired-end reads (*.fq/.gz/.tar.gz).</td></tr>

<tr>
<td id="gor-b-options-u" nowrap="nowrap"><code>-u</code></td>
<td nowrap="nowrap">str</td>
<td>Input file(s) with unpaired (single-end) reads. </td></tr>

<tr>
<td id="gor-b-options-o" nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory.</td></tr>

<tr>
<td id="gor-b-options-s" nowrap="nowrap"><code>-s</code></td>
<td nowrap="nowrap">str</td>
<td>Input fasta format file as initial seed. SEQ_DB_PATH/*.fasta</td></tr>

<tr>
<td id="gor-b-options-w" nowrap="nowrap"><code>-w</code></td>
<td nowrap="nowrap">int/float</td>
<td>Word size (W) for extension. Default: auto-estimated</td></tr>

<tr>
<td id="gor-b-options-R" nowrap="nowrap"><code>-R</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum extension rounds (suggested: >=2). Default: 15 (embplant_pt)</td></tr>

<tr>
<td id="gor-b-options-F" nowrap="nowrap"><code>-F</code></td>
<td nowrap="nowrap">str</td>
<td>Target organelle genome type(s): <br>embplant_pt<br>other_pt<br>embplant_mt<br>embplant_nr<br>animal_mt<br>fungus_mt<br>fungus_nr<br>anonym<br>embplant_pt,embplant_mt<br>other_pt,embplant_mt,fngus_mt</td></tr>

<tr>
<td id="gor-b-options--max-reads" nowrap="nowrap"><code>--max-reads</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum number of reads to be used per file. Default: <br>1.5E7 (-F embplant_pt/embplant_nr/fungus_mt/fungus_nr); <br>7.5E7 (-F embplant_mt/other_pt/anonym); <br>3E8 (-F animal_mt)</td></tr>

<tr>
<td id="gor-b-options--fast" nowrap="nowrap"><code>--fast</code></td>
<td nowrap="nowrap"></td>
<td>="-R 10 -t 4 -J 5 -M 7 --max-n-words 3E7 --larger-auto-ws --disentangle-time-limit 360"</td></tr>

<tr>
<td id="gor-b-options-k" nowrap="nowrap"><code>-k</code></td>
<td nowrap="nowrap">int[,int]</td>
<td>SPAdes kmer settings. Default: 21,55,85,115</td></tr>

<tr>
<td id="gor-b-options-t" nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use. Default: 1</td></tr>

<tr>
<td id="gor-b-options-P" nowrap="nowrap"><code>-P</code></td>
<td nowrap="nowrap">int</td>
<td>Pre-grouping value. Default: int(2E5)</td></tr>

<tr>
<td id="gor-b-options-v" nowrap="nowrap"><code>-v</code></td>
<td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>

<tr>
<td id="gor-b-options-h" nowrap="nowrap"><code>-h</code></td>
<td nowrap="nowrap"></td>
<td>print brief introduction for frequently-used options.</td></tr>

<tr>
<td id="gor-b-options--help" nowrap="nowrap"><code>--help</code></td>
<td nowrap="nowrap"></td>
<td>print verbose introduction for all options.</td></tr>
</tbody>
</table>

A **detailed** introduction of all arguments can be found by:

    get_organelle_from_reads.py --help

<table>
<tbody>
<tr>
<td id="gor-options-1" nowrap="nowrap"><code>-1</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with forward paired-end reads (format: fastq/fastq.gz/fastq.tar.gz).</td></tr>

<tr>
<td id="gor-options-2" nowrap="nowrap"><code>-2</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with reverse paired-end reads (format: fastq/fastq.gz/fastq.tar.gz).</td></tr>

<tr>
<td id="gor-options-u" nowrap="nowrap"><code>-u</code></td>
<td nowrap="nowrap">str</td>
<td>Input file(s) with unpaired (single-end) reads (format: fastq/fastq.gz/fastq.tar.gz). 
files could be comma-separated lists such as 'seq1.fq,seq2.fq'.</td></tr>

<tr>
<td id="gor-options-o" nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory. Overwriting files if directory exists.</td></tr>

<tr>
<td id="gor-options-s" nowrap="nowrap"><code>-s</code></td>
<td nowrap="nowrap">str</td>
<td>Seed sequence(s). Input fasta format file as initial seed. A seed sequence in GetOrganelle is only used for identifying initial organelle reads. 
The assembly process is purely de novo. Should be a list of files split by comma(s) on a multi-organelle mode, with the same list length to organelle_type (followed by '-F'). 
Default: SEQ_DB_PATH/*.fasta</td></tr>

<tr>
<td id="gor-options-a" nowrap="nowrap"><code>-a</code></td>
<td nowrap="nowrap">str</td>
<td>Anti-seed(s). Not suggested unless what you really know what you are doing. Input fasta format file as anti-seed, where the extension process stop. Typically serves as excluding plastid reads when extending mitochondrial reads, or the other way around. You should be cautious about using this option, because if the anti-seed includes some word in the target but not in the seed, the result would have gaps. For example, use the embplant_mt and embplant_pt from the same plant-species as seed and anti-seed.</td></tr>

<tr>
<td id="gor-options--max-reads" nowrap="nowrap"><code>--max-reads</code></td>
<td nowrap="nowrap">int</td>
<td>Hard bound for maximum number of reads to be used per file. A input larger than 536870911 will be treated as infinity (INF). Default: 
<br>1.5E7 (-F embplant_pt/embplant_nr/fungus_mt/fungus_nr); 
<br>7.5E7 (-F embplant_mt/other_pt/anonym); 
<br>3E8 (-F animal_mt)</td></tr>

<tr>
<td id="gor-options--reduce-reads-for-coverage" nowrap="nowrap"><code>--reduce-reads-for-coverage</code></td>
<td nowrap="nowrap">float</td>
<td>Soft bound for maximum number of reads to be used according to target-hitting base coverage. If the estimated target-hitting base coverage is too high and over this VALUE, GetOrganelle automatically reduce the number of reads to generate a final assembly with base coverage close to this VALUE. This design could greatly save computational resources in many situations. A mean base coverage over 500 is extremely sufficient for most cases. This VALUE must be larger than 10. Set this VALUE to inf to disable reducing. Default: 500.</td></tr>

<tr>
<td id="gor-options--max-ignore-percent" nowrap="nowrap"><code>--max-ignore-percent</code></td>
<td nowrap="nowrap">float</td>
<td>The maximum percent of bases to be ignore in extension, due to low quality. Default: 0.01</td></tr>

<tr>
<td id="gor-options--phred-offset" nowrap="nowrap"><code>--phred-offset</code></td>
<td nowrap="nowrap">int</td>
<td>Phred offset for spades-hammer. Default: GetOrganelle-autodetect</td></tr>

<tr>
<td id="gor-options--min-quality-score" nowrap="nowrap"><code>--min-quality-score</code></td>
<td nowrap="nowrap">int</td>
<td>Minimum quality score in extension. This value would be automatically decreased to prevent ignoring too much raw data (see --max-ignore-percent).Default: 1 ('"' in Phred+33; 'A' in Phred+64/Solexa+64)</td></tr>

<tr>
<td id="gor-options--prefix" nowrap="nowrap"><code>--prefix</code></td>
<td nowrap="nowrap">str</td>
<td>Add extra prefix to resulting files under the output directory.</td></tr>

<tr>
<td id="gor-options--out-per-round" nowrap="nowrap"><code>--out-per-round</code></td>
<td nowrap="nowrap"></td>
<td>Enable output per round. Choose to save memory but cost more time per round.</td></tr>

<tr>
<td id="gor-options--zip-files" nowrap="nowrap"><code>--zip-files</code></td>
<td nowrap="nowrap"></td>
<td>Choose to compress fq/sam files using gzip.</td></tr>

<tr>
<td id="gor-options--keep-temp" nowrap="nowrap"><code>--keep-temp</code></td>
<td nowrap="nowrap"></td>
<td>Choose to keep the running temp/index files.</td></tr>

<tr>
<td id="gor-options--config-dir" nowrap="nowrap"><code>--config-dir</code></td>
<td nowrap="nowrap">str</td>
<td>The directory where the configuration file and default databases were placed. 
The default value also can be changed by adding 'export GETORG_PATH=your_favor' to the shell script (e.g. ~/.bash_profile or ~/.bashrc) 
<br>Default: ~/.GetOrganelle</td></tr>

<tr>
<td id="gor-options-F" nowrap="nowrap"><code>-F</code></td>
<td nowrap="nowrap">str</td>
<td>This flag should be followed with embplant_pt (embryophyta plant plastome), other_pt (non-embryophyta plant plastome), 
embplant_mt (plant mitogenome), embplant_nr (plant nuclear ribosomal RNA), animal_mt (animal mitogenome), fungus_mt (fungus
mitogenome), fungus_nr (fungus nuclear ribosomal RNA)or embplant_mt,other_pt,fungus_mt (the combination of any of above organelle genomes split by comma(s),
which might be computationally more intensive than separate runs), or anonym (uncertain organelle genome type).  
The anonym should be used with customized seed and label databases ('-s' and '--genes'). 
<br>For easy usage and compatibility of old versions, following redirection would be automatically fulfilled without
warning: 
<br>plant_cp->embplant_pt; <br>plant_pt->embplant_pt;
<br>plant_mt->embplant_mt; <br>plant_nr->embplant_nr
</td></tr>

<tr>
<td id="gor-options--fast" nowrap="nowrap"><code>--fast</code></td>
<td nowrap="nowrap"></td>
<td>="-R 10 -t 4 -J 5 -M 7 --max-n-words 3E7 --larger-auto-ws --disentangle-time-limit 360" This option is suggested for homogeneously and highly covered data (very fine data). You can overwrite the value of a specific option listed above by adding that option along with the "--fast" flag. You could try GetOrganelle with this option for a list of samples and run a second time without this option for the rest with incomplete results. </td></tr>

<tr>
<td id="gor-options--memory-save" nowrap="nowrap"><code>--memory-save</code></td>
<td nowrap="nowrap"></td>
<td>="--out-per-round -P 0 --remove-duplicates 0" You can overwrite the value of a specific option listed above by adding that option along with the "--memory-save" flag. A larger '-R' value is suggested when "--memory-save" is chosen.</td></tr>

<tr>
<td id="gor-options--memory-unlimited" nowrap="nowrap"><code>--memory-unlimited</code></td>
<td nowrap="nowrap"></td>
<td>="-P 1E7 --index-in-memory --remove-duplicates 2E8 --min-quality-score -5 --max-ignore-percent 0" You can overwrite the value of a specific option listed above by adding that option along with the "--memory-unlimited" flag. </td></tr>

<tr>
<td id="gor-options-w" nowrap="nowrap"><code>-w</code></td>
<td nowrap="nowrap">int/float</td>
<td>Word size (W) for pre-grouping (if not assigned by '--pre-w'</td></tr>

<tr>
<td id="gor-options--pre-w" nowrap="nowrap"><code>--pre-w</code></td>
<td nowrap="nowrap">int/float</td>
<td>Word size (W) for pre-grouping. Used to reproduce result when word size is a certain value during pregrouping process and later changed during reads extending process. Similar to word size. Default: the same to word size.</td></tr>

<tr>
<td id="gor-options-R" nowrap="nowrap"><code>-R</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum number of extending rounds (suggested: >=2). Default: 
<br>15 (-F embplant_pt), 
<br>30 (-F embplant_mt/other_pt), 
<br>10 (-F embplant_nr/animal_mt/fungus_mt/fungus_nr), 
<br>inf (-P 0).</td></tr>

<tr>
<td id="gor-options--max-n-words" nowrap="nowrap"><code>--max-n-words</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum number of words to be used in total.Default: 
<br>4E8 (-F embplant_pt), 
<br>2E8 (-F embplant_nr/fungus_mt/fungus_nr/animal_mt), 
<br>2E9 (-F embplant_mt/other_pt)</td></tr>

<tr>
<td id="gor-options-J" nowrap="nowrap"><code>-J</code></td>
<td nowrap="nowrap">int</td>
<td>The length of step for checking words in reads during extending process (integer >= 1). 
When you have reads of high quality, the larger the number is, the faster the extension will be, 
the more risk of missing reads in low coverage area. 
Choose 1 to choose the slowest but safest extension strategy. Default: 3</td></tr>

<tr>
<td id="gor-options-M" nowrap="nowrap"><code>-M</code></td>
<td nowrap="nowrap">int</td>
<td>(Beta parameter) The length of step for building words from seeds during extending process (integer >= 1). 
When you have reads of high quality, the larger the number is, the faster the extension will be, 
the more risk of missing reads in low coverage area. 
Another usage of this mesh size is to choose a larger mesh size coupled with a smaller word size, 
which makes smaller word size feasible when memory is limited.Choose 1 to choose the slowest but safest extension strategy. Default: 2</td></tr>

<tr>
<td id="gor-options--bowtie2-options" nowrap="nowrap"><code>--bowtie2-options</code></td>
<td nowrap="nowrap">"str"</td>
<td>Bowtie2 options, such as '--ma 3 --mp 5,2 --very-fast -t'. Default: --very-fast -t.</td></tr>

<tr>
<td id="gor-options--larger-auto-ws" nowrap="nowrap"><code>--larger-auto-ws</code></td>
<td nowrap="nowrap"></td>
<td>By using this flag, the empirical function for estimating W would tend to produce a relative larger W, which would speed up the matching in extending, reduce the memory cost in extending, but increase the risk of broken final graph. Suggested when the data is good with high and homogenous coverage.</td></tr>

<tr>
<td id="gor-options--target-genome-size" nowrap="nowrap"><code>--target-genome-size</code></td>
<td nowrap="nowrap"></td>
<td>Hypothetical value(s) of target genome size. 
This is only used for estimating word size when no '-w word_size' is given. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
Default: 
<br>130000 (-F embplant_pt)
<br>390000 (-F embplant_mt)
<br>13000 (-F embplant_nr)
<br>39000 (-F other_pt)
<br>13000 (-F animal_mt)
<br>65000 (-F fungus_mt)
<br>13000 (-F fungus_nr)
<br>39000,390000,65000 (-F other_pt,embplant_mt,fungus_mt)
</td></tr>

<tr>
<td id="gor-options--max-extending-len" nowrap="nowrap"><code>--max-extending-len</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum extending length(s) derived from the seed(s). 
A single value could be a non-negative number, or inf (infinite) or auto (automatic estimation). 
This is designed for properly stopping the extending from getting too long and saving computational resources. 
However, empirically, a maximum extending length value larger than 6000 would not be helpful for saving computational resources. 
This value would not be precise in controlling output size, especially when pre-group (followed by '-P') is turn on.
In the auto mode, the maximum extending length is estimated based on the sizes of the gap regions that not covered in
the seed sequences. A sequence of a closely related species would be preferred for estimating a better maximum extending length value. 
If you are using limited loci, e.g. rbcL gene as the seed for assembling the whole plastome (with extending length ca. 75000 >> 6000), 
you should set maximum extending length to inf. 
Should be a list of numbers/auto/no split by comma(s) on a multi-organelle mode, with the same list length to organelle_type (followed by '-F').
Default: inf.</td></tr>

<tr>
<td id="gor-options-k" nowrap="nowrap"><code>-k</code></td>
<td nowrap="nowrap">int[,int]</td>
<td>SPAdes kmer settings. Use the same format as in SPAdes. illegal kmer values would be automatically discarded by GetOrganelle. Default: 21,55,85,115</td></tr>

<tr>
<td id="gor-options--spades-options" nowrap="nowrap"><code>--spades-options</code></td>
<td nowrap="nowrap">"str"</td>
<td>Other SPAdes options. Use double quotation marks to include all the arguments and parameters.</td></tr>

<tr>
<td id="gor-options--no-spades" nowrap="nowrap"><code>--no-spades</code></td>
<td nowrap="nowrap"></td>
<td>Disable SPAdes.</td></tr>

<tr>
<td id="gor-options--ignore-k" nowrap="nowrap"><code>--ignore-k</code></td>
<td nowrap="nowrap">int</td>
<td>A kmer threshold below which, no slimming/disentangling would be executed on the result. Default: 40</td></tr>

<tr>
<td id="gor-options--genes" nowrap="nowrap"><code>--genes</code></td>
<td nowrap="nowrap">str</td>
<td>Followed with a customized database (a fasta file or the base name of a blast database) containing
or made of ONE set of protein coding genes and ribosomal RNAs extracted from ONE reference genome that you want to assemble. 
Should be a list of databases split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
This is optional for any organelle mentioned in '-F' but required for 'anonym'. 
By default, default database(s) in LBL_DB_PATH would be used contingent on the organelle types chosen (-F).
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>

<tr>
<td id="gor-options--ex-genes" nowrap="nowrap"><code>--ex-genes</code></td>
<td nowrap="nowrap">str</td>
<td>This is optional and Not suggested, since non-target contigs could contribute information 
for better downstream coverage-based clustering. Followed with a customized database 
(a fasta file or the base name of a blast database) containing or made of protein coding genes and 
ribosomal RNAs extracted from reference genome(s) that you want to exclude. Could be a list of databases split by comma(s) 
but NOT required to have the same list length to organelle_type (followed by '-F'). 
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>

<tr>
<td id="gor-options--disentangle-df" nowrap="nowrap"><code>--disentangle-df</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for differentiate genome type of contigs. The genome type of contigs are determined by blast. Default: 10.0</td></tr>

<tr>
<td id="gor-options--contamination-depth" nowrap="nowrap"><code>--contamination-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming contamination in parallel contigs. Default: 3.</td></tr>

<tr>
<td id="gor-options--contamination-similarity" nowrap="nowrap"><code>--contamination-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming contaminating contigs. Default: 0.9</td></tr>

<tr>
<td id="gor-options--no-degenerate" nowrap="nowrap"><code>--no-degenerate</code></td>
<td nowrap="nowrap"></td>
<td>Disable making consensus from parallel contig based on nucleotide degenerate table.</td></tr>

<tr>
<td id="gor-options--degenerate-depth" nowrap="nowrap"><code>--degenerate-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming parallel contigs. Default: 1.5</td></tr>

<tr>
<td id="gor-options--degenerate-similarity" nowrap="nowrap"><code>--degenerate-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming parallel contigs. Default: 0.98</td></tr>

<tr>
<td id="gor-options--disentangle-time-limit" nowrap="nowrap"><code>--disentangle-time-limit</code></td>
<td nowrap="nowrap">int</td>
<td>Time limit (second) for each try of disentangling a graph file as a circular genome. Disentangling a graph as contigs is not limited. Default: 1800</td></tr>

<tr>
<td id="gor-options--expected-max-size" nowrap="nowrap"><code>--expected-max-size</code></td>
<td nowrap="nowrap">str</td>
<td>Expected maximum target genome size(s) for disentangling. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, with the same list length to organelle_type 
(followed by '-F').
Default: 
<br>250000 (-F embplant_pt/fungus_mt), 
<br>25000 (-F embplant_nr/animal_mt/fungus_nr), 
<br>1000000 (-F embplant_mt/other_pt),
<br>1000000,1000000,250000 (-F other_pt,embplant_mt,fungus_mt)
</td></tr>

<tr>
<td id="gor-options--expected-min-size" nowrap="nowrap"><code>--expected-min-size</code></td>
<td nowrap="nowrap">str</td>
<td>Expected minimum target genome size(s) for disentangling. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
Default: 10000 for all</td></tr>

<tr>
<td id="gor-options--reverse-lsc" nowrap="nowrap"><code>--reverse-lsc</code></td>
<td nowrap="nowrap"></td>
<td>For '-F embplant_pt' with complete circular result, by default, the direction of the starting contig (usually the LSC region) is determined as the direction with less ORFs. Choose this option to reverse the direction of the starting contig when result is circular. Actually, both directions are biologically equivalent to each other. The reordering of the direction is only for easier downstream analysis.</td></tr>

<tr>
<td id="gor-options--max-paths-num" nowrap="nowrap"><code>--max-paths-num</code></td>
<td nowrap="nowrap">int</td>
<td>Repeats would dramatically increase the number of potential isomers (paths). This option was used to export a certain amount of paths out of all possible paths per assembly graph. Default: 1000</td></tr>

<tr>
<td id="gor-options-t" nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use.</td></tr>

<tr>
<td id="gor-options-P" nowrap="nowrap"><code>-P</code></td>
<td nowrap="nowrap">int</td>
<td>The maximum number (integer) of high-covered reads to be pre-grouped before extending process. pre_grouping is suggested when the whole genome coverage is shallow but the organ genome coverage is deep. The default value is 2E5. For personal computer with 8G memory, we suggest no more than 3E5. A larger number (ex. 6E5) would run faster but exhaust memory in the first few minutes. Choose 0 to disable this process.</td></tr>

<tr>
<td id="gor-options--which-blast" nowrap="nowrap"><code>--which-blast</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to BLAST binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/ncbi-blast" first, then $PATH</td></tr>

<tr>
<td id="gor-options--which-bowtie2" nowrap="nowrap"><code>--which-bowtie2</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to Bowtie2 binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/bowtie2" first, then $PATH</td></tr>

<tr>
<td id="gor-options--which-spades" nowrap="nowrap"><code>--which-spades</code></td>
<td nowrap="nowrap"></td>
<td>Assign the path to SPAdes binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/SPAdes" first, then $PATH</td></tr>

<tr>
<td id="gor-options--which-bandage" nowrap="nowrap"><code>--which-bandage</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to bandage binary file if not added to the path. Default: try $PATH</td></tr>

<tr>
<td id="gor-options--continue" nowrap="nowrap"><code>--continue</code></td>
<td nowrap="nowrap"></td>
<td>Several check points based on files produced, rather than on the log file, so keep in mind that this script will NOT detect the difference between this input parameters and the previous ones.</td></tr>

<tr>
<td id="gor-options--overwrite" nowrap="nowrap"><code>--overwrite</code></td>
<td nowrap="nowrap"></td>
<td>Overwrite previous file if existed. </td></tr>

<tr>
<td id="gor-options--index-in-memory" nowrap="nowrap"><code>--index-in-memory</code></td>
<td nowrap="nowrap"></td>
<td>Keep index in memory. Choose save index in memory than in disk.</td></tr>

<tr>
<td id="gor-options--remove-duplicates" nowrap="nowrap"><code>--remove-duplicates</code></td>
<td nowrap="nowrap">int</td>
<td>By default this script use unique reads to extend. Choose the number of duplicates (integer) to be saved in memory. A larger number (ex. 2E7) would run faster but exhaust memory in the first few minutes. Choose 0 to disable this process. Note that whether choose or not will not disable the calling of replicate reads. Default: 1E7.</td></tr>

<tr>
<td id="gor-options--flush-step" nowrap="nowrap"><code>--flush-step</code></td>
<td nowrap="nowrap">int</td>
<td>Flush step (INTEGER OR INF) for presenting progress. For running in the background, you could set this to inf, which would disable this. Default: 54321</td></tr>

<tr>
<td id="gor-options--random-seed" nowrap="nowrap"><code>--random-seed</code></td>
<td nowrap="nowrap">int</td>
<td>Default: 12345</td></tr>

<tr>
<td id="gor-options--verbose" nowrap="nowrap"><code>--verbose</code></td>
<td nowrap="nowrap"></td>
<td>Verbose output. Choose to enable verbose running log_handler.</td></tr>

<tr>
<td id="gor-options-v" nowrap="nowrap"><code>-v</code></td>
<td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>

<tr>
<td id="gor-options-h" nowrap="nowrap"><code>-h</code></td>
<td nowrap="nowrap"></td>
<td>print brief introduction for frequently-used options.</td></tr>

<tr>
<td id="gor-options--help" nowrap="nowrap"><code>--help</code></td>
<td nowrap="nowrap"></td>
<td>print verbose introduction for all options.</td></tr>
</tbody>
</table>

### get_organelle_from_assembly.py

The basic recipe of assembling an organelle genome (e.g. chloroplast genome) from assembly graph is:

    get_organelle_from_assembly.py -g assembly_graph.gfa -o plastome_output -F embplant_pt 

**Tips**: You may add `--min-depth KMER_DPETH_THRESHOLD` to throw away most shallow coverage contigs for a quick run. If it is still taking long time, kill it and restart it with a larger `KMER_DPETH_THRESHOLD`. When the quick run fiinshed, check the coverage of the target genome (the log file will tell you) if it is significantly deviated from the `KMER_DPETH_THRESHOLD`: if the output target genome has much larger, say 5 times larger, than the `KMER_DPETH_THRESHOLD`, the output should be generally free from the influence of the `KMER_DPETH_THRESHOLD`; if the output target genome has similar depth to the `KMER_DPETH_THRESHOLD` or there was no target genome found, try to reduce the `KMER_DPETH_THRESHOLD`.

A **brief** introduction of frequently-used arguments can be found by:

    get_organelle_from_assembly.py -h
    
<table>
<tbody>
<tr>
<td id="goa-b-options-F" nowrap="nowrap"><code>-F</code></td>
<td nowrap="nowrap">str</td>
<td>Target organelle genome type(s): embplant_pt/other_pt/embplant_mt/embplant_nr/animal_mt/fungus_mt/fungus_nr/anonym/embplant_pt,embplant_mt/other_pt,embplant_mt,fungus_mt</td></tr>

<tr>
<td id="goa-b-options-g" nowrap="nowrap"><code>-g</code></td>
<td nowrap="nowrap"></td>
<td>Input assembly graph (fastg/gfa) file.</td></tr>

<tr>
<td id="goa-b-options-o" nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory.</td></tr>

<tr>
<td id="goa-b-options--min-depth" nowrap="nowrap"><code>--min-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Minimum depth threshold of contigs. Default: 0..</td></tr>

<tr>
<td id="goa-b-options--max-depth" nowrap="nowrap"><code>--max-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Maximum depth threshold of contigs. Default: inf.</td></tr>

<tr>
<td id="goa-b-options--no-slim" nowrap="nowrap"><code>--no-slim</code></td>
<td nowrap="nowrap"></td>
<td>Disable the slimming process and directly disentangle the assembly graph.</td></tr>

<tr>
<td id="goa-b-options-t" nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use. Default: 1.</td></tr>

<tr>
<td id="goa-b-options--continue" nowrap="nowrap"><code>--continue</code></td>
<td nowrap="nowrap"></td>
<td>Resume a previous run. Default: False.</td></tr>
</tbody>
</table>
    
A **detailed** introduction of all arguments can be found by:

    get_organelle_from_assembly.py --help

<table>
<tbody>    
<tr>
<td id="goa-options-F" nowrap="nowrap"><code>-F</code></td>
<td nowrap="nowrap">str</td>
<td>This flag should be followed with embplant_pt (embryophyta plant plastome), 
other_pt (non-embryophyta plant plastome), embplant_mt (plant mitochondrion), 
embplant_nr (plant nuclear ribosomal RNA), animal_mt (animal mitochondrion), 
fungus_mt (fungus mitochondrion), fungus_nr (fungus nuclear ribosomal RNA), 
or embplant_mt,other_pt,fungus_mt (the combination of any of above organelle genomes split by comma(s), 
which might be computationally more intensive than separate runs), 
or anonym (uncertain organelle genome type). 
The anonym should be used with customized seed and label databases ('-s' and '--genes'). </td></tr>

<tr>
<td id="goa-options-g" nowrap="nowrap"><code>-g</code></td>
<td nowrap="nowrap"></td>
<td>Input assembly graph (fastg/gfa) file. The format will be recognized by the file name suffix.</td></tr>

<tr>
<td id="goa-options-o" nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory. Overwriting files if directory exists.</td></tr>

<tr>
<td id="goa-options--min-depth" nowrap="nowrap"><code>--min-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Input a float or integer number. Filter graph file by a minimum depth. Default: 0..'</td></tr>

<tr>
<td id="goa-options--max-depth" nowrap="nowrap"><code>--max-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Input a float or integer number. filter graph file by a maximum depth. Default: inf.'</td></tr>

<tr>
<td id="goa-options--config-dir" nowrap="nowrap"><code>--config-dir</code></td>
<td nowrap="nowrap">str</td>
<td>The directory where the configuration file and default databases were placed. 
The default value also can be changed by adding 'export GETORG_PATH=your_favor' to the shell script (e.g. ~/.bash_profile or ~/.bashrc) 
<br>Default: ~/.GetOrganelle</td></tr>

<tr>
<tr>
<td id="goa-options--genes" nowrap="nowrap"><code>--genes</code></td>
<td nowrap="nowrap">str</td>
<td>Followed with a customized database (a fasta file or the base name of a blast database) containing
or made of ONE set of protein coding genes and ribosomal RNAs extracted from ONE reference genome that you want to assemble. 
Should be a list of databases split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
This is optional for any organelle mentioned in '-F' but required for 'anonym'. 
By default, default database(s) in LBL_DB_PATH would be used contingent on the organelle types chosen (-F).
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>

<tr>
<td id="goa-options--ex-genes" nowrap="nowrap"><code>--ex-genes</code></td>
<td nowrap="nowrap">str</td>
<td>This is optional and Not suggested, since non-target contigs could contribute information 
for better downstream coverage-based clustering. Followed with a customized database 
(a fasta file or the base name of a blast database) containing or made of protein coding genes and 
ribosomal RNAs extracted from reference genome(s) that you want to exclude. Could be a list of databases split by comma(s) 
but NOT required to have the same list length to organelle_type (followed by '-F'). 
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>

<tr>
<td id="goa-options--no-slim" nowrap="nowrap"><code>--no-slim</code></td>
<td nowrap="nowrap"></td>
<td>Disable slimming process and directly disentangle the original assembly graph. Default: False</td></tr>

<tr>
<td id="goa-options--slim-options" nowrap="nowrap"><code>--slim-options</code></td>
<td nowrap="nowrap">str</td>
<td>Other options for calling slim_graph.py</td></tr>

<tr>
<td id="goa-options--max-slim-extending-len" nowrap="nowrap"><code>--max-slim-extending-len</code></td>
<td nowrap="nowrap">float</td>
<td>This is used to limit the extending length, below which a "non-hit contig" is allowed to be distant from 
a "hit contig" to be kept. See more under slim_graph.py:--max-slim-extending-len. 
Default: 
<br>15000 (-F embplant_pt), 
<br>50000 (-F embplant_mt/fungus_mt/other_pt), 
<br>12500 (-F embplant_nr/fungus_nr/animal_mt),
<br>maximum_of_type1_type2 (-F type1,type2), 
<br>inf (-F anonym)
</td></tr>

<tr>
<td id="goa-options--spades-out-dir" nowrap="nowrap"><code>--spades-out-dir</code></td>
<td nowrap="nowrap">str</td>
<td>Input spades output directory with 'scaffolds.fasta' and 'scaffolds.paths',</td></tr>

<tr>
<td id="goa-options--depth-factor" nowrap="nowrap"><code>--depth-factor</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for differentiate genome type of contigs. The genome type of contigs are determined by blast. Default: 10.0</td></tr>

<tr>
<td id="goa-options--type-f" nowrap="nowrap"><code>--type-f</code></td>
<td nowrap="nowrap">float</td>
<td>Type factor for identifying contig type tag when multiple tags exist in one contig. Default:3.</td></tr>

<tr>
<td id="goa-options--contamination-depth" nowrap="nowrap"><code>--contamination-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming contamination in parallel contigs. Default: 3.</td></tr>

<tr>
<td id="goa-options--contamination-similarity" nowrap="nowrap"><code>--contamination-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming contaminating contigs. Default: 0.9</td></tr>

<tr>
<td id="goa-options--no-degenerate" nowrap="nowrap"><code>--no-degenerate</code></td>
<td nowrap="nowrap"></td>
<td>Disable making consensus from parallel contig based on nucleotide degenerate table.</td></tr>

<tr>
<td id="goa-options--degenerate-depth" nowrap="nowrap"><code>--degenerate-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming parallel contigs. Default: 1.5</td></tr>

<tr>
<td id="goa-options--degenerate-similarity" nowrap="nowrap"><code>--degenerate-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming parallel contigs. Default: 0.98</td></tr>

<tr>
<td id="goa-options--disentangle-time-limit" nowrap="nowrap"><code>--disentangle-time-limit</code></td>
<td nowrap="nowrap">int</td>
<td>Time limit (second) for each try of disentangling a graph file as a circular genome. Disentangling a graph as contigs is not limited. Default: 3600</td></tr>

<tr>
<td id="goa-options--expected-max-size" nowrap="nowrap"><code>--expected-max-size</code></td>
<td nowrap="nowrap">str</td>
<td>Expected maximum target genome size(s) for disentangling. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, with the same list length to organelle_type 
(followed by '-F').
Default: 
<br>250000 (-F embplant_pt/fungus_mt), 
<br>25000 (-F embplant_nr/animal_mt/fungus_nr), 
<br>1000000 (-F embplant_mt/other_pt),
<br>1000000,1000000,250000 (-F other_pt,embplant_mt,fungus_mt)
</td></tr>

<tr>
<td id="goa-options--expected-min-size" nowrap="nowrap"><code>--expected-min-size</code></td>
<td nowrap="nowrap">str</td>
<td>Expected minimum target genome size(s) for disentangling. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
Default: 10000 for all</td></tr>

<tr>
<td id="goa-options--reverse-lsc" nowrap="nowrap"><code>--reverse-lsc</code></td>
<td nowrap="nowrap"></td>
<td>For '-F embplant_pt' with complete circular result, by default, the direction of the starting contig (usually the LSC contig) is determined as the direction with less ORFs. Choose this option to reverse the direction of the starting contig when result is circular. Actually, both directions are biologically equivalent to each other. The reordering of the direction is only for easier downstream analysis.</td></tr>

<tr>
<td id="goa-options--max-paths-num" nowrap="nowrap"><code>--max-paths-num</code></td>
<td nowrap="nowrap">int</td>
<td>Repeats would dramatically increase the number of potential isomers (paths). This option was used to export a certain amount of paths out of all possible paths per assembly graph. Default: 1000</td></tr>

<tr>
<td id="goa-options--keep-all-polymorphic" nowrap="nowrap"><code>--keep-all-polymorphic</code></td>
<td nowrap="nowrap"></td>
<td>By default, this script would pick the contig with highest coverage among all parallel (polymorphic) contigs when degenerating was not applicable. Choose this flag to export all combinations.</td></tr>

<tr>
<td id="goa-options--min-sigma" nowrap="nowrap"><code>--min-sigma</code></td>
<td nowrap="nowrap">float</td>
<td>Minimum deviation factor for excluding non-target contigs. Default:0.1</td></tr>

<tr>
<td id="goa-options--max-multiplicity" nowrap="nowrap"><code>--max-multiplicity</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum multiplicity of contigs for disentangling genome paths. Should be 1~12. Default:8</td></tr>

<tr>
<td id="goa-options-t" nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use.</td></tr>

<tr>
<td id="goa-options--prefix" nowrap="nowrap"><code>--prefix</code></td>
<td nowrap="nowrap">str</td>
<td>Add extra prefix to resulting files under the output directory.</td></tr>

<tr>
<td id="goa-options--which-blast" nowrap="nowrap"><code>--which-blast</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to BLAST binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/ncbi-blast" first, then $PATH</td></tr>

<tr>
<td id="goa-options--which-bandage" nowrap="nowrap"><code>--which-bandage</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to bandage binary file if not added to the path. Default: try $PATH</td></tr>

<tr>
<td id="goa-options--keep-temp" nowrap="nowrap"><code>--keep-temp</code></td>
<td nowrap="nowrap"></td>
<td>Choose to keep the running temp/index files.</td></tr>

<tr>
<td id="goa-options--continue" nowrap="nowrap"><code>--continue</code></td>
<td nowrap="nowrap"></td>
<td>Several check points based on files produced, rather than on the log file, so keep in mind that this script will not detect the difference between this input parameters and the previous ones.</td></tr>

<tr>
<td id="goa-options--overwrite" nowrap="nowrap"><code>--overwrite</code></td>
<td nowrap="nowrap"></td>
<td>Overwrite previous file if existed. </td></tr>

<tr>
<td id="goa-options--random-seed" nowrap="nowrap"><code>--random-seed</code></td>
<td nowrap="nowrap">int</td>
<td>Default: 12345</td></tr>

<tr>
<td id="goa-options-v" nowrap="nowrap"><code>-v</code></td>
<td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>

<tr>
<td id="goa-options--verbose" nowrap="nowrap"><code>--verbose</code></td>
<td nowrap="nowrap"></td>
<td>Verbose output. Choose to enable verbose running log_handler.</td></tr>

<tr>
<td id="goa-options-h" nowrap="nowrap"><code>-h</code></td>
<td nowrap="nowrap"></td>
<td>print brief introduction for frequently-used options.</td></tr>

<tr>
<td id="goa-options--help" nowrap="nowrap"><code>--help</code></td>
<td nowrap="nowrap"></td>
<td>print verbose introduction for all options.</td></tr>
</tbody>
</table>


## Utilities (Typing unfinished)

### slim_graph.py

`slim_graph.py` can be super useful for choosing target graph components from assembly graph file (fastg/gfa), 
and provide useful information for downstream analysis. 

It conducts the blast and use the **hit table**, **contig connection information** and other requirements
(e.g. **contig depth**, **extending length** starting from the hit region) to keep target graph components, 
and store the hit table as Bandage loadable tab file (ends with csv though). 
It can also deal with plain fasta format assemblies without contig connection information, serving like a wrapper for 
filtering in/out blast hit contigs.

Like all scripts in GetOrganelle, the introduction of `slim_graph.py` arguments can be found by:

    slim_graph.py -h
    
<table>
<tbody>
<tr><td nowrap="nowrap"><code>-o</code></td><td nowrap="nowrap">str</td>
<td>Output file</td></tr>

<tr><td nowrap="nowrap"><code>assemblies</code></td><td nowrap="nowrap">str</td>
<td>Input assembly (graph) files (.fasta or .gfa or .fastg). Please split the files by spaces.</td></tr>

<tr><td nowrap="nowrap"><code>-F</code></td><td nowrap="nowrap">str</td>
<td>followed with mode embplant_pt, other_pt, embplant_mt, embplant_nr, animal_mt, fungus_mt, fungus_nr (which means embryophyta plastome, non-embryophyta plastome, plant mitochondrion, plant nuclear ribosomal RNA, animal mitochondrion, fungus mitochondrion, fungus nuclear ribosomal RNA separately), or a combination of above split by comma(s) (corresponds to certain arguments as following listed). <br> ------------------------------------------------------ embplant_pt&nbsp;&nbsp;" --include-priority " + os.path.join(LBL_DB_PATH, "embplant_pt.fasta</td></tr>

<tr><td nowrap="nowrap"><code>-E</code></td><td nowrap="nowrap"></td>
<td>followed with mode embplant_pt, other_pt, embplant_mt, embplant_nr, animal_mt, fungus_mt,fungus_nr (which means embryophyta plastome, non-embryophyta plastome, plant mitochondrion, plant nuclear ribosomal RNA, animal mitochondrion, fungus mitochondrion, fungus nuclear ribosomal RNA separately), or a combination of above split by comma(s) (be similar to -F and corresponds to certain arguments as following listed). <br> ------------------------------------------------------ embplant_pt&nbsp;&nbsp;" --exclude " + os.path.join(LBL_DB_PATH, "embplant_pt.fasta</td></tr>

<tr><td nowrap="nowrap"><code>--no-hits</code></td><td nowrap="nowrap"></td>
<td>Provide treatment for non-hitting contigs.<br> ------------------------------------------------------ ex_no_con&nbsp;&nbsp;keep those connect with hitting-include contigs. (Default)<br> ------------------------------------------------------ ex_no_hit&nbsp;&nbsp;exclude all.<br> ------------------------------------------------------ keep_all&nbsp;&nbsp;keep all<br> ------------------------------------------------------ </td></tr>

<tr><td nowrap="nowrap"><code>--max-slim-extending-len</code></td><td nowrap="nowrap">float</td>
<td>This is used to limit the extending length, below which a "non-hit contig" is allowed to be distant from a "hit contig" to be kept. This distance is measured by the shortest distance connecting those two contigs, weighted by the depth of the "hit contig". This is used only when "--no-hits ex_no_con" was chosen. Should be a single INTEGER number or inf (meaning infinite). It is supposed to be half of the maximum expected genome size to be safe, but could be much smaller if the LabelDatabse is closely related. Default: " +str(MAX_SLIM_EXTENDING_LENS["embplant_pt"]) + " (-F embplant_pt), " +str(MAX_SLIM_EXTENDING_LENS["embplant_mt"]) + " (-F embplant_mt/fungus_mt/other_pt), " +str(MAX_SLIM_EXTENDING_LENS["embplant_nr"]) + " (-F embplant_nr/fungus_nr/animal_mt), maximum_of_type1_type2 (-F type1,type2), MAX_SLIM_EXTENDING_LENS["anonym"] (cases without using -F)</td></tr>

<tr><td nowrap="nowrap"><code>--significant</code></td><td nowrap="nowrap">float</td>
<td>Within a contig, if the query-score of hitting A is more than given times (Default: 3.0) of the query-score of hitting B, this contig would be treated as only A related, rather than both.</td></tr>

<tr><td nowrap="nowrap"><code>--depth-cutoff</code></td><td nowrap="nowrap">float</td>
<td>After detection for target coverage, those beyond certain times (depth cutoff) of the detected coverage would be excluded. Default: 10000.0</td></tr>

<tr><td nowrap="nowrap"><code>--min-depth</code></td><td nowrap="nowrap">float</td>
<td>Input a float or integer number. Filter fastg file by a minimum depth. Default: 0..</td></tr>

<tr><td nowrap="nowrap"><code>--max-depth</code></td><td nowrap="nowrap">float</td>
<td>Input a float or integer number. filter fastg file by a maximum depth. Default: inf.</td></tr>

<tr><td nowrap="nowrap"><code>--merge</code></td><td nowrap="nowrap"></td>
<td>Merge all possible contigs. </td></tr>

<tr><td nowrap="nowrap"><code>--include</code></td><td nowrap="nowrap"></td>
<td>followed by Blastn database(s)</td></tr>

<tr><td nowrap="nowrap"><code>--include-priority</code></td><td nowrap="nowrap"></td>
<td>followed by Blastn database(s).</td></tr>

<tr><td nowrap="nowrap"><code>--exclude</code></td><td nowrap="nowrap"></td>
<td>followed by Blastn database(s).</td></tr>

<tr><td nowrap="nowrap"><code>--exclude-priority</code></td><td nowrap="nowrap"></td>
<td>followed by Blastn database(s)</td></tr>

<tr><td nowrap="nowrap"><code>--no-hits-labeled-tab</code></td><td nowrap="nowrap"></td>
<td>Choose to disable producing tab file</td></tr>

<tr><td nowrap="nowrap"><code>--keep-temp</code></td><td nowrap="nowrap"></td>
<td>Choose to disable deleting temp files produced by blast and this script</td></tr>

<tr><td nowrap="nowrap"><code>-o</code></td><td nowrap="nowrap">str</td>
<td>By default the output would be along with the input fastg file. But you could assign a new directory with this option.</td></tr>

<tr><td nowrap="nowrap"><code>-e</code></td><td nowrap="nowrap">float</td>
<td>blastn evalue threshold. Default: 1e-25</td></tr>

<tr><td nowrap="nowrap"><code>--prefix</code></td><td nowrap="nowrap">str</td>
<td>Add prefix to the output basename. Conflict with "--out-base".</td></tr>

<tr><td nowrap="nowrap"><code>--out-base</code></td><td nowrap="nowrap"></td>
<td>By default the output basename would be modified based on the input fastg file. But you could assign a new basename with this option. Conflict with "--prefix". Conflict with multiple input files!</td></tr>

<tr><td nowrap="nowrap"><code>--log</code></td><td nowrap="nowrap"></td>
<td>Generate log file.</td></tr>

<tr><td nowrap="nowrap"><code>--wrapper</code></td><td nowrap="nowrap"></td>
<td>Wrapper mode logging when called by get_organelle*.py. Default: False</td></tr>

<tr><td nowrap="nowrap"><code>--verbose</code></td><td nowrap="nowrap"></td>
<td>For debug usage.</td></tr>

<tr><td nowrap="nowrap"><code>--continue</code></td><td nowrap="nowrap"></td>
<td>Specified for calling from get_organelle_from_reads.py</td></tr>

<tr><td nowrap="nowrap"><code>--no-overwrite</code></td><td nowrap="nowrap"></td>
<td>Overwrite existing output result.</td></tr>

<tr><td nowrap="nowrap"><code>--which-blast</code></td><td nowrap="nowrap">str</td>
<td>Assign the path to BLAST binary files if not added to the path. Default: try "" + os.path.realpath("GetOrganelleDep</td></tr>

<tr><td nowrap="nowrap"><code>--config-dir</code></td><td nowrap="nowrap">str</td>
<td>The directory where the default databases were placed. The default value also can be changed by adding 'export GETORG_PATH=your_favor' to the shell script (e.g. ~/.bash_profile or ~/.bashrc) Default: " + GO_PATH</td></tr>

<tr><td nowrap="nowrap"><code>-t</code></td><td nowrap="nowrap">int</td>
<td>Threads for blastn.</td></tr>

<tr><td nowrap="nowrap"><code>-v</code></td><td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>
</tbody>
</table>

### summary_get_organelle_output.py

`summary_get_organelle_output.py` can be used to summarize `get_organelle_from_reads.py` output results into a CSV-formatted table. 

<table>
<tbody>
<tr><td nowrap="nowrap"><code>sample_folders</code></td><td nowrap="nowrap">str</td><td>Input a list of folders generated by get_organelle_from_reads.py.Please split the files by spaces.</td></tr>
<tr><td nowrap="nowrap"><code>-o</code></td><td nowrap="nowrap">str</td><td>Output csv file.</td></tr>
<tr><td nowrap="nowrap"><code>--verbose</code></td><td nowrap="nowrap"></td><td>Verbose style.</td></tr>
<tr><td nowrap="nowrap"><code>-v</code></td><td nowrap="nowrap"></td><td>print the current version of GetOrganelle</td></tr>
</tbody>
</table>


