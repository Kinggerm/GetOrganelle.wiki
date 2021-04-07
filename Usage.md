## get_organelle_from_reads.py

The basic recipe of assembling an organelle genome (e.g. chloroplast genome) from reads is:

    get_organelle_from_reads.py -1 forward.fq -2 reverse.fq -o plastome_output -R 15 -k 21,45,65,85,105 -F embplant_pt 

A brief introduction of frequently-used arguments can be found by:

    get_organelle_from_reads.py -h

  > <br>usage: 
  > <br>###  Embryophyta plant plastome, 2*(1G raw data, 150 bp) reads
  > <br>get_organelle_from_reads.py -1 sample_1.fq -2 sample_2.fq -s cp_seed.fasta -o plastome_output  -R 15 -k 21,45,65,85,105 -F embplant_pt
  > <br>###  Embryophyta plant mitogenome
  > <br>get_organelle_from_reads.py -1 sample_1.fq -2 sample_2.fq -s mt_seed.fasta -o mitogenome_output  -R 30 -k 21,45,65,85,105 -F embplant_mt
  > <br>
  > <br>GetOrganelle v1.7.4 get_organelle_from_reads.py assembles organelle genomes
  > <br>from genome skimming data. Find updates in
  > <br>https://github.com/Kinggerm/GetOrganelle and see README.md for more
  > <br>information.
  > <br>
  > <br>optional arguments:
  > <br>  -1 FQ_FILE_1          Input file with forward paired-end reads
  > <br>                        (*.fq/.gz/.tar.gz).
  > <br>  -2 FQ_FILE_2          Input file with reverse paired-end reads
  > <br>                        (*.fq/.gz/.tar.gz).
  > <br>  -u UNPAIRED_FQ_FILES  Input file(s) with unpaired (single-end) reads.
  > <br>  -o OUTPUT_BASE        Output directory.
  > <br>  -s SEED_FILE          Input fasta format file as initial seed. Default:
  > <br>                        /root/.GetOrganelle/SeedDatabase/*.fasta
  > <br>  -w WORD_SIZE          Word size (W) for extension. Default: auto-estimated
  > <br>  -R MAX_ROUNDS         Maximum extension rounds (suggested: >=2). Default: 15
  > <br>                        (embplant_pt)
  > <br>  -F ORGANELLE_TYPE     Target organelle genome type(s): embplant_pt/other_pt/
  > <br>                        embplant_mt/embplant_nr/animal_mt/fungus_mt/fungus_nr/
  > <br>                        anonym/embplant_pt,embplant_mt/other_pt,embplant_mt,fu
  > <br>                        ngus_mt
  > <br>  --max-reads MAX_READS
  > <br>                        Maximum number of reads to be used per file. Default:
  > <br>                        1.5E7 (-F
  > <br>                        embplant_pt/embplant_nr/fungus_mt/fungus_nr); 7.5E7
  > <br>                        (-F embplant_mt/other_pt/anonym); 3E8 (-F animal_mt)
  > <br>  --fast FAST_STRATEGY  ="-R 10 -t 4 -J 5 -M 7 --max-n-words 3E7 --larger-
  > <br>                        auto-ws --disentangle-time-limit 360"
  > <br>  -k SPADES_KMER        SPAdes kmer settings. Default: 21,55,85,115
  > <br>  -t THREADS            Maximum threads to use. Default: 1
  > <br>  -P PRE_GROUPED        Pre-grouping value. Default: 200000
  > <br>  -v, --version         show program's version number and exit
  > <br>  -h                    print brief introduction for frequently-used options.
  > <br>  --help                print verbose introduction for all options.
  > <br>    

A detailed introduction of all arguments can be found by:

    get_organelle_from_reads.py --help

  > <br>usage: 
  > <br>###  Embryophyta plant plastome, 2*(1G raw data, 150 bp) reads
  > <br>get_organelle_from_reads.py -1 sample_1.fq -2 sample_2.fq -s cp_seed.fasta -o plastome_output  -R 15 -k 21,45,65,85,105 -F embplant_pt
  > <br>###  Embryophyta plant mitogenome
  > <br>get_organelle_from_reads.py -1 sample_1.fq -2 sample_2.fq -s mt_seed.fasta -o mitogenome_output  -R 30 -k 21,45,65,85,105 -F embplant_mt
  > <br>
  > <br>GetOrganelle v1.7.4 get_organelle_from_reads.py assembles organelle genomes
  > <br>from genome skimming data. Find updates in
  > <br>https://github.com/Kinggerm/GetOrganelle and see README.md for more
  > <br>information.
  > <br>
  > <br>optional arguments:
  > <br>  -v, --version         show program's version number and exit
  > <br>  -h                    print brief introduction for frequently-used options.
  > <br>  --help                print verbose introduction for all options.
  > <br>
  > <br>IN-OUT OPTIONS:
  > <br>  Options on inputs and outputs
  > <br>
  > <br>  -1 FQ_FILE_1          Input file with forward paired-end reads (format:
  > <br>                        fastq/fastq.gz/fastq.tar.gz).
  > <br>  -2 FQ_FILE_2          Input file with reverse paired-end reads (format:
  > <br>                        fastq/fastq.gz/fastq.tar.gz).
  > <br>  -u UNPAIRED_FQ_FILES  Input file(s) with unpaired (single-end) reads
  > <br>                        (format: fastq/fastq.gz/fastq.tar.gz). files could be
  > <br>                        comma-separated lists such as 'seq1.fq,seq2.fq'.
  > <br>  -o OUTPUT_BASE        Output directory. Overwriting files if directory
  > <br>                        exists.
  > <br>  -s SEED_FILE          Seed sequence(s). Input fasta format file as initial
  > <br>                        seed. A seed sequence in GetOrganelle is only used for
  > <br>                        identifying initial organelle reads. The assembly
  > <br>                        process is purely de novo. Should be a list of files
  > <br>                        split by comma(s) on a multi-organelle mode, with the
  > <br>                        same list length to organelle_type (followed by '-F').
  > <br>                        Default:
  > <br>                        '/root/.GetOrganelle/SeedDatabase/*.fasta' (*
  > <br>                        depends on the value followed with flag '-F')
  > <br>  -a ANTI_SEED          Anti-seed(s). Not suggested unless what you really
  > <br>                        know what you are doing. Input fasta format file as
  > <br>                        anti-seed, where the extension process stop. Typically
  > <br>                        serves as excluding plastid reads when extending
  > <br>                        mitochondrial reads, or the other way around. You
  > <br>                        should be cautious about using this option, because if
  > <br>                        the anti-seed includes some word in the target but not
  > <br>                        in the seed, the result would have gaps. For example,
  > <br>                        use the embplant_mt and embplant_pt from the same
  > <br>                        plant-species as seed and anti-seed.
  > <br>  --max-reads MAXIMUM_N_READS
  > <br>                        Hard bound for maximum number of reads to be used per
  > <br>                        file. A input larger than 536870911 will be treated as
  > <br>                        infinity (INF). Default: 1.5E7 (-F
  > <br>                        embplant_pt/embplant_nr/fungus_mt/fungus_nr); 7.5E7
  > <br>                        (-F embplant_mt/other_pt/anonym); 3E8 (-F animal_mt)
  > <br>  --reduce-reads-for-coverage REDUCE_READS_FOR_COV
  > <br>                        Soft bound for maximum number of reads to be used
  > <br>                        according to target-hitting base coverage. If the
  > <br>                        estimated target-hitting base coverage is too high and
  > <br>                        over this VALUE, GetOrganelle automatically reduce the
  > <br>                        number of reads to generate a final assembly with base
  > <br>                        coverage close to this VALUE. This design could
  > <br>                        greatly save computational resources in many
  > <br>                        situations. A mean base coverage over 500 is extremely
  > <br>                        sufficient for most cases. This VALUE must be larger
  > <br>                        than 10. Set this VALUE to inf to disable reducing.
  > <br>                        Default: 500.
  > <br>  --max-ignore-percent MAXIMUM_IGNORE_PERCENT
  > <br>                        The maximum percent of bases to be ignore in
  > <br>                        extension, due to low quality. Default: 0.01
  > <br>  --phred-offset PHRED_OFFSET
  > <br>                        Phred offset for spades-hammer. Default: GetOrganelle-
  > <br>                        autodetect
  > <br>  --min-quality-score MIN_QUALITY_SCORE
  > <br>                        Minimum quality score in extension. This value would
  > <br>                        be automatically decreased to prevent ignoring too
  > <br>                        much raw data (see --max-ignore-percent).Default: 1
  > <br>                        ('"' in Phred+33; 'A' in Phred+64/Solexa+64)
  > <br>  --prefix PREFIX       Add extra prefix to resulting files under the output
  > <br>                        directory.
  > <br>  --out-per-round       Enable output per round. Choose to save memory but
  > <br>                        cost more time per round.
  > <br>  --zip-files           Choose to compress fq/sam files using gzip.
  > <br>  --keep-temp           Choose to keep the running temp/index files.
  > <br>  --config-dir GET_ORGANELLE_PATH
  > <br>                        The directory where the configuration file and default
  > <br>                        databases were placed. The default value also can be
  > <br>                        changed by adding 'export GETORG_PATH=your_favor' to
  > <br>                        the shell script (e.g. ~/.bash_profile or ~/.bashrc)
  > <br>                        Default: /root/.GetOrganelle
  > <br>
  > <br>SCHEME OPTIONS:
  > <br>  Options on running schemes.
  > <br>
  > <br>  -F ORGANELLE_TYPE     This flag should be followed with embplant_pt
  > <br>                        (embryophyta plant plastome), other_pt (non-
  > <br>                        embryophyta plant plastome), embplant_mt (plant
  > <br>                        mitogenome), embplant_nr (plant nuclear ribosomal
  > <br>                        RNA), animal_mt (animal mitogenome), fungus_mt (fungus
  > <br>                        mitogenome), fungus_nr (fungus nuclear ribosomal
  > <br>                        RNA)or embplant_mt,other_pt,fungus_mt (the combination
  > <br>                        of any of above organelle genomes split by comma(s),
  > <br>                        which might be computationally more intensive than
  > <br>                        separate runs), or anonym (uncertain organelle genome
  > <br>                        type, with customized gene database ('--genes'), which
  > <br>                        is suggested only when the above database is
  > <br>                        genetically distant from your sample, generally only
  > <br>                        in some animal_mt/fungus_mt/fungus_nr cases). For easy
  > <br>                        usage and compatibility of old versions, following
  > <br>                        redirection would be automatically fulfilled without
  > <br>                        warning: plant_cp->embplant_pt; plant_pt->embplant_pt;
  > <br>                        plant_mt->embplant_mt; plant_nr->embplant_nr
  > <br>  --fast                ="-R 10 -t 4 -J 5 -M 7 --max-n-words 3E7 --larger-
  > <br>                        auto-ws --disentangle-time-limit 360" This option is
  > <br>                        suggested for homogeneously and highly covered data
  > <br>                        (very fine data). You can overwrite the value of a
  > <br>                        specific option listed above by adding that option
  > <br>                        along with the "--fast" flag. You could try
  > <br>                        GetOrganelle with this option for a list of samples
  > <br>                        and run a second time without this option for the rest
  > <br>                        with incomplete results.
  > <br>  --memory-save         ="--out-per-round -P 0 --remove-duplicates 0" You can
  > <br>                        overwrite the value of a specific option listed above
  > <br>                        by adding that option along with the "--memory-save"
  > <br>                        flag. A larger '-R' value is suggested when "--memory-
  > <br>                        save" is chosen.
  > <br>  --memory-unlimited    ="-P 1E7 --index-in-memory --remove-duplicates 2E8
  > <br>                        --min-quality-score -5 --max-ignore-percent 0" You can
  > <br>                        overwrite the value of a specific option listed above
  > <br>                        by adding that option along with the "--memory-
  > <br>                        unlimited" flag.
  > <br>
  > <br>EXTENDING OPTIONS:
  > <br>  Options on the performance of extending process
  > <br>
  > <br>  -w WORD_SIZE          Word size (W) for pre-grouping (if not assigned by '--
  > <br>                        pre-w') and extending process. This script would try
  > <br>                        to guess (auto-estimate) a proper W using an empirical
  > <br>                        function based on average read length, reads quality,
  > <br>                        target genome coverage, and other variables that might
  > <br>                        influence the extending process. You could assign the
  > <br>                        ratio (1>input>0) of W to read_length, based on which
  > <br>                        this script would estimate the W for you; or assign an
  > <br>                        absolute W value (read length>input>=35). Default:
  > <br>                        auto-estimated.
  > <br>  --pre-w PREGROUP_WORD_SIZE
  > <br>                        Word size (W) for pre-grouping. Used to reproduce
  > <br>                        result when word size is a certain value during
  > <br>                        pregrouping process and later changed during reads
  > <br>                        extending process. Similar to word size. Default: the
  > <br>                        same to word size.
  > <br>  -R MAX_ROUNDS, --max-rounds MAX_ROUNDS
  > <br>                        Maximum number of extending rounds (suggested: >=2).
  > <br>                        Default: 15 (-F embplant_pt), 30 (-F
  > <br>                        embplant_mt/other_pt), 10 (-F
  > <br>                        embplant_nr/animal_mt/fungus_mt/fungus_nr), inf (-P
  > <br>                        0).
  > <br>  --max-n-words MAXIMUM_N_WORDS
  > <br>                        Maximum number of words to be used in total.Default:
  > <br>                        4E8 (-F embplant_pt), 2E8 (-F
  > <br>                        embplant_nr/fungus_mt/fungus_nr/animal_mt), 2E9 (-F
  > <br>                        embplant_mt/other_pt)
  > <br>  -J JUMP_STEP          The length of step for checking words in reads during
  > <br>                        extending process (integer >= 1). When you have reads
  > <br>                        of high quality, the larger the number is, the faster
  > <br>                        the extension will be, the more risk of missing reads
  > <br>                        in low coverage area. Choose 1 to choose the slowest
  > <br>                        but safest extension strategy. Default: 3
  > <br>  -M MESH_SIZE          (Beta parameter) The length of step for building words
  > <br>                        from seeds during extending process (integer >= 1).
  > <br>                        When you have reads of high quality, the larger the
  > <br>                        number is, the faster the extension will be, the more
  > <br>                        risk of missing reads in low coverage area. Another
  > <br>                        usage of this mesh size is to choose a larger mesh
  > <br>                        size coupled with a smaller word size, which makes
  > <br>                        smaller word size feasible when memory is
  > <br>                        limited.Choose 1 to choose the slowest but safest
  > <br>                        extension strategy. Default: 2
  > <br>  --bowtie2-options BOWTIE2_OPTIONS
  > <br>                        Bowtie2 options, such as '--ma 3 --mp 5,2 --very-fast
  > <br>                        -t'. Default: --very-fast -t.
  > <br>  --larger-auto-ws      By using this flag, the empirical function for
  > <br>                        estimating W would tend to produce a relative larger
  > <br>                        W, which would speed up the matching in extending,
  > <br>                        reduce the memory cost in extending, but increase the
  > <br>                        risk of broken final graph. Suggested when the data is
  > <br>                        good with high and homogenous coverage.
  > <br>  --target-genome-size TARGET_GENOME_SIZE
  > <br>                        Hypothetical value(s) of target genome size. This is
  > <br>                        only used for estimating word size when no '-w
  > <br>                        word_size' is given. Should be a list of INTEGER
  > <br>                        numbers split by comma(s) on a multi-organelle mode,
  > <br>                        with the same list length to organelle_type (followed
  > <br>                        by '-F'). Default: 130000 (-F embplant_pt) or 390000
  > <br>                        (-F embplant_mt) or 13000 (-F embplant_nr) or 39000
  > <br>                        (-F other_pt) or 13000 (-F animal_mt) or 65000 (-F
  > <br>                        fungus_mt) or 13000 (-F fungus_nr) or
  > <br>                        39000,390000,65000 (-F other_pt,embplant_mt,fungus_mt)
  > <br>  --max-extending-len MAX_EXTENDING_LEN
  > <br>                        Maximum extending length(s) derived from the seed(s).
  > <br>                        A single value could be a non-negative number, or inf
  > <br>                        (infinite) or auto (automatic estimation). This is
  > <br>                        designed for properly stopping the extending from
  > <br>                        getting too long and saving computational resources.
  > <br>                        However, empirically, a maximum extending length value
  > <br>                        larger than 6000 would not be helpful for saving
  > <br>                        computational resources. This value would not be
  > <br>                        precise in controlling output size, especially when
  > <br>                        pre-group (followed by '-P') is turn on.In the auto
  > <br>                        mode, the maximum extending length is estimated based
  > <br>                        on the sizes of the gap regions that not covered in
  > <br>                        the seed sequences. A sequence of a closely related
  > <br>                        species would be preferred for estimating a better
  > <br>                        maximum extending length value. If you are using
  > <br>                        limited loci, e.g. rbcL gene as the seed for
  > <br>                        assembling the whole plastome (with extending length
  > <br>                        ca. 75000 >> 6000), you should set maximum extending
  > <br>                        length to inf. Should be a list of numbers/auto/no
  > <br>                        split by comma(s) on a multi-organelle mode, with the
  > <br>                        same list length to organelle_type (followed by '-F').
  > <br>                        Default: no.
  > <br>
  > <br>ASSEMBLY OPTIONS:
  > <br>  These options are about the assembly and graph disentangling
  > <br>
  > <br>  -k SPADES_KMER        SPAdes kmer settings. Use the same format as in
  > <br>                        SPAdes. illegal kmer values would be automatically
  > <br>                        discarded by GetOrganelle. Default: 21,55,85,115
  > <br>  --spades-options OTHER_SPADES_OPTIONS
  > <br>                        Other SPAdes options. Use double quotation marks to
  > <br>                        include all the arguments and parameters.
  > <br>  --no-spades           Disable SPAdes.
  > <br>  --ignore-k IGNORE_KMER_RES
  > <br>                        A kmer threshold below which, no
  > <br>                        slimming/disentangling would be executed on the
  > <br>                        result. Default: 40
  > <br>  --genes GENES_FASTA   Followed with a customized database (a fasta file or
  > <br>                        the base name of a blast database) containing or made
  > <br>                        of ONE set of protein coding genes and ribosomal RNAs
  > <br>                        extracted from ONE reference genome that you want to
  > <br>                        assemble. Should be a list of databases split by
  > <br>                        comma(s) on a multi-organelle mode, with the same list
  > <br>                        length to organelle_type (followed by '-F'). This is
  > <br>                        optional for any organelle mentioned in '-F' but
  > <br>                        required for 'anonym'. By default, certain database(s)
  > <br>                        in /root/.GetOrganelle/LabelDatabase would be
  > <br>                        used contingent on the organelle types chosen (-F).
  > <br>                        The default value no longer holds when '--genes' or '
  > <br>                        --ex-genes' is used.
  > <br>  --ex-genes EXCLUDE_GENES
  > <br>                        This is optional and Not suggested, since non-target
  > <br>                        contigs could contribute information for better
  > <br>                        downstream coverage-based clustering. Followed with a
  > <br>                        customized database (a fasta file or the base name of
  > <br>                        a blast database) containing or made of protein coding
  > <br>                        genes and ribosomal RNAs extracted from reference
  > <br>                        genome(s) that you want to exclude. Could be a list of
  > <br>                        databases split by comma(s) but NOT required to have
  > <br>                        the same list length to organelle_type (followed by
  > <br>                        '-F'). The default value no longer holds when '--
  > <br>                        genes' or '--ex-genes' is used.
  > <br>  --disentangle-df DISENTANGLE_DEPTH_FACTOR
  > <br>                        Depth factor for differentiate genome type of contigs.
  > <br>                        The genome type of contigs are determined by blast.
  > <br>                        Default: 10.0
  > <br>  --contamination-depth CONTAMINATION_DEPTH
  > <br>                        Depth factor for confirming contamination in parallel
  > <br>                        contigs. Default: 3.0
  > <br>  --contamination-similarity CONTAMINATION_SIMILARITY
  > <br>                        Similarity threshold for confirming contaminating
  > <br>                        contigs. Default: 0.9
  > <br>  --no-degenerate       Disable making consensus from parallel contig based on
  > <br>                        nucleotide degenerate table.
  > <br>  --degenerate-depth DEGENERATE_DEPTH
  > <br>                        Depth factor for confirming parallel contigs. Default:
  > <br>                        1.5
  > <br>  --degenerate-similarity DEGENERATE_SIMILARITY
  > <br>                        Similarity threshold for confirming parallel contigs.
  > <br>                        Default: 0.98
  > <br>  --disentangle-time-limit DISENTANGLE_TIME_LIMIT
  > <br>                        Time limit (second) for each try of disentangling a
  > <br>                        graph file as a circular genome. Disentangling a graph
  > <br>                        as contigs is not limited. Default: 1800
  > <br>  --expected-max-size EXPECTED_MAX_SIZE
  > <br>                        Expected maximum target genome size(s) for
  > <br>                        disentangling. Should be a list of INTEGER numbers
  > <br>                        split by comma(s) on a multi-organelle mode, with the
  > <br>                        same list length to organelle_type (followed by '-F').
  > <br>                        Default: 250000 (-F embplant_pt/fungus_mt), 25000 (-F
  > <br>                        embplant_nr/animal_mt/fungus_nr), 1000000 (-F
  > <br>                        embplant_mt/other_pt),1000000,1000000,250000 (-F
  > <br>                        other_pt,embplant_mt,fungus_mt)
  > <br>  --expected-min-size EXPECTED_MIN_SIZE
  > <br>                        Expected minimum target genome size(s) for
  > <br>                        disentangling. Should be a list of INTEGER numbers
  > <br>                        split by comma(s) on a multi-organelle mode, with the
  > <br>                        same list length to organelle_type (followed by '-F').
  > <br>                        Default: 10000 for all.
  > <br>  --reverse-lsc         For '-F embplant_pt' with complete circular result, by
  > <br>                        default, the direction of the starting contig (usually
  > <br>                        the LSC region) is determined as the direction with
  > <br>                        less ORFs. Choose this option to reverse the direction
  > <br>                        of the starting contig when result is circular.
  > <br>                        Actually, both directions are biologically equivalent
  > <br>                        to each other. The reordering of the direction is only
  > <br>                        for easier downstream analysis.
  > <br>  --max-paths-num MAX_PATHS_NUM
  > <br>                        Repeats would dramatically increase the number of
  > <br>                        potential isomers (paths). This option was used to
  > <br>                        export a certain amount of paths out of all possible
  > <br>                        paths per assembly graph. Default: 1000
  > <br>
  > <br>ADDITIONAL OPTIONS:
  > <br>
  > <br>  -t THREADS            Maximum threads to use.
  > <br>  -P PRE_GROUPED        The maximum number (integer) of high-covered reads to
  > <br>                        be pre-grouped before extending process. pre_grouping
  > <br>                        is suggested when the whole genome coverage is shallow
  > <br>                        but the organ genome coverage is deep. The default
  > <br>                        value is 2E5. For personal computer with 8G memory, we
  > <br>                        suggest no more than 3E5. A larger number (ex. 6E5)
  > <br>                        would run faster but exhaust memory in the first few
  > <br>                        minutes. Choose 0 to disable this process.
  > <br>  --which-blast WHICH_BLAST
  > <br>                        Assign the path to BLAST binary files if not added to
  > <br>                        the path. Default: try "/PATH_TO/site-
  > <br>                        packages/GetOrganelleDep/macOS/ncbi-blast" first, then
  > <br>                        $PATH
  > <br>  --which-bowtie2 WHICH_BOWTIE2
  > <br>                        Assign the path to Bowtie2 binary files if not added
  > <br>                        to the path. Default: try "/PATH_TO/site-
  > <br>                        packages/GetOrganelleDep/macOS/bowtie2" first, then
  > <br>                        $PATH
  > <br>  --which-spades WHICH_SPADES
  > <br>                        Assign the path to SPAdes binary files if not added to
  > <br>                        the path. Default: try "/PATH_TO/site-
  > <br>                        packages/GetOrganelleDep/macOS/SPAdes" first, then
  > <br>                        $PATH
  > <br>  --which-bandage WHICH_BANDAGE
  > <br>                        Assign the path to bandage binary file if not added to
  > <br>                        the path. Default: try $PATH
  > <br>  --continue            Several check points based on files produced, rather
  > <br>                        than on the log file, so keep in mind that this script
  > <br>                        will NOT detect the difference between this input
  > <br>                        parameters and the previous ones.
  > <br>  --overwrite           Overwrite previous file if existed.
  > <br>  --index-in-memory     Keep index in memory. Choose save index in memory than
  > <br>                        in disk.
  > <br>  --remove-duplicates RM_DUPLICATES
  > <br>                        By default this script use unique reads to extend.
  > <br>                        Choose the number of duplicates (integer) to be saved
  > <br>                        in memory. A larger number (ex. 2E7) would run faster
  > <br>                        but exhaust memory in the first few minutes. Choose 0
  > <br>                        to disable this process. Note that whether choose or
  > <br>                        not will not disable the calling of replicate reads.
  > <br>                        Default: 10000000.0.
  > <br>  --flush-step ECHO_STEP
  > <br>                        Flush step (INTEGER OR INF) for presenting progress.
  > <br>                        For running in the background, you could set this to
  > <br>                        inf, which would disable this. Default: 54321
  > <br>  --random-seed RANDOM_SEED
  > <br>                        Default: 12345
  > <br>  --verbose             Verbose output. Choose to enable verbose running
  > <br>                        log_handler.
  > <br>

## get_organelle_from_assembly.py

The basic recipe of assembling an organelle genome (e.g. chloroplast genome) from assembly graph is:

    get_organelle_from_assembly.py -g assembly_graph.gfa -o plastome_output -F embplant_pt 

A brief introduction of frequently-used arguments can be found by:

    get_organelle_from_assembly.py -h
    
  > <br>usage: get_organelle_from_assembly.py -g assembly_graph_file -F embplant_pt -o output --min-depth 10
  > <br>
  > <br>GetOrganelle v1.7.4 get_organelle_from_assembly.py isolates organelle genomes
  > <br>from assembly graph. Find updates in https://github.com/Kinggerm/GetOrganelle
  > <br>and see README.md for more information.
  > <br>
  > <br>optional arguments:
  > <br>  -F ORGANELLE_TYPE     Target organelle genome type(s): embplant_pt/other_pt/
  > <br>                        embplant_mt/embplant_nr/animal_mt/fungus_mt/fungus_nr/
  > <br>                        anonym/embplant_pt,embplant_mt/other_pt,embplant_mt,fu
  > <br>                        ngus_mt
  > <br>  -g INPUT_GRAPH        Input assembly graph (fastg/gfa) file.
  > <br>  -o OUTPUT_BASE        Output directory.
  > <br>  --min-depth MIN_DEPTH
  > <br>                        Minimum depth threshold of contigs. Default: 0.0.
  > <br>  --max-depth MAX_DEPTH
  > <br>                        Maximum depth threshold of contigs. Default: inf.
  > <br>  --no-slim NO_SLIM     Disable the slimming process and directly disentangle
  > <br>                        the assembly graph.
  > <br>  -t THREADS            Maximum threads to use. Default: 1.
  > <br>  --continue            Resume a previous run. Default: False.
  > <br>
    
A detailed introduction of all arguments can be found by:

    get_organelle_from_assembly.py --help
    
  > <br>usage: get_organelle_from_assembly.py -g assembly_graph_file -F embplant_pt -o output --min-depth 10
  > <br>
  > <br>GetOrganelle v1.7.4 get_organelle_from_assembly.py isolates organelle genomes
  > <br>from assembly graph. Find updates in https://github.com/Kinggerm/GetOrganelle
  > <br>and see README.md for more information.
  > <br>
  > <br>optional arguments:
  > <br>  -F ORGANELLE_TYPE     This flag should be followed with embplant_pt
  > <br>                        (embryophyta plant plastome), other_pt (non-
  > <br>                        embryophyta plant plastome), embplant_mt (plant
  > <br>                        mitochondrion), embplant_nr (plant nuclear ribosomal
  > <br>                        RNA), animal_mt (animal mitochondrion), fungus_mt
  > <br>                        (fungus mitochondrion), fungus_nr (fungus nuclear
  > <br>                        ribosomal RNA), or embplant_mt,other_pt,fungus_mt (the
  > <br>                        combination of any of above organelle genomes split by
  > <br>                        comma(s), which might be computationally more
  > <br>                        intensive than separate runs), or anonym (uncertain
  > <br>                        organelle genome type, with customized gene database
  > <br>                        ('--genes'), which is suggested only when the above
  > <br>                        database is genetically distant from your sample) or
  > <br>                        raw (disentangle the raw graph directly without
  > <br>                        tagging).
  > <br>  -g INPUT_GRAPH        Input assembly graph (fastg/gfa) file. The format will
  > <br>                        be recognized by the file name suffix.
  > <br>  -o OUTPUT_BASE        Output directory. Overwriting files if directory
  > <br>                        exists.
  > <br>  --min-depth MIN_DEPTH
  > <br>                        Input a float or integer number. Filter graph file by
  > <br>                        a minimum depth. Default: 0.0.
  > <br>  --max-depth MAX_DEPTH
  > <br>                        Input a float or integer number. filter graph file by
  > <br>                        a maximum depth. Default: inf.
  > <br>  --config-dir GET_ORGANELLE_PATH
  > <br>                        The directory where the configuration file and default
  > <br>                        databases were placed. The default value also can be
  > <br>                        changed by adding 'export GETORG_PATH=your_favor' to
  > <br>                        the shell script (e.g. ~/.bash_profile or ~/.bashrc)
  > <br>                        Default: /root/.GetOrganelle
  > <br>  --genes GENES_FASTA   Followed with a customized database (a fasta file or
  > <br>                        the base name of a blast database) containing or made
  > <br>                        of ONE set of protein coding genes and ribosomal RNAs
  > <br>                        extracted from ONE reference genome that you want to
  > <br>                        assemble. Should be a list of databases split by
  > <br>                        comma(s) on a multi-organelle mode, with the same list
  > <br>                        length to organelle_type (followed by '-F'). This is
  > <br>                        optional for any organelle mentioned in '-F' but
  > <br>                        required for 'anonym'. By default, certain database(s)
  > <br>                        in /root/.GetOrganelle/LabelDatabase would be
  > <br>                        used contingent on the organelle types chosen (-F).
  > <br>                        The default value no longer holds when '--genes' or '
  > <br>                        --ex-genes' is used.
  > <br>  --ex-genes EXCLUDE_GENES
  > <br>                        This is optional and Not suggested, since non-target
  > <br>                        contigs could contribute information for better
  > <br>                        downstream coverage-based clustering. Followed with a
  > <br>                        customized database (a fasta file or the base name of
  > <br>                        a blast database) containing or made of protein coding
  > <br>                        genes and ribosomal RNAs extracted from reference
  > <br>                        genome(s) that you want to exclude. Could be a list of
  > <br>                        databases split by comma(s) but NOT required to have
  > <br>                        the same list length to organelle_type (followed by
  > <br>                        '-F'). The default value no longer holds when '--
  > <br>                        genes' or '--ex-genes' is used.
  > <br>  --no-slim             Disable slimming process and directly disentangle the
  > <br>                        original assembly graph. Default: False
  > <br>  --slim-options SLIM_OPTIONS
  > <br>                        Other options for calling slim_graph.py
  > <br>  --max-slim-extending-len MAX_SLIM_EXTENDING_LEN
  > <br>                        This is used to limit the extending length, below
  > <br>                        which a "non-hit contig" is allowed to be distant from
  > <br>                        a "hit contig" to be kept. See more under
  > <br>                        slim_graph.py:--max-slim-extending-len. Default: 15000
  > <br>                        (-F embplant_pt), 50000 (-F
  > <br>                        embplant_mt/fungus_mt/other_pt), 12500 (-F
  > <br>                        embplant_nr/fungus_nr/animal_mt),
  > <br>                        maximum_of_type1_type2 (-F type1,type2), inf (-F
  > <br>                        anonym)
  > <br>  --spades-out-dir SPADES_SCAFFOLDS_PATH
  > <br>                        Input spades output directory with 'scaffolds.fasta'
  > <br>                        and 'scaffolds.paths', which are used for scaffolding
  > <br>                        disconnected contigs with GAPs. Default: disabled
  > <br>  --depth-factor DEPTH_FACTOR
  > <br>                        Depth factor for differentiate genome type of contigs.
  > <br>                        The genome type of contigs are determined by blast.
  > <br>                        Default: 10.0
  > <br>  --type-f TYPE_FACTOR  Type factor for identifying contig type tag when
  > <br>                        multiple tags exist in one contig. Default:3.0
  > <br>  --contamination-depth CONTAMINATION_DEPTH
  > <br>                        Depth factor for confirming contamination in parallel
  > <br>                        contigs. Default: 3.0
  > <br>  --contamination-similarity CONTAMINATION_SIMILARITY
  > <br>                        Similarity threshold for confirming contaminating
  > <br>                        contigs. Default: 0.9
  > <br>  --no-degenerate       Disable making consensus from parallel contig based on
  > <br>                        nucleotide degenerate table.
  > <br>  --degenerate-depth DEGENERATE_DEPTH
  > <br>                        Depth factor for confirming parallel contigs. Default:
  > <br>                        1.5
  > <br>  --degenerate-similarity DEGENERATE_SIMILARITY
  > <br>                        Similarity threshold for confirming parallel contigs.
  > <br>                        Default: 0.98
  > <br>  --disentangle-time-limit DISENTANGLE_TIME_LIMIT
  > <br>                        Time limit (second) for each try of disentangling a
  > <br>                        graph file as a circular genome. Disentangling a graph
  > <br>                        as contigs is not limited. Default: 3600
  > <br>  --expected-max-size EXPECTED_MAX_SIZE
  > <br>                        Expected maximum target genome size(s) for
  > <br>                        disentangling. Should be a list of INTEGER numbers
  > <br>                        split by comma(s) on a multi-organelle mode, with the
  > <br>                        same list length to organelle_type (followed by '-F').
  > <br>                        Default: 250000 (-F embplant_pt/fungus_mt), 25000 (-F
  > <br>                        embplant_nr/fungus_nr/animal_mt), 1000000 (-F
  > <br>                        embplant_mt/other_pt), 1000000,1000000,250000 (-F
  > <br>                        other_pt,embplant_mt,fungus_mt)
  > <br>  --expected-min-size EXPECTED_MIN_SIZE
  > <br>                        Expected minimum target genome size(s) for
  > <br>                        disentangling. Should be a list of INTEGER numbers
  > <br>                        split by comma(s) on a multi-organelle mode, with the
  > <br>                        same list length to organelle_type (followed by '-F').
  > <br>                        Default: 10000 for all.
  > <br>  --reverse-lsc         For '-F embplant_pt' with complete circular result, by
  > <br>                        default, the direction of the starting contig (usually
  > <br>                        the LSC contig) is determined as the direction with
  > <br>                        less ORFs. Choose this option to reverse the direction
  > <br>                        of the starting contig when result is circular.
  > <br>                        Actually, both directions are biologically equivalent
  > <br>                        to each other. The reordering of the direction is only
  > <br>                        for easier downstream analysis.
  > <br>  --max-paths-num MAX_PATHS_NUM
  > <br>                        Repeats would dramatically increase the number of
  > <br>                        potential isomers (paths). This option was used to
  > <br>                        export a certain amount of paths out of all possible
  > <br>                        paths per assembly graph. Default: 1000
  > <br>  --keep-all-polymorphic
  > <br>                        By default, this script would pick the contig with
  > <br>                        highest coverage among all parallel (polymorphic)
  > <br>                        contigs when degenerating was not applicable. Choose
  > <br>                        this flag to export all combinations.
  > <br>  --min-sigma MIN_SIGMA_FACTOR
  > <br>                        Minimum deviation factor for excluding non-target
  > <br>                        contigs. Default:0.1
  > <br>  --max-multiplicity MAX_MULTIPLICITY
  > <br>                        Maximum multiplicity of contigs for disentangling
  > <br>                        genome paths. Should be 1~12. Default:8
  > <br>  -t THREADS            Maximum threads to use.
  > <br>  --prefix PREFIX       Add extra prefix to resulting files under the output
  > <br>                        directory.
  > <br>  --which-blast WHICH_BLAST
  > <br>                        Assign the path to BLAST binary files if not added to
  > <br>                        the path. Default: try "/PATH_TO/site-
  > <br>                        packages/GetOrganelleDep/macOS/ncbi-blast" first, then
  > <br>                        $PATH
  > <br>  --which-bandage WHICH_BANDAGE
  > <br>                        Assign the path to bandage binary file if not added to
  > <br>                        the path. Default: try $PATH
  > <br>  --keep-temp           Choose to keep the running temp/index files.
  > <br>  --continue            Several check points based on files produced, rather
  > <br>                        than on the log file, so keep in mind that this script
  > <br>                        will not detect the difference between this input
  > <br>                        parameters and the previous ones.
  > <br>  --overwrite           Overwrite previous file if existed.
  > <br>  --random-seed RANDOM_SEED
  > <br>                        Default: 12345
  > <br>  -v, --version         show program's version number and exit
  > <br>  --verbose             Verbose output. Choose to enable verbose running
  > <br>                        log_handler.
  > <br>  -h                    print brief introduction for frequently-used options.
  > <br>  --help                print verbose introduction for all options.