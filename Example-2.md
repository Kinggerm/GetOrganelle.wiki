Finished the first [example](https://github.com/Kinggerm/GetOrganelle/wiki/Example-1), let's try a little different run with a user-defined seed. We use the same dataset to assemble the _Arabidopsis thaliana_ chloroplast genome.

## Quickstart

Let's download the reads using `wget` (skip this step if you already have it for [Example 1](https://github.com/Kinggerm/GetOrganelle/wiki/Example-1)):

    wget https://github.com/Kinggerm/GetOrganelleComparison/raw/master/test/data1/Arabidopsis_simulated.1.fq.gz
    wget https://github.com/Kinggerm/GetOrganelleComparison/raw/master/test/data1/Arabidopsis_simulated.2.fq.gz

download the seed - the complete plastome of the common bean (_Phaseolus vulgaris_ L.):
    
    wget https://github.com/Kinggerm/GetOrganelleComparison/raw/master/test/seed/Phaseolus_vulgaris_plastome.fasta

then do the plastome assembly:

    get_organelle_from_reads.py -1 Arabidopsis_simulated.1.fq.gz -2 Arabidopsis_simulated.2.fq.gz -t 1 -o Arabidopsis_simulated.plastome -F embplant_pt -R 10 -s Phaseolus_vulgaris_plastome.fasta

    # Flag	Value					Illustration
    # -1	Arabidopsis_simulated.1.fq.gz		Input file with the forward paired-end reads (*.fq/.gz/.tar.gz)
    # -2	Arabidopsis_simulated.2.fq.gz		Input file with the reverse paired-end reads (*.fq/.gz/.tar.gz)
    # -t	1					Maximum threads to use. Default: 1
    # -o	Arabidopsis_simulated.plastome		Output directory
    # -F	embplant_pt				Target organelle genome type(s)
    # -R	10					Maximum extension rounds
    # -s	Phaseolus_vulgaris_plastome.fasta	User defined initial seed file

## Running log

## Output
