

- **Main scripts**
  * [get_organelle_from_reads.py](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#get_organelle_from_readspy)
  * [get_organelle_from_assembly.py](https://github.com/Kinggerm/GetOrganelle/wiki/Usage#get_organelle_from_assemblypy)
- **Utilities**
  * [Utilities/slim_graph.py]()


## get_organelle_from_reads.py

The minimal recipe of assembling an organelle genome (e.g. chloroplast genome) from reads is:

    get_organelle_from_reads.py -1 forward.fq -2 reverse.fq -o plastome_output -R 15 -k 21,45,65,85,105 -F embplant_pt 

A **brief** introduction of frequently-used arguments can be found by:

    get_organelle_from_reads.py -h

<table>
<tbody>
<tr>
<td nowrap="nowrap"><code>-1</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with forward paired-end reads (*.fq/.gz/.tar.gz).</td></tr>
<tr>
<td nowrap="nowrap"><code>-2</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with reverse paired-end reads (*.fq/.gz/.tar.gz).</td></tr>
<tr>
<td nowrap="nowrap"><code>-u</code></td>
<td nowrap="nowrap">str</td>
<td>Input file(s) with unpaired (single-end) reads. </td></tr>
<tr>
<td nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory.</td></tr>
<tr>
<td nowrap="nowrap"><code>-s</code></td>
<td nowrap="nowrap">str</td>
<td>Input fasta format file as initial seed. SEQ_DB_PATH/*.fasta</td></tr>
<tr>
<td nowrap="nowrap"><code>-w</code></td>
<td nowrap="nowrap">int/float</td>
<td>Word size (W) for extension. Default: auto-estimated</td></tr>
<tr>
<td nowrap="nowrap"><code>-R</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum extension rounds (suggested: >=2). Default: 15 (embplant_pt)</td></tr>
<tr>
<td nowrap="nowrap"><code>-F</code></td>
<td nowrap="nowrap">str</td>
<td>Target organelle genome type(s): <br>embplant_pt<br>other_pt<br>embplant_mt<br>embplant_nr<br>animal_mt<br>fungus_mt<br>fungus_nr<br>anonym<br>embplant_pt,embplant_mt<br>other_pt,embplant_mt,fngus_mt</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-reads</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum number of reads to be used per file. Default: <br>1.5E7 (-F embplant_pt/embplant_nr/fungus_mt/fungus_nr); <br>7.5E7 (-F embplant_mt/other_pt/anonym); <br>3E8 (-F animal_mt)</td></tr>
<tr>
<td nowrap="nowrap"><code>--fast</code></td>
<td nowrap="nowrap"></td>
<td>="-R 10 -t 4 -J 5 -M 7 --max-n-words 3E7 --larger-auto-ws --disentangle-time-limit 360"</td></tr>
<tr>
<td nowrap="nowrap"><code>-k</code></td>
<td nowrap="nowrap">int[,int]</td>
<td>SPAdes kmer settings. Default: 21,55,85,115</td></tr>
<tr>
<td nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use. Default: 1</td></tr>
<tr>
<td nowrap="nowrap"><code>-P</code></td>
<td nowrap="nowrap">int</td>
<td>Pre-grouping value. Default: int(2E5)</td></tr>
<tr>
<td nowrap="nowrap"><code>-v</code></td>
<td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>
<tr>
<td nowrap="nowrap"><code>-h</code></td>
<td nowrap="nowrap"></td>
<td>print brief introduction for frequently-used options.</td></tr>
<tr>
<td nowrap="nowrap"><code>--help</code></td>
<td nowrap="nowrap"></td>
<td>print verbose introduction for all options.</td></tr>
</tbody>
</table>

A **detailed** introduction of all arguments can be found by:

    get_organelle_from_reads.py --help

<table>
<tbody>
<tr>
<td nowrap="nowrap"><code>-1</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with forward paired-end reads (format: fastq/fastq.gz/fastq.tar.gz).</td></tr>
<tr>
<td nowrap="nowrap"><code>-2</code></td>
<td nowrap="nowrap">str</td>
<td>Input file with reverse paired-end reads (format: fastq/fastq.gz/fastq.tar.gz).</td></tr>
<tr>
<td nowrap="nowrap"><code>-u</code></td>
<td nowrap="nowrap">str</td>
<td>Input file(s) with unpaired (single-end) reads (format: fastq/fastq.gz/fastq.tar.gz). 
files could be comma-separated lists such as 'seq1.fq,seq2.fq'.</td></tr>
<tr>
<td nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory. Overwriting files if directory exists.</td></tr>
<tr>
<td nowrap="nowrap"><code>-s</code></td>
<td nowrap="nowrap">str</td>
<td>Seed sequence(s). Input fasta format file as initial seed. A seed sequence in GetOrganelle is only used for identifying initial organelle reads. 
The assembly process is purely de novo. Should be a list of files split by comma(s) on a multi-organelle mode, with the same list length to organelle_type (followed by '-F'). 
Default: SEQ_DB_PATH/*.fasta</td></tr>
<tr>
<td nowrap="nowrap"><code>-a</code></td>
<td nowrap="nowrap">str</td>
<td>Anti-seed(s). Not suggested unless what you really know what you are doing. Input fasta format file as anti-seed, where the extension process stop. Typically serves as excluding plastid reads when extending mitochondrial reads, or the other way around. You should be cautious about using this option, because if the anti-seed includes some word in the target but not in the seed, the result would have gaps. For example, use the embplant_mt and embplant_pt from the same plant-species as seed and anti-seed.</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-reads</code></td>
<td nowrap="nowrap">int</td>
<td>Hard bound for maximum number of reads to be used per file. A input larger than 536870911 will be treated as infinity (INF). Default: 
<br>1.5E7 (-F embplant_pt/embplant_nr/fungus_mt/fungus_nr); 
<br>7.5E7 (-F embplant_mt/other_pt/anonym); 
<br>3E8 (-F animal_mt)</td></tr>
<tr>
<td nowrap="nowrap"><code>--reduce-reads-for-coverage</code></td>
<td nowrap="nowrap">float</td>
<td>Soft bound for maximum number of reads to be used according to target-hitting base coverage. If the estimated target-hitting base coverage is too high and over this VALUE, GetOrganelle automatically reduce the number of reads to generate a final assembly with base coverage close to this VALUE. This design could greatly save computational resources in many situations. A mean base coverage over 500 is extremely sufficient for most cases. This VALUE must be larger than 10. Set this VALUE to inf to disable reducing. Default: 500.</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-ignore-percent</code></td>
<td nowrap="nowrap">float</td>
<td>The maximum percent of bases to be ignore in extension, due to low quality. Default: 0.01</td></tr>
<tr>
<td nowrap="nowrap"><code>--phred-offset</code></td>
<td nowrap="nowrap">int</td>
<td>Phred offset for spades-hammer. Default: GetOrganelle-autodetect</td></tr>
<tr>
<td nowrap="nowrap"><code>--min-quality-score</code></td>
<td nowrap="nowrap">int</td>
<td>Minimum quality score in extension. This value would be automatically decreased to prevent ignoring too much raw data (see --max-ignore-percent).Default: 1 ('"' in Phred+33; 'A' in Phred+64/Solexa+64)</td></tr>
<tr>
<td nowrap="nowrap"><code>--prefix</code></td>
<td nowrap="nowrap">str</td>
<td>Add extra prefix to resulting files under the output directory.</td></tr>
<tr>
<td nowrap="nowrap"><code>--out-per-round</code></td>
<td nowrap="nowrap"></td>
<td>Enable output per round. Choose to save memory but cost more time per round.</td></tr>
<tr>
<td nowrap="nowrap"><code>--zip-files</code></td>
<td nowrap="nowrap"></td>
<td>Choose to compress fq/sam files using gzip.</td></tr>
<tr>
<td nowrap="nowrap"><code>--keep-temp</code></td>
<td nowrap="nowrap"></td>
<td>Choose to keep the running temp/index files.</td></tr>
<tr>
<td nowrap="nowrap"><code>--config-dir</code></td>
<td nowrap="nowrap">str</td>
<td>The directory where the configuration file and default databases were placed. 
The default value also can be changed by adding 'export GETORG_PATH=your_favor' to the shell script (e.g. ~/.bash_profile or ~/.bashrc) 
<br>Default: ~/.GetOrganelle</td></tr>
<tr>
<td nowrap="nowrap"><code>-F</code></td>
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
<td nowrap="nowrap"><code>--fast</code></td>
<td nowrap="nowrap"></td>
<td>="-R 10 -t 4 -J 5 -M 7 --max-n-words 3E7 --larger-auto-ws --disentangle-time-limit 360" This option is suggested for homogeneously and highly covered data (very fine data). You can overwrite the value of a specific option listed above by adding that option along with the "--fast" flag. You could try GetOrganelle with this option for a list of samples and run a second time without this option for the rest with incomplete results. </td></tr>
<tr>
<td nowrap="nowrap"><code>--memory-save</code></td>
<td nowrap="nowrap"></td>
<td>="--out-per-round -P 0 --remove-duplicates 0" You can overwrite the value of a specific option listed above by adding that option along with the "--memory-save" flag. A larger '-R' value is suggested when "--memory-save" is chosen.</td></tr>
<tr>
<td nowrap="nowrap"><code>--memory-unlimited</code></td>
<td nowrap="nowrap"></td>
<td>="-P 1E7 --index-in-memory --remove-duplicates 2E8 --min-quality-score -5 --max-ignore-percent 0" You can overwrite the value of a specific option listed above by adding that option along with the "--memory-unlimited" flag. </td></tr>
<tr>
<td nowrap="nowrap"><code>-w</code></td>
<td nowrap="nowrap">int/float</td>
<td>Word size (W) for pre-grouping (if not assigned by '--pre-w'</td></tr>
<tr>
<td nowrap="nowrap"><code>--pre-w</code></td>
<td nowrap="nowrap">int/float</td>
<td>Word size (W) for pre-grouping. Used to reproduce result when word size is a certain value during pregrouping process and later changed during reads extending process. Similar to word size. Default: the same to word size.</td></tr>
<tr>
<td nowrap="nowrap"><code>-R</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum number of extending rounds (suggested: >=2). Default: 
<br>15 (-F embplant_pt), 
<br>30 (-F embplant_mt/other_pt), 
<br>10 (-F embplant_nr/animal_mt/fungus_mt/fungus_nr), 
<br>inf (-P 0).</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-n-words</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum number of words to be used in total.Default: 
<br>4E8 (-F embplant_pt), 
<br>2E8 (-F embplant_nr/fungus_mt/fungus_nr/animal_mt), 
<br>2E9 (-F embplant_mt/other_pt)</td></tr>
<tr>
<td nowrap="nowrap"><code>-J</code></td>
<td nowrap="nowrap">int</td>
<td>The length of step for checking words in reads during extending process (integer >= 1). 
When you have reads of high quality, the larger the number is, the faster the extension will be, 
the more risk of missing reads in low coverage area. 
Choose 1 to choose the slowest but safest extension strategy. Default: 3</td></tr>
<tr>
<td nowrap="nowrap"><code>-M</code></td>
<td nowrap="nowrap">int</td>
<td>(Beta parameter) The length of step for building words from seeds during extending process (integer >= 1). 
When you have reads of high quality, the larger the number is, the faster the extension will be, 
the more risk of missing reads in low coverage area. 
Another usage of this mesh size is to choose a larger mesh size coupled with a smaller word size, 
which makes smaller word size feasible when memory is limited.Choose 1 to choose the slowest but safest extension strategy. Default: 2</td></tr>
<tr>
<td nowrap="nowrap"><code>--bowtie2-options</code></td>
<td nowrap="nowrap">"str"</td>
<td>Bowtie2 options, such as '--ma 3 --mp 5,2 --very-fast -t'. Default: --very-fast -t.</td></tr>
<tr>
<td nowrap="nowrap"><code>--larger-auto-ws</code></td>
<td nowrap="nowrap"></td>
<td>By using this flag, the empirical function for estimating W would tend to produce a relative larger W, which would speed up the matching in extending, reduce the memory cost in extending, but increase the risk of broken final graph. Suggested when the data is good with high and homogenous coverage.</td></tr>
<tr>
<td nowrap="nowrap"><code>--target-genome-size</code></td>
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
<td nowrap="nowrap"><code>--max-extending-len</code></td>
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
<td nowrap="nowrap"><code>-k</code></td>
<td nowrap="nowrap">int[,int]</td>
<td>SPAdes kmer settings. Use the same format as in SPAdes. illegal kmer values would be automatically discarded by GetOrganelle. Default: 21,55,85,115</td></tr>
<tr>
<td nowrap="nowrap"><code>--spades-options</code></td>
<td nowrap="nowrap">"str"</td>
<td>Other SPAdes options. Use double quotation marks to include all the arguments and parameters.</td></tr>
<tr>
<td nowrap="nowrap"><code>--no-spades</code></td>
<td nowrap="nowrap"></td>
<td>Disable SPAdes.</td></tr>
<tr>
<td nowrap="nowrap"><code>--ignore-k</code></td>
<td nowrap="nowrap">int</td>
<td>A kmer threshold below which, no slimming/disentangling would be executed on the result. Default: 40</td></tr>
<tr>
<td nowrap="nowrap"><code>--genes</code></td>
<td nowrap="nowrap">str</td>
<td>Followed with a customized database (a fasta file or the base name of a blast database) containing
or made of ONE set of protein coding genes and ribosomal RNAs extracted from ONE reference genome that you want to assemble. 
Should be a list of databases split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
This is optional for any organelle mentioned in '-F' but required for 'anonym'. 
By default, default database(s) in LBL_DB_PATH would be used contingent on the organelle types chosen (-F).
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>
<tr>
<td nowrap="nowrap"><code>--ex-genes</code></td>
<td nowrap="nowrap">str</td>
<td>This is optional and Not suggested, since non-target contigs could contribute information 
for better downstream coverage-based clustering. Followed with a customized database 
(a fasta file or the base name of a blast database) containing or made of protein coding genes and 
ribosomal RNAs extracted from reference genome(s) that you want to exclude. Could be a list of databases split by comma(s) 
but NOT required to have the same list length to organelle_type (followed by '-F'). 
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>
<tr>
<td nowrap="nowrap"><code>--disentangle-df</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for differentiate genome type of contigs. The genome type of contigs are determined by blast. Default: 10.0</td></tr>
<tr>
<td nowrap="nowrap"><code>--contamination-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming contamination in parallel contigs. Default: 3.</td></tr>
<tr>
<td nowrap="nowrap"><code>--contamination-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming contaminating contigs. Default: 0.9</td></tr>
<tr>
<td nowrap="nowrap"><code>--no-degenerate</code></td>
<td nowrap="nowrap"></td>
<td>Disable making consensus from parallel contig based on nucleotide degenerate table.</td></tr>
<tr>
<td nowrap="nowrap"><code>--degenerate-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming parallel contigs. Default: 1.5</td></tr>
<tr>
<td nowrap="nowrap"><code>--degenerate-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming parallel contigs. Default: 0.98</td></tr>
<tr>
<td nowrap="nowrap"><code>--disentangle-time-limit</code></td>
<td nowrap="nowrap">int</td>
<td>Time limit (second) for each try of disentangling a graph file as a circular genome. Disentangling a graph as contigs is not limited. Default: 1800</td></tr>
<tr>
<td nowrap="nowrap"><code>--expected-max-size</code></td>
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
<td nowrap="nowrap"><code>--expected-min-size</code></td>
<td nowrap="nowrap">str</td>
<td>Expected minimum target genome size(s) for disentangling. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
Default: 10000 for all</td></tr>
<tr>
<td nowrap="nowrap"><code>--reverse-lsc</code></td>
<td nowrap="nowrap"></td>
<td>For '-F embplant_pt' with complete circular result, by default, the direction of the starting contig (usually the LSC region) is determined as the direction with less ORFs. Choose this option to reverse the direction of the starting contig when result is circular. Actually, both directions are biologically equivalent to each other. The reordering of the direction is only for easier downstream analysis.</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-paths-num</code></td>
<td nowrap="nowrap">int</td>
<td>Repeats would dramatically increase the number of potential isomers (paths). This option was used to export a certain amount of paths out of all possible paths per assembly graph. Default: 1000</td></tr>
<tr>
<td nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use.</td></tr>
<tr>
<td nowrap="nowrap"><code>-P</code></td>
<td nowrap="nowrap">int</td>
<td>The maximum number (integer) of high-covered reads to be pre-grouped before extending process. pre_grouping is suggested when the whole genome coverage is shallow but the organ genome coverage is deep. The default value is 2E5. For personal computer with 8G memory, we suggest no more than 3E5. A larger number (ex. 6E5) would run faster but exhaust memory in the first few minutes. Choose 0 to disable this process.</td></tr>
<tr>
<td nowrap="nowrap"><code>--which-blast</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to BLAST binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/ncbi-blast" first, then $PATH</td></tr>
<tr>
<td nowrap="nowrap"><code>--which-bowtie2</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to Bowtie2 binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/bowtie2" first, then $PATH</td></tr>
<tr>
<td nowrap="nowrap"><code>--which-spades</code></td>
<td nowrap="nowrap"></td>
<td>Assign the path to SPAdes binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/SPAdes" first, then $PATH</td></tr>
<tr>
<td nowrap="nowrap"><code>--which-bandage</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to bandage binary file if not added to the path. Default: try $PATH</td></tr>
<tr>
<td nowrap="nowrap"><code>--continue</code></td>
<td nowrap="nowrap"></td>
<td>Several check points based on files produced, rather than on the log file, so keep in mind that this script will NOT detect the difference between this input parameters and the previous ones.</td></tr>
<tr>
<td nowrap="nowrap"><code>--overwrite</code></td>
<td nowrap="nowrap"></td>
<td>Overwrite previous file if existed. </td></tr>
<tr>
<td nowrap="nowrap"><code>--index-in-memory</code></td>
<td nowrap="nowrap"></td>
<td>Keep index in memory. Choose save index in memory than in disk.</td></tr>
<tr>
<td nowrap="nowrap"><code>--remove-duplicates</code></td>
<td nowrap="nowrap">int</td>
<td>By default this script use unique reads to extend. Choose the number of duplicates (integer) to be saved in memory. A larger number (ex. 2E7) would run faster but exhaust memory in the first few minutes. Choose 0 to disable this process. Note that whether choose or not will not disable the calling of replicate reads. Default: 1E7.</td></tr>
<tr>
<td nowrap="nowrap"><code>--flush-step</code></td>
<td nowrap="nowrap">int</td>
<td>Flush step (INTEGER OR INF) for presenting progress. For running in the background, you could set this to inf, which would disable this. Default: 54321</td></tr>
<tr>
<td nowrap="nowrap"><code>--random-seed</code></td>
<td nowrap="nowrap">int</td>
<td>Default: 12345</td></tr>
<tr>
<td nowrap="nowrap"><code>--verbose</code></td>
<td nowrap="nowrap"></td>
<td>Verbose output. Choose to enable verbose running log_handler.</td></tr>
<tr>
<td nowrap="nowrap"><code>-v</code></td>
<td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>
<tr>
<td nowrap="nowrap"><code>-h</code></td>
<td nowrap="nowrap"></td>
<td>print brief introduction for frequently-used options.</td></tr>
<tr>
<td nowrap="nowrap"><code>--help</code></td>
<td nowrap="nowrap"></td>
<td>print verbose introduction for all options.</td></tr>
</tbody>
</table>

## get_organelle_from_assembly.py

The basic recipe of assembling an organelle genome (e.g. chloroplast genome) from assembly graph is:

    get_organelle_from_assembly.py -g assembly_graph.gfa -o plastome_output -F embplant_pt 

A **brief** introduction of frequently-used arguments can be found by:

    get_organelle_from_assembly.py -h
    
<table>
<tbody>
<tr>
<td nowrap="nowrap"><code>-F</code></td>
<td nowrap="nowrap">str</td>
<td>Target organelle genome type(s): embplant_pt/other_pt/embplant_mt/embplant_nr/animal_mt/fungus_mt/fungus_nr/anonym/embplant_pt,embplant_mt/other_pt,embplant_mt,fungus_mt</td></tr>
<tr>
<td nowrap="nowrap"><code>-g</code></td>
<td nowrap="nowrap"></td>
<td>Input assembly graph (fastg/gfa) file.</td></tr>
<tr>
<td nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory.</td></tr>
<tr>
<td nowrap="nowrap"><code>--min-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Minimum depth threshold of contigs. Default: 0..</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Maximum depth threshold of contigs. Default: inf.</td></tr>
<tr>
<td nowrap="nowrap"><code>--no-slim</code></td>
<td nowrap="nowrap"></td>
<td>Disable the slimming process and directly disentangle the assembly graph.</td></tr>
<tr>
<td nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use. Default: 1.</td></tr>
<tr>
<td nowrap="nowrap"><code>--continue</code></td>
<td nowrap="nowrap"></td>
<td>Resume a previous run. Default: False.</td></tr>
</tbody>
</table>
    
A **detailed** introduction of all arguments can be found by:

    get_organelle_from_assembly.py --help

<table>
<tbody>    
<tr>
<td nowrap="nowrap"><code>-F</code></td>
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
<td nowrap="nowrap"><code>-g</code></td>
<td nowrap="nowrap"></td>
<td>Input assembly graph (fastg/gfa) file. The format will be recognized by the file name suffix.</td></tr>
<tr>
<td nowrap="nowrap"><code>-o</code></td>
<td nowrap="nowrap">str</td>
<td>Output directory. Overwriting files if directory exists.</td></tr>
<tr>
<td nowrap="nowrap"><code>--min-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Input a float or integer number. Filter graph file by a minimum depth. Default: 0..'</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Input a float or integer number. filter graph file by a maximum depth. Default: inf.'</td></tr>
<tr>
<td nowrap="nowrap"><code>--config-dir</code></td>
<td nowrap="nowrap">str</td>
<td>The directory where the configuration file and default databases were placed. 
The default value also can be changed by adding 'export GETORG_PATH=your_favor' to the shell script (e.g. ~/.bash_profile or ~/.bashrc) 
<br>Default: ~/.GetOrganelle</td></tr>
<tr>
<tr>
<td nowrap="nowrap"><code>--genes</code></td>
<td nowrap="nowrap">str</td>
<td>Followed with a customized database (a fasta file or the base name of a blast database) containing
or made of ONE set of protein coding genes and ribosomal RNAs extracted from ONE reference genome that you want to assemble. 
Should be a list of databases split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
This is optional for any organelle mentioned in '-F' but required for 'anonym'. 
By default, default database(s) in LBL_DB_PATH would be used contingent on the organelle types chosen (-F).
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>
<tr>
<td nowrap="nowrap"><code>--ex-genes</code></td>
<td nowrap="nowrap">str</td>
<td>This is optional and Not suggested, since non-target contigs could contribute information 
for better downstream coverage-based clustering. Followed with a customized database 
(a fasta file or the base name of a blast database) containing or made of protein coding genes and 
ribosomal RNAs extracted from reference genome(s) that you want to exclude. Could be a list of databases split by comma(s) 
but NOT required to have the same list length to organelle_type (followed by '-F'). 
The default value will become invalid when '--genes' or '--ex-genes' is used.</td></tr>
<tr>
<td nowrap="nowrap"><code>--no-slim</code></td>
<td nowrap="nowrap"></td>
<td>Disable slimming process and directly disentangle the original assembly graph. Default: False</td></tr>
<tr>
<td nowrap="nowrap"><code>--slim-options</code></td>
<td nowrap="nowrap">str</td>
<td>Other options for calling slim_graph.py</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-slim-extending-len</code></td>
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
<td nowrap="nowrap"><code>--spades-out-dir</code></td>
<td nowrap="nowrap">str</td>
<td>Input spades output directory with 'scaffolds.fasta' and 'scaffolds.paths',</td></tr>
<tr>
<td nowrap="nowrap"><code>--depth-factor</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for differentiate genome type of contigs. The genome type of contigs are determined by blast. Default: 10.0</td></tr>
<tr>
<td nowrap="nowrap"><code>--type-f</code></td>
<td nowrap="nowrap">float</td>
<td>Type factor for identifying contig type tag when multiple tags exist in one contig. Default:3.</td></tr>
<tr>
<td nowrap="nowrap"><code>--contamination-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming contamination in parallel contigs. Default: 3.</td></tr>
<tr>
<td nowrap="nowrap"><code>--contamination-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming contaminating contigs. Default: 0.9</td></tr>
<tr>
<td nowrap="nowrap"><code>--no-degenerate</code></td>
<td nowrap="nowrap"></td>
<td>Disable making consensus from parallel contig based on nucleotide degenerate table.</td></tr>
<tr>
<td nowrap="nowrap"><code>--degenerate-depth</code></td>
<td nowrap="nowrap">float</td>
<td>Depth factor for confirming parallel contigs. Default: 1.5</td></tr>
<tr>
<td nowrap="nowrap"><code>--degenerate-similarity</code></td>
<td nowrap="nowrap">float</td>
<td>Similarity threshold for confirming parallel contigs. Default: 0.98</td></tr>
<tr>
<td nowrap="nowrap"><code>--disentangle-time-limit</code></td>
<td nowrap="nowrap">int</td>
<td>Time limit (second) for each try of disentangling a graph file as a circular genome. Disentangling a graph as contigs is not limited. Default: 3600</td></tr>
<tr>
<td nowrap="nowrap"><code>--expected-max-size</code></td>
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
<td nowrap="nowrap"><code>--expected-min-size</code></td>
<td nowrap="nowrap">str</td>
<td>Expected minimum target genome size(s) for disentangling. 
Should be a list of INTEGER numbers split by comma(s) on a multi-organelle mode, 
with the same list length to organelle_type (followed by '-F'). 
Default: 10000 for all</td></tr>
<tr>
<td nowrap="nowrap"><code>--reverse-lsc</code></td>
<td nowrap="nowrap"></td>
<td>For '-F embplant_pt' with complete circular result, by default, the direction of the starting contig (usually the LSC contig) is determined as the direction with less ORFs. Choose this option to reverse the direction of the starting contig when result is circular. Actually, both directions are biologically equivalent to each other. The reordering of the direction is only for easier downstream analysis.</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-paths-num</code></td>
<td nowrap="nowrap">int</td>
<td>Repeats would dramatically increase the number of potential isomers (paths). This option was used to export a certain amount of paths out of all possible paths per assembly graph. Default: 1000</td></tr>
<tr>
<td nowrap="nowrap"><code>--keep-all-polymorphic</code></td>
<td nowrap="nowrap"></td>
<td>By default, this script would pick the contig with highest coverage among all parallel (polymorphic) contigs when degenerating was not applicable. Choose this flag to export all combinations.</td></tr>
<tr>
<td nowrap="nowrap"><code>--min-sigma</code></td>
<td nowrap="nowrap">float</td>
<td>Minimum deviation factor for excluding non-target contigs. Default:0.1</td></tr>
<tr>
<td nowrap="nowrap"><code>--max-multiplicity</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum multiplicity of contigs for disentangling genome paths. Should be 1~12. Default:8</td></tr>
<tr>
<td nowrap="nowrap"><code>-t</code></td>
<td nowrap="nowrap">int</td>
<td>Maximum threads to use.</td></tr>
<tr>
<td nowrap="nowrap"><code>--prefix</code></td>
<td nowrap="nowrap">str</td>
<td>Add extra prefix to resulting files under the output directory.</td></tr>
<tr>
<td nowrap="nowrap"><code>--which-blast</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to BLAST binary files if not added to the path. Default: try "" + os.path.realpath(GO_DEP_PATH) +/ncbi-blast" first, then $PATH</td></tr>
<tr>
<td nowrap="nowrap"><code>--which-bandage</code></td>
<td nowrap="nowrap">str</td>
<td>Assign the path to bandage binary file if not added to the path. Default: try $PATH</td></tr>
<tr>
<td nowrap="nowrap"><code>--keep-temp</code></td>
<td nowrap="nowrap"></td>
<td>Choose to keep the running temp/index files.</td></tr>
<tr>
<td nowrap="nowrap"><code>--continue</code></td>
<td nowrap="nowrap"></td>
<td>Several check points based on files produced, rather than on the log file, so keep in mind that this script will not detect the difference between this input parameters and the previous ones.</td></tr>
<tr>
<td nowrap="nowrap"><code>--overwrite</code></td>
<td nowrap="nowrap"></td>
<td>Overwrite previous file if existed. </td></tr>
<tr>
<td nowrap="nowrap"><code>--random-seed</code></td>
<td nowrap="nowrap">int</td>
<td>Default: 12345</td></tr>
<tr>
<td nowrap="nowrap"><code>-v</code></td>
<td nowrap="nowrap"></td>
<td>print the current version of GetOrganelle</td></tr>
<tr>
<td nowrap="nowrap"><code>--verbose</code></td>
<td nowrap="nowrap"></td>
<td>Verbose output. Choose to enable verbose running log_handler.</td></tr>
<tr>
<td nowrap="nowrap"><code>-h</code></td>
<td nowrap="nowrap"></td>
<td>print brief introduction for frequently-used options.</td></tr>
<tr>
<td nowrap="nowrap"><code>--help</code></td>
<td nowrap="nowrap"></td>
<td>print verbose introduction for all options.</td></tr>
</tbody>
</table>



