Here we will demonstrate the animal mitogenome assembly using a public real dataset,
[SRR5201683](https://www.ncbi.nlm.nih.gov/sra/SRR5201683). It's a WGS dataset of _Myodes glareolus_, a rodent species.

Let's download 50M bases of reads from Genbank. You have to install sra-tools (https://github.com/ncbi/sra-tools) before you use `fastq-dump`.

    fastq-dump --origfmt --split-files -X 250000 --gzip SRR5201683

Alternatively, you can download a reduced dataset from [GetOrganelleGallery](https://github.com/Kinggerm/GetOrganelleGallery) using `wget`:
    
    wget https://github.com/Kinggerm/GetOrganelleGallery/blob/master/Test/reads/SRR5201683_1.fastq.gz
    wget https://github.com/Kinggerm/GetOrganelleGallery/blob/master/Test/reads/SRR5201683_2.fastq.gz
    # use gitlab if above links fail, e.g. https://gitlab.com/Kinggerm/GetOrganelleGallery/-/raw/master/Test/reads/SRR5201683_1.fastq.gz

    # then check the integrity of downloaded file using md5sum:
    md5sum SRR5201683*.fastq.gz
    # 287765e5ef6131f15aaabd2eb227485d  SRR5201683_1.fastq.gz
    # e45bf7f244ce59da9d79b206ca08ff6b  SRR5201683_2.fastq.gz
    # Please re-download the reads if md5 values unmatched

## Run
Then, conduct the assembly (Memory: ~0.3G; Duration: ~70 sec):

    get_organelle_from_reads.py -1 SRR5201683_1.fastq.gz -2 SRR5201683_2.fastq.gz -F animal_mt -o SRR5201683-mitogenome -R 10

## Output

It should finish with main output files in the output directory `SRR5201683-mitogenome`:

  * <details>
    <summary><b>get_org.log.txt</b> &nbsp;&nbsp;&nbsp;&nbsp; the log file, click to expand</summary>

      > <br>
      > GetOrganelle v1.7.0-beta5   # file names changed according to 1.7.4-pre<br>
      > <br>
      > get_organelle_from_reads.py assembles organelle genomes from genome skimming data.<br>
      > Find updates in https://github.com/Kinggerm/GetOrganelle and see README.md for more information.<br>
      > <br>
      > Python 3.6.10 |Anaconda, Inc.| (default, Mar 25 2020, 23:51:54)  [GCC 7.3.0]<br>
      > PYTHON LIBS: numpy 1.18.1; sympy 1.5.1; scipy 1.4.1; psutil 5.7.0<br>
      > DEPENDENCIES: Bowtie2 2.3.5.1; SPAdes 3.12.0; Blast 2.9.0; Bandage 0.8.1<br>
      > SEED  DB: animal_mt 0.0.0<br>
      > LABEL DB: animal_mt 0.0.0<br>
      > WORKING DIR: /home/data1<br>
      > /root/.pyenv/versions/miniconda3-4.3.30/bin/get_organelle_from_reads.py -1 SRR5201683_1.fastq.gz -2 SRR5201683_2.fastq.gz -F animal_mt -o SRR5201683-mitogenome -R 10<br>
      > <br>
      > 2020-06-06 05:50:25,836 - INFO: Pre-reading fastq ...<br>
      > 2020-06-06 05:50:25,836 - INFO: Estimating reads to use ... (to use all reads, set '--reduce-reads-for-coverage inf')<br>
      > 2020-06-06 05:50:26,634 - INFO: Estimating reads to use finished.<br>
      > 2020-06-06 05:50:26,635 - INFO: Unzipping reads file: SRR5201683_1.fastq.gz (21139461 bytes)<br>
      > 2020-06-06 05:50:27,028 - INFO: Unzipping reads file: SRR5201683_2.fastq.gz (22879815 bytes)<br>
      > 2020-06-06 05:50:27,433 - INFO: Counting read qualities ...<br>
      > 2020-06-06 05:50:27,518 - INFO: Identified quality encoding format = Illumina 1.8+<br>
      > 2020-06-06 05:50:27,519 - INFO: Trimming bases with qualities (0.00%): 33..33  !<br>
      > 2020-06-06 05:50:27,572 - INFO: Mean error rate = 0.0253<br>
      > 2020-06-06 05:50:27,574 - INFO: Counting read lengths ...<br>
      > 2020-06-06 05:50:28,057 - INFO: Mean = 98.8 bp, maximum = 99 bp.<br>
      > 2020-06-06 05:50:28,058 - INFO: Reads used = 250000+250000<br>
      > 2020-06-06 05:50:28,058 - INFO: Pre-reading fastq finished.<br>
      > <br>
      > 2020-06-06 05:50:28,058 - INFO: Making seed reads ...<br>
      > 2020-06-06 05:50:28,058 - INFO: Seed bowtie2 index existed!<br>
      > 2020-06-06 05:50:28,058 - INFO: Mapping reads to seed bowtie2 index ...<br>
      > 2020-06-06 05:50:39,885 - INFO: Mapping finished.<br>
      > 2020-06-06 05:50:39,885 - INFO: Seed reads made: SRR5201683-mitogenome/seed/animal_mt.initial.fq (2393450 bytes)<br>
      > 2020-06-06 05:50:39,885 - INFO: Making seed reads finished.<br>
      > <br>
      > 2020-06-06 05:50:39,886 - INFO: Checking seed reads and parameters ...<br>
      > 2020-06-06 05:50:39,886 - INFO: The automatically-estimated parameter(s) do not ensure the best choice(s).<br>
      > 2020-06-06 05:50:39,886 - INFO: If the result graph is not a circular organelle genome, <br>
      > 2020-06-06 05:50:39,886 - INFO:   you could adjust the value(s) of '-w'/'-R' for another new run.<br>
      > 2020-06-06 05:50:42,211 - INFO: Pre-assembling mapped reads ...<br>
      > 2020-06-06 05:50:44,406 - INFO: Pre-assembling mapped reads finished.<br>
      > 2020-06-06 05:50:44,406 - INFO: Estimated animal_mt-hitting base-coverage = 172.60<br>
      > 2020-06-06 05:50:44,406 - INFO: Estimated word size(s): 48<br>
      > 2020-06-06 05:50:44,406 - INFO: Setting '-w 48'<br>
      > 2020-06-06 05:50:44,407 - INFO: Setting '--max-extending-len inf'<br>
      > 2020-06-06 05:50:44,481 - INFO: Checking seed reads and parameters finished.<br>
      > <br>
      > 2020-06-06 05:50:44,481 - INFO: Making read index ...<br>
      > 2020-06-06 05:50:47,942 - INFO: Mem 0.285 G, 435735 candidates in all 500000 reads<br>
      > 2020-06-06 05:50:47,943 - INFO: Pre-grouping reads ...<br>
      > 2020-06-06 05:50:47,943 - INFO: Setting '--pre-w 48'<br>
      > 2020-06-06 05:50:47,972 - INFO: Mem 0.265 G, 8522/8522 used/duplicated<br>
      > 2020-06-06 05:50:48,392 - INFO: Mem 0.266 G, 18 groups made.<br>
      > 2020-06-06 05:50:48,425 - INFO: Making read index finished.<br>
      > <br>
      > 2020-06-06 05:50:48,426 - INFO: Extending ...<br>
      > 2020-06-06 05:50:48,426 - INFO: Adding initial words ...<br>
      > 2020-06-06 05:50:48,570 - INFO: AW 61646<br>
      > 2020-06-06 05:50:50,446 - INFO: Round 1: 435735/435735 AI 23645 AW 295782 Mem 0.158<br>
      > 2020-06-06 05:50:52,138 - INFO: Round 2: 435735/435735 AI 24282 AW 319640 Mem 0.161<br>
      > 2020-06-06 05:50:54,009 - INFO: Round 3: 435735/435735 AI 24633 AW 332724 Mem 0.162<br>
      > 2020-06-06 05:50:55,776 - INFO: Round 4: 435735/435735 AI 25081 AW 347414 Mem 0.164<br>
      > 2020-06-06 05:50:57,793 - INFO: Round 5: 435735/435735 AI 25614 AW 363798 Mem 0.181<br>
      > 2020-06-06 05:50:59,829 - INFO: Round 6: 435735/435735 AI 26098 AW 378706 Mem 0.183<br>
      > 2020-06-06 05:51:01,901 - INFO: Round 7: 435735/435735 AI 26397 AW 389078 Mem 0.184<br>
      > 2020-06-06 05:51:03,939 - INFO: Round 8: 435735/435735 AI 26803 AW 402408 Mem 0.185<br>
      > 2020-06-06 05:51:05,980 - INFO: Round 9: 435735/435735 AI 27173 AW 414670 Mem 0.186<br>
      > 2020-06-06 05:51:08,035 - INFO: Round 10: 435735/435735 AI 27773 AW 433016 Mem 0.188<br>
      > 2020-06-06 05:51:08,035 - INFO: Hit the round limit 10 and terminated ...<br>
      > 2020-06-06 05:51:08,729 - INFO: Extending finished.<br>
      > <br>
      > 2020-06-06 05:51:08,742 - INFO: Separating extended fastq file ... <br>
      > 2020-06-06 05:51:08,941 - INFO: Setting '-k 21,55,85'<br>
      > 2020-06-06 05:51:08,941 - INFO: Assembling using SPAdes ...<br>
      > 2020-06-06 05:51:08,947 - INFO: spades.py -t 1  -1 SRR5201683-mitogenome/extended_1_paired.fq -2 SRR5201683-mitogenome/extended_2_paired.fq --s1 SRR5201683-mitogenome/extended_1_unpaired.fq --s2 SRR5201683-mitogenome/extended_2_unpaired.fq -k 21,55,85 -o SRR5201683-mitogenome/extended_spades<br>
      > 2020-06-06 05:51:31,237 - INFO: Insert size = 246.309, deviation = 82.1998, left quantile = 156, right quantile = 355<br>
      > 2020-06-06 05:51:31,237 - INFO: Assembling finished.<br>
      > <br>
      > 2020-06-06 05:51:32,470 - INFO: Slimming SRR5201683-mitogenome/extended_spades/K85/assembly_graph.fastg finished!<br>
      > 2020-06-06 05:51:33,660 - INFO: Slimming SRR5201683-mitogenome/extended_spades/K55/assembly_graph.fastg finished!<br>
      > 2020-06-06 05:51:33,660 - INFO: Slimming assembly graphs finished.<br>
      > <br>
      > 2020-06-06 05:51:33,661 - INFO: Extracting animal_mt from the assemblies ...<br>
      > 2020-06-06 05:51:33,662 - INFO: Disentangling SRR5201683-mitogenome/extended_spades/K85/assembly_graph.fastg.extend-animal_mt.fastg as a circular genome ... <br>
      > 2020-06-06 05:51:33,668 - INFO: Average animal_mt kmer-coverage = 67.5<br>
      > 2020-06-06 05:51:33,668 - INFO: Average animal_mt base-coverage = 450.6<br>
      > 2020-06-06 05:51:33,668 - INFO: Writing output ...<br>
      > 2020-06-06 05:51:33,676 - INFO: Writing PATH1 of complete animal_mt to SRR5201683-mitogenome/animal_mt.K85.complete.graph1.1.path_sequence.fasta<br>
      > 2020-06-06 05:51:33,676 - INFO: Writing GRAPH to SRR5201683-mitogenome/animal_mt.K85.complete.graph1.selected_graph.gfa<br>
      > 2020-06-06 05:51:33,761 - INFO: Writing GRAPH image to SRR5201683-mitogenome/animal_mt.K85.complete.graph1.selected_graph.png<br>
      > 2020-06-06 05:51:33,762 - INFO: Result status of animal_mt: circular genome<br>
      > 2020-06-06 05:51:33,777 - INFO: Please check the produced assembly image or manually visualize SRR5201683-mitogenome/extended_K85.assembly_graph.fastg.extend-animal_mt.fastg using Bandage to confirm the final result.<br>
      > 2020-06-06 05:51:33,777 - INFO: Writing output finished.<br>
      > 2020-06-06 05:51:33,778 - INFO: Extracting animal_mt from the assemblies finished.<br>
      > <br>
      > <br>
      > Total cost 68.45 s<br>
      > Thank you!
      
      
  </details>

  * **extended_<a href=#, title="resulting from kmer 85, depending on which kmer generated the complete organelle genome">K85</a>.assembly_graph.fastg** &nbsp;&nbsp;&nbsp;&nbsp;
  * **extended_K85.assembly_graph.fastg.<a href=#, title="Indicating that this file keeps all target associated contigs (target-hitting contigs and their connected contigs).&#10;">extend-animal_mt</a>.fastg** &nbsp;&nbsp;&nbsp;&nbsp;
  * **extended_K85.assembly_graph.fastg.extend-animal_mt.<a href=#, title="A TAB-formatted file with the extension '.csv' to be in conformity with Bandage, recording the contig label table">csv</a>** &nbsp;&nbsp;&nbsp;&nbsp; 

        EDGE	database	loci	loci_gene_sequential	loci_sequential	details
        33956	animal_mt	atp6,cox1,cox2,cox3,cytb,nad1,nad4,nad5,rrnL,rrnS	nad1>>rrnL>>rrnS>>cytb>>nad5>>nad4>>cox3>>atp6>>cox2>>cox1>>33956	nad1>>rrnL>>rrnS>>cytb>>nad5>>nad4>>cox3>>atp6>>cox2>>cox1>>33956	nad1(1517-2442,animal_mt)>>rrnL(2547-4118,animal_mt)>>rrnS(4190-5136,animal_mt)>>cytb(6305-7431,animal_mt)>>nad5(8238-9676,animal_mt)>>nad4(10043-11278,animal_mt)>>cox3(12191-12975,animal_mt)>>atp6(12975-13655,animal_mt)>>cox2(13881-14567,animal_mt)>>cox1(14695-16259,animal_mt)>>33956
    note that the loci information is based on blast-hit rather than thorough annotation.
    
  * **animal_mt.K85.complete.graph1.1.path_sequence.fasta** &nbsp;&nbsp;&nbsp;&nbsp; assembled mitogenome sequence
         
        >33956+(circular)
        TGTTTAGCTGTTAACTAAAAATTTATAGGTTTGAGTCCTATCAATCTAG .. (16,353 bp)
  * **animal_mt.K85.complete.graph1.selected_graph.gfa** &nbsp;&nbsp;&nbsp;&nbsp; assembly graph

        S	33956	CGAAGGTGTAGAGAACTGATTCTACTAAGGCTTCTCCCGCCCCCT .. (16,438 bp, including an 85-bp overlap)
        L	33956	-	33956	-	85M

  *  <details><summary><b>animal_mt.K85.complete.graph1.selected_graph.png</b> &nbsp;&nbsp;&nbsp;&nbsp;</summary>

      This file will be generated when `Bandage` was added to the $PATH (optional). <a href=#, title="Tips for Bandage visualization: &#10;1) The coverage is kmer-coverage not base-coverage. &#10;2) The contig size contains a kmer-length-bp overlap, so the real genome is 85-bp shorter than the contig length in the graph. &#10;3) The concomitant cognominal *.csv file provides not only 'database' but also 'loci' and other information under the 'Node labels - CSV data', which helps manual completion.">Bandage-visualized</a> 
      ![](https://github.com/Kinggerm/GetOrganelleGallery/raw/master/Test/results/SRR5201683-mitogenome/animal_mt.K85.complete.graph1.selected_graph.png)

  </details>

<details><summary>Besides, you will find lots of temporary files that you can delete them after a successful assembly:</summary>

  * seed &nbsp;&nbsp;&nbsp;&nbsp; subfolder of seed reads and parameter estimation temp files
    * animal_mt.initial.sam &nbsp;&nbsp;&nbsp;&nbsp; mapping alignment
    * animal_mt.initial.fq &nbsp;&nbsp;&nbsp;&nbsp; seed reads used for read extending
    * animal_mt.initial.fq.spades &nbsp;&nbsp;&nbsp;&nbsp; used for parameter estimation, draft assembly
  * extended_1_paired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - paired forward
  * extended_1_unpaired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - unpaired forward
  * extended_2_paired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - paired reverse
  * extended_2_unpaired.fq &nbsp;&nbsp;&nbsp;&nbsp; target organelle associated reads - unpaired reverse
  * extended_spades &nbsp;&nbsp;&nbsp;&nbsp; subfolder of SPAdes assemblies
    * scaffolds.paths
    * assembly_graph_with_scaffolds.gfa
    * assembly_graph.fastg
    * spades.log**
    * K85
      * assembly_graph.fastg.extend-animal_mt.fastg
      * assembly_graph.fastg.extend-animal_mt.csv
      * (other files)
    * K55
      * assembly_graph.fastg.extend-animal_mt.fastg
      * assembly_graph.fastg.extend-animal_mt.csv
      * (other files)
    * (other files) &nbsp;&nbsp;&nbsp;&nbsp; K21, input_dataset.yaml, contigs.fasta, scaffolds.fasta, etc.
</details>