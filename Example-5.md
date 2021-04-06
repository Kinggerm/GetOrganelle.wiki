We will demonstrate the fungus mitogenome assembly using a public real dataset,
[SRR5803928](https://www.ncbi.nlm.nih.gov/sra/SRR5803928). It's a WGS dataset of _Lactarius trivialis_, a common Basidiomycota fungi species.

Let's download 150M bases of reads from Genbank. You have to install sra-tools (https://github.com/ncbi/sra-tools) before you use `fastq-dump`.

    fastq-dump --origfmt --split-files -X 500000 --gzip SRR5803928

Alternatively, you can download a reduced dataset from [GetOrganelleGallery](https://github.com/Kinggerm/GetOrganelleGallery) using `wget`:
    
    wget https://github.com/Kinggerm/GetOrganelleGallery/blob/master/Test/reads/SRR5803928_1.fastq.gz
    wget https://github.com/Kinggerm/GetOrganelleGallery/blob/master/Test/reads/SRR5803928_2.fastq.gz
    # use gitlab if above links fail, e.g. https://gitlab.com/Kinggerm/GetOrganelleGallery/-/raw/master/Test/reads/SRR5201683_1.fq.gz
    
    # then check the integrity of downloaded file using md5sum:
    md5sum SRR5803928*.fastq.gz
    # 34ffbeb14d0b824b98b04929e828d3f9  SRR5803928_1.fastq.gz
    # d9228260fc3516de38284b252a26ead7  SRR5803928_2.fastq.gz
    # Please re-download the reads if md5 values unmatched
    
## Run

Let's conduct the assembly (Memory: ~2.5G; Duration: ~140 sec):

    get_organelle_from_reads.py -1 SRR5803928_1.fastq.gz -2 SRR5803928_2.fastq.gz -F fungus_mt -o SRR5803928-mitogenome

## Output

It should finish with main output files in the output directory `SRR5803928-mitogenome`:

  * <details>
    <summary><b>get_org.log.txt</b> &nbsp;&nbsp;&nbsp;&nbsp; the log file, click to expand</summary>

      > <br>
      > GetOrganelle v1.7.0-beta5     # file names changed according to 1.7.4-pre<br>
      > <br>
      > get_organelle_from_reads.py assembles organelle genomes from genome skimming data.<br>
      > Find updates in https://github.com/Kinggerm/GetOrganelle and see README.md for more information.<br>
      > <br>
      > Python 3.6.10 |Anaconda, Inc.| (default, Mar 25 2020, 23:51:54)  [GCC 7.3.0]<br>
      > PYTHON LIBS: numpy 1.18.1; sympy 1.5.1; scipy 1.4.1; psutil 5.7.0<br>
      > DEPENDENCIES: Bowtie2 2.3.5.1; SPAdes 3.12.0; Blast 2.9.0; Bandage 0.8.1<br>
      > SEED  DB: fungus_mt 0.0.0<br>
      > LABEL DB: fungus_mt 0.0.0<br>
      > WORKING DIR: /home/data1<br>
      > /root/.pyenv/versions/miniconda3-4.3.30/bin/get_organelle_from_reads.py -1 SRR5803928_1.fastq.gz -2 SRR5803928_2.fastq.gz -F fungus_mt -o SRR5803928-mitogenome<br>
      > <br>
      > 2020-06-05 05:02:38,138 - INFO: Pre-reading fastq ...<br>
      > 2020-06-05 05:02:38,138 - INFO: Estimating reads to use ... (to use all reads, set '--reduce-reads-for-coverage inf')<br>
      > 2020-06-05 05:02:38,882 - INFO: Estimating reads to use finished.<br>
      > 2020-06-05 05:02:38,882 - INFO: Unzipping reads file: SRR5803928_1.fastq.gz (41478203 bytes)<br>
      > 2020-06-05 05:02:39,681 - INFO: Unzipping reads file: SRR5803928_2.fastq.gz (42614236 bytes)<br>
      > 2020-06-05 05:02:40,518 - INFO: Counting read qualities ...<br>
      > 2020-06-05 05:02:40,656 - INFO: Identified quality encoding format = Illumina 1.8+<br>
      > 2020-06-05 05:02:40,656 - WARNING: Max quality score 'K'(75:42) in your fastq file exceeds the usual range (33, 74)<br>
      > 2020-06-05 05:02:40,657 - INFO: Trimming bases with qualities (0.00%): 33..33  !<br>
      > 2020-06-05 05:02:40,716 - INFO: Mean error rate = 0.0084<br>
      > 2020-06-05 05:02:40,717 - INFO: Counting read lengths ...<br>
      > 2020-06-05 05:02:41,936 - INFO: Mean = 150.0 bp, maximum = 150 bp.<br>
      > 2020-06-05 05:02:41,937 - INFO: Reads used = 500000+500000<br>
      > 2020-06-05 05:02:41,937 - INFO: Pre-reading fastq finished.<br>
      > <br>
      > 2020-06-05 05:02:41,937 - INFO: Making seed reads ...<br>
      > 2020-06-05 05:02:41,938 - INFO: Seed bowtie2 index existed!<br>
      > 2020-06-05 05:02:41,938 - INFO: Mapping reads to seed bowtie2 index ...<br>
      > 2020-06-05 05:03:01,648 - INFO: Mapping finished.<br>
      > 2020-06-05 05:03:01,648 - INFO: Seed reads made: SRR5803928-mitogenome/seed/fungus_mt.initial.fq (9946358 bytes)<br>
      > 2020-06-05 05:03:01,648 - INFO: Making seed reads finished.<br>
      > <br>
      > 2020-06-05 05:03:01,648 - INFO: Checking seed reads and parameters ...<br>
      > 2020-06-05 05:03:01,649 - INFO: The automatically-estimated parameter(s) do not ensure the best choice(s).<br>
      > 2020-06-05 05:03:01,649 - INFO: If the result graph is not a circular organelle genome, <br>
      > 2020-06-05 05:03:01,649 - INFO:   you could adjust the value(s) of '-w'/'-R' for another new run.<br>
      > 2020-06-05 05:03:03,693 - INFO: Pre-assembling mapped reads ...<br>
      > 2020-06-05 05:03:08,260 - INFO: Pre-assembling mapped reads finished.<br>
      > 2020-06-05 05:03:08,261 - INFO: Estimated fungus_mt-hitting base-coverage = 209.44<br>
      > 2020-06-05 05:03:08,261 - INFO: Estimated word size(s): 92<br>
      > 2020-06-05 05:03:08,261 - INFO: Setting '-w 92'<br>
      > 2020-06-05 05:03:08,262 - INFO: Setting '--max-extending-len inf'<br>
      > 2020-06-05 05:03:08,315 - INFO: Checking seed reads and parameters finished.<br>
      > <br>
      > 2020-06-05 05:03:08,315 - INFO: Making read index ...<br>
      > 2020-06-05 05:03:14,750 - INFO: Mem 0.494 G, 871458 candidates in all 1000000 reads<br>
      > 2020-06-05 05:03:14,752 - INFO: Pre-grouping reads ...<br>
      > 2020-06-05 05:03:14,752 - INFO: Setting '--pre-w 92'<br>
      > 2020-06-05 05:03:14,834 - INFO: Mem 0.456 G, 101017/101017 used/duplicated<br>
      > 2020-06-05 05:03:25,807 - INFO: Mem 2.383 G, 7195 groups made.<br>
      > 2020-06-05 05:03:25,867 - INFO: Making read index finished.<br>
      > <br>
      > 2020-06-05 05:03:25,867 - INFO: Extending ...<br>
      > 2020-06-05 05:03:25,867 - INFO: Adding initial words ...<br>
      > 2020-06-05 05:03:26,691 - INFO: AW 464340<br>
      > 2020-06-05 05:03:33,315 - INFO: Round 1: 871458/871458 AI 48129 AW 849994 Mem 1.565<br>
      > 2020-06-05 05:03:38,938 - INFO: Round 2: 871458/871458 AI 49213 AW 885114 Mem 1.565<br>
      > 2020-06-05 05:03:44,642 - INFO: Round 3: 871458/871458 AI 49219 AW 885334 Mem 1.565<br>
      > 2020-06-05 05:03:50,276 - INFO: Round 4: 871458/871458 AI 49219 AW 885334 Mem 1.565<br>
      > 2020-06-05 05:03:50,276 - INFO: No more reads found and terminated ...<br>
      > 2020-06-05 05:03:51,827 - INFO: Extending finished.<br>
      > <br>
      > 2020-06-05 05:03:51,857 - INFO: Separating extended fastq file ... <br>
      > 2020-06-05 05:03:52,134 - INFO: Setting '-k 21,55,85,115'<br>
      > 2020-06-05 05:03:52,134 - INFO: Assembling using SPAdes ...<br>
      > 2020-06-05 05:03:52,151 - INFO: spades.py -t 1  -1 SRR5803928-mitogenome/extended_1_paired.fq -2 SRR5803928-mitogenome/extended_2_paired.fq --s1 SRR5803928-mitogenome/extended_1_unpaired.fq --s2 SRR5803928-mitogenome/extended_2_unpaired.fq -k 21,55,85,115 -o SRR5803928-mitogenome/extended_spades<br>
      > 2020-06-05 05:04:51,891 - INFO: Insert size = 362.691, deviation = 14.9387, left quantile = 344, right quantile = 382<br>
      > 2020-06-05 05:04:51,891 - INFO: Assembling finished.<br>
      > <br>
      > 2020-06-05 05:04:53,119 - INFO: Slimming SRR5803928-mitogenome/extended_spades/K115/assembly_graph.fastg finished!<br>
      > 2020-06-05 05:04:54,110 - INFO: Slimming SRR5803928-mitogenome/extended_spades/K85/assembly_graph.fastg finished!<br>
      > 2020-06-05 05:04:55,148 - INFO: Slimming SRR5803928-mitogenome/extended_spades/K55/assembly_graph.fastg finished!<br>
      > 2020-06-05 05:04:55,148 - INFO: Slimming assembly graphs finished.<br>
      > <br>
      > 2020-06-05 05:04:55,148 - INFO: Extracting fungus_mt from the assemblies ...<br>
      > 2020-06-05 05:04:55,149 - INFO: Disentangling SRR5803928-mitogenome/extended_spades/K115/assembly_graph.fastg.extend-fungus_mt.fastg as a circular genome ... <br>
      > 2020-06-05 05:04:55,154 - INFO: Average fungus_mt kmer-coverage = 67.3<br>
      > 2020-06-05 05:04:55,154 - INFO: Average fungus_mt base-coverage = 280.3<br>
      > 2020-06-05 05:04:55,154 - INFO: Writing output ...<br>
      > 2020-06-05 05:04:55,173 - INFO: Writing PATH1 of complete fungus_mt to SRR5803928-mitogenome/fungus_mt.K115.complete.graph1.1.path_sequence.fasta<br>
      > 2020-06-05 05:04:55,173 - INFO: Writing GRAPH to SRR5803928-mitogenome/fungus_mt.K115.complete.graph1.selected_graph.gfa<br>
      > 2020-06-05 05:04:55,298 - INFO: Writing GRAPH image to SRR5803928-mitogenome/fungus_mt.K115.complete.graph1.selected_graph.png<br>
      > 2020-06-05 05:04:55,299 - INFO: Result status of fungus_mt: circular genome<br>
      > 2020-06-05 05:04:55,346 - INFO: Please check the produced assembly image or manually visualize SRR5803928-mitogenome/extended_K115.assembly_graph.fastg.extend-fungus_mt.fastg using Bandage to confirm the final result.<br>
      > 2020-06-05 05:04:55,347 - INFO: Writing output finished.<br>
      > 2020-06-05 05:04:55,347 - INFO: Extracting fungus_mt from the assemblies finished.<br>
      > <br>
      > <br>
      > Total cost 137.70 s<br>
      > Thank you!
  </details>

  * **extended_<a href=#, title="resulting from kmer 115, depending on which kmer generated the complete organelle genome">K115</a>.assembly_graph.fastg** &nbsp;&nbsp;&nbsp;&nbsp;
  * **extended_K115.assembly_graph.fastg.<a href=#, title="Indicating that this file keeps all target associated contigs (target-hitting contigs and their connected contigs).&#10;">extend-fungus_mt</a>.fastg** &nbsp;&nbsp;&nbsp;&nbsp;
  * **extended_K115.assembly_graph.fastg.extend-fungus_mt.<a href=#, title="A TAB-formatted file with the extension '.csv' to be in conformity with Bandage, recording the contig label table">csv</a>** &nbsp;&nbsp;&nbsp;&nbsp; 

        EDGE	database	loci	loci_gene_sequential	loci_sequential	details
        34718	fungus_mt	ai4,ai5,ai7,atp6,atp8,atp9,bi2,bi3,bi4,cob,cox1,cox2,cox3,cytb,nad1,nad2,nad3,nad4,nad4L,nad5,nad6,rrnL,rrnS	cox3>>atp9>>nad4>>cox1>>ai7>>ai5>>ai4>>cox1>>atp6>>nad3>>nad2>>rrnS>>nad1>>nad6>>rrnL>>cob>>cytb>>bi4>>bi3>>bi2>>cox2>>atp8>>nad5>>nad4L>>nad4>>34718	cox3>>atp9>>nad4>>cox1>>ai7>>ai5>>ai4>>cox1>>atp6>>nad3>>nad2>>rrnS>>nad1>>nad6>>rrnL>>cob>>cytb>>bi4>>bi3>>bi2>>cox2>>atp8>>nad5>>nad4L>>nad4>>34718	cox3(170-978,fungus_mt)>>atp9(2991-3212,fungus_mt)>>nad4(5057-6508,fungus_mt)>>cox1(7597-8905,fungus_mt)>>ai7(8079-8905,fungus_mt)>>ai5(8228-8905,fungus_mt)>>ai4(8323-8905,fungus_mt)>>cox1(11551-11829,fungus_mt)>>atp6(12338-13108,fungus_mt)>>nad3(17498-17872,fungus_mt)>>nad2(17872-19521,fungus_mt)>>rrnS(20417-22232,fungus_mt)>>nad1(22984-24000,fungus_mt)>>nad6(25463-26074,fungus_mt)>>rrnL(29778-32912,fungus_mt)>>cob(36281-37435,fungus_mt)>>cytb(36551-37411,fungus_mt)>>bi4(36689-37355,fungus_mt)>>bi3(36928-37355,fungus_mt)>>bi2(37066-37355,fungus_mt)>>cox2(38347-39095,fungus_mt)>>atp8(39561-39713,fungus_mt)>>nad5(39970-41964,fungus_mt)>>nad4L(41970-42236,fungus_mt)>>nad4(41985-42236,fungus_mt)>>34718
    note that the loci information is based on blast-hit rather than thorough annotation.

  * **fungus_mt.K115.complete.graph1.1.path_sequence.fasta** &nbsp;&nbsp;&nbsp;&nbsp; assembled genome sequence
         
        >34718+(circular)
        ATTATTTATAAAGAAATTAATAAACAAAAATTAAAAAGGGATAACAATT .. (42,366 bp)
  * **fungus_mt.K115.complete.graph1.selected_graph.gfa** &nbsp;&nbsp;&nbsp;&nbsp; assembly graph

        S	34718	AAAAAAAAAAAAACATATAAAATATTACTTGCTAATTACA .. (42,481 bp, including a 115-bp overlap)
        L	34718	-	34718	-	115M
  * <details><summary><b>fungus_mt.K115.complete.graph1.selected_graph.png</b> &nbsp;&nbsp;&nbsp;&nbsp;</summary>

      This file will be generated when `Bandage` was added to the $PATH (optional). <a href=#, title="Tips for Bandage visualization: &#10;1) The coverage is kmer-coverage not base-coverage. &#10;2) The contig size contains a kmer-length-bp overlap, so the real genome is 115-bp shorter than the contig length in the graph. &#10;3) The concomitant cognominal *.csv file provides not only 'database' but also 'loci' and other information under the 'Node labels - CSV data', which helps manual completion.">Bandage-visualized</a>
      ![](https://github.com/Kinggerm/GetOrganelleGallery/raw/master/Test/results/SRR5803928-mitogenome/fungus_mt.K115.complete.graph1.selected_graph.png)

<details><summary>Besides, you will find lots of temporary files that you can delete them after a successful assembly </summary>

  * seed &nbsp;&nbsp;&nbsp;&nbsp; subfolder of seed reads and parameter estimation temp files
    * fungus_mt.initial.sam &nbsp;&nbsp;&nbsp;&nbsp; mapping alignment
    * fungus_mt.initial.fq &nbsp;&nbsp;&nbsp;&nbsp; seed reads used for read extending
    * fungus_mt.initial.fq.spades &nbsp;&nbsp;&nbsp;&nbsp; used for parameter estimation, draft assembly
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
      * assembly_graph.fastg.extend-fungus_mt.fastg
      * assembly_graph.fastg.extend-fungus_mt.csv
      * (other files)
    * K85
      * assembly_graph.fastg.extend-fungus_mt.fastg
      * assembly_graph.fastg.extend-fungus_mt.csv
      * (other files)
    * K55
      * assembly_graph.fastg.extend-fungus_mt.fastg
      * assembly_graph.fastg.extend-fungus_mt.csv
      * (other files)
    * (other files) &nbsp;&nbsp;&nbsp;&nbsp; K21, input_dataset.yaml, contigs.fasta, scaffolds.fasta, etc.
</details>