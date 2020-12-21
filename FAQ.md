## General

### Given that get_organelle_from_reads.py takes the input/default seed/label sequence, is it still a de novo assembler?

Yes, it is de novo. 

The input seed sequence is only being used as a starter for recruiting more overlapped reads. The recruited reads will further enrich themselves with more overlapped reads without the starter in the following extending rounds. Then all recruited reads will be de novo assembled into an assembly graph. 

The label database is only being used to improve distinguishing among plastome/mitogenome/nuclear sequence in the assembly graph filtering and disentangling process.

This is totally different from the typical genome-guided approaches where aligned reads are stitched into the new genome sequence and where the new genome is reconstructed based on the reference sequence. Here the organelle genome is totally de novo assembled from the actual recruited reads.

## Input

### How does the seed database (-s) and label database (--genes) influence the final result?

Since `get_organelle_from_reads.py` is conducting de novo assembly, the input seed/label database have little impact on the final assembly as long as 1) the assembled organelle genome is complete, 2) the assembled organelle genome is the same type (e.g. pt vs mt) to the input database, 3) the reads is not contaminated.

However, the seed/label database will strongly influence the completeness chance when 1) the coverage is very low or low in some region, or 2) the target organelle genome has very high substitution rate (e.g. animal/fungal mitogenomes). In these cases, using custom databases will increase the assembly completeness chance.

### How many reads shall I input?

In short, input as many reads as you can and `get_organelle_from_reads.py` will automatically estimate the number of reads/read pairs to use, which could be controlled by flags `--max-reads` and `--reduce-reads-for-coverage`.
When it comes to how many are required, there's no exact answer for all. Different samples have different target read percentages. The default values for `--max-reads` are generally safe for most samples.

## Output

### What should I do with incomplete result/"broken assembly graph"?

Please use the recommended commands first and troubleshoot any `ERROR` (installation or running errors) before checking the instructions below.

1. If the assembly graph is an [organelle-sufficient graph](https://github.com/Kinggerm/GetOrganelle/wiki/Terminology#organelle-sufficient-graph).
    
    Use Bandage to visualize the assembly graph (load both the *.fastg and *.csv) to confirm this. In this case, the assembled assembly graph contains the target genome sequence but GetOrganelle did not navigate the right path(s) for you. Generally you do **not** need to **adjust the parameters to rerun the same dataset**, but modify the assembly graph or look for other evidence for disentangling.
    
    1.1 If the `WARNING` is `Disentangling timeout` and the organelle contigs in the graph is not inverted-repeat-rich, please increase the time limit e.g. `--disentangle-time-limit 7200`.
    
    1.2 If the graph is inverted-repeat-rich, please try to resolve the graph using extra evidence, e.g. mapping with long-insert-sized paired reads or long reads that could spin the repeat region.

    1.3 If the graph has any contig that has extremely high coverage (e.g. 10 times the average) and GetOrganelle failed to estimate the multiplicity, you can try to increase the maximum kmer value (127 for SPAdes) or do the semi-manual disentanglement in Bandage (see [here](https://v.qq.com/x/page/g0602unrcsf.html) or [here](https://www.youtube.com/watch?v=cXUV7k-F26w)).
    
    1.4 If the graph contains many parallel contigs, which may be caused by a mixture of multiple resources (contamination, horizontal transfer between different organelle genomes, or heteroplasmy). You need to do some semi-manual completion, e.g. manually remove some non-target contigs and then do the completion using `get_organelle_from_assembly.py`.
    * contamination. Tips: 1) two sets of complete plastome could be found; 2) graph networks around the IR boundaries.
    * horizontal transfer between different organelle genomes. Tips: 1) comparing to the true target contig, the transferred contig usually has 1) different blast hit in the genbank nucl database; 2) the genes in the transferred contig are more likely to be pseudogenized; 3) the transferred sequence usually have rearrangements which leads to abnormal bridging between the true target contigs.
    * heteroplasmy.
    
2. If the assembly graph is NOT an organelle-sufficient graph.

    2.1 If the graph is near complete (e.g. 1~4 contigs/scaffolds), try following parameter adjustments (helpfulness-decreasingly ranked; most helpful options are marked with ^):
    * ^ reducing word size (`-w`) if your working environment could supply more memory. This will more likely to be helpful when AW/AI seemed stable/barely-changed as rounds increase in the old run.
    * ^ increasing input reads (`--reduce-reads-for-coverage` or `--max-reads`) if reads were reduced by any of these two options.
    * increasing rounds (`-R`). Suggested rounds are sufficient for most samples, unless your sample has extremely low coverage and the seed is highly divergent from the target.
    * using wider and denser _k_-mer gradient (`-k`)
    * using a closely related organelle genome as the seed (`-s`) if your reads quality is poor or target coverage is highly uneven.
    * narrowing extending steps (`-J`/`-M`)
    * send the get_org.log.txt and the assembly graph (*.fastg or *.png with length/depth/name turned on) to us.
    
    2.2 If the graph is highly fragmented, you can still try above parameter adjustment (see 2.1) but the completeness chance will be very low. For easier downstream analysis, you could use `join_spades_fastg_by_blast.py` to modify the `assembly_graph.fastg.extend-*.fastg` file (`Graph A`), insert gaps in-between contigs, and created a gap-containing organelle-sufficient graph (`Graph A'`) with a reference genome, then use `get_organelle_from_assembly` to extract the gap-containing "complete" organelle genome from the `Graph A'`.

### What are the differences of complete*.1.path_sequence.fasta and complete*.2.path_sequence.fasta output files?

If you are assembling plastome with IRs, the assembly result should be two equimolar isomeric sequences. Both of them are right and coexist in plant ([Palmer 1983](https://doi.org/10.1038%2F301092a0); [Walker et al. 2015](https://bsapubs.onlinelibrary.wiley.com/doi/full/10.3732/ajb.1500299)). For publication, people tend to use just one of them. You can pick the configuration of which the SSC region is in the same direction with most of your data or outgroup, which makes downstream annotation/analysis easier.

_Fig 1. Typical Assembly Graph of a Plastome_ ([Issue 22](https://github.com/Kinggerm/GetOrganelle/issues/22)) 

<img src="https://user-images.githubusercontent.com/8598031/66938755-5c7bca80-f074-11e9-9f88-7cf414fa16de.png" width="400" height="400">

Similar questions: 

* **What shall I do if there's "WARNING: Please check the final result to confirm whether they are simply flip-flop configurations"**([Issue 5](https://github.com/Kinggerm/GetOrganelle/issues/5#issuecomment-470568496)).

* **Why the SSC/LSC region is different from assemblies from other source?**



###



