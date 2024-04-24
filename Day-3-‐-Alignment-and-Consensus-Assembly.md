
## Day 3 Alignment

FIRST STEP Open `Ubuntu` or `WSL` and type + hit enter:

```
cd $HOME/omics_workshop && conda activate omics_workshop
```

**Note** the following commands oftentimes use `\` to dictate a multi-line file. You do **NOT** have to use it for the manual typing of the command. It is simply there for presentation purposes. For example, after writing (then hit **Enter/Return**)

```
echo \
"hello \
world"
```

is the same as:

```
echo "hello world"
```

### Short (Illumina) Reads

For paired-end, short reads we recommend Bowtie2, as it has shown to provide more efficient and accurate results over other aligners for a laptop deployment environment

#### Building an index

The first thing we have to do is make a directory of indices that allow a faster lookup of our reference during the alignment process. This is a Bowtie2 specific need. Please be aware that the time it takes to build your indices is directly related to the size of the reference FASTA file you're aligning against. 

Expected Runtime: 2 minutes

```
REFERENCE=references/test.fasta.gz
mkdir -p alignment/test_indices/
bowtie2-build $REFERENCE alignment/test_indices/test_indices
```

- `REFERENCE=references/test.fasta.gz` We assign an environmental variable for readability. You can also just write the exact path in the position for the command but for presentation purposes we are performing it this way. 
- `mkdir` Let's make the output directory for the indices
- `bowtie2-build` The primary command to build your indices
- `$REFERENCE` The environmental variable we made in the previous line that equals: `references/test.fasta.gz`
- `alignment/test_indices/test_indices` The positional output directory name

#### Running Bowtie2 to generate a BAM (alignment) file

Expected Runtime: 1 minute

Let us make sure we assign some environment variables for readability. This is not required if you want to put the file paths directly into the arguments

```

INDEX=alignment/test_indices/test_indices
READS1=fastq/miseq_reads_R1.fastq.gz
READS2=fastq/miseq_reads_R2.fastq.gz



bowtie2 \
    -x $INDEX \
    -1 $READS1 -2 $READS2 \
    | samtools sort | samtools view -b -h -o alignment/miseq.bam
```



- `-x` We made the $INDEX files in an earlier step. This allows us to have a "faster lookup" for the alignment process
- `-1` & `-2` Are the paired-end reads were aligning against. If it was single-end reads, then we would write `-U` instead.
- `| samtools view` We pipe the sort to `view` which is a subcommand that lets use either view or convert formats of our alignments. 
- `-o` Specify the output filename, in this case, the `miseq.sam` file
- `-h`  We want to include the header (metadata of the alignment)
- `-b` Convert the SAM output to BAM format (compressed SAM, can be many magnitudes smaller in size)


Your console/terminal should look something like this 

======================================================================

(**DO NOT TYPE THIS**):

```
39007 reads; of these:
  39007 (100.00%) were paired; of these:
    37666 (96.56%) aligned concordantly 0 times
    1225 (3.14%) aligned concordantly exactly 1 time
    116 (0.30%) aligned concordantly >1 times
    ----
    37666 pairs aligned concordantly 0 times; of these:
      32862 (87.25%) aligned discordantly 1 time
    ----
    4804 pairs aligned 0 times concordantly or discordantly; of these:
      9608 mates make up the pairs; of these:
        7244 (75.40%) aligned 0 times
        606 (6.31%) aligned exactly 1 time
        1758 (18.30%) aligned >1 times
90.71% overall alignment rate

```
======================================================================

Here, we can see that ~90.7% of all reads aligned at some point with some other stats sprinkled in there. 


### Viewing your BAM file

In the previous steps, we piped the output of our aligners and another samtools command into a final `samtools view...` which allowed us to convert the output into a compressed version (BAM) of the standard alignment output, SAM. In order to view the BAM file, we can simply run: 


```
samtools view  alignment/miseq.bam   | head
```

- `view` subcommand to view the content of whatever file in the position index
- `head` a command we pipe to just peak at the top of the file, which follows the `|` command as `samtools view` by default will output to stdout/stderr (your terminal).

Notice how we removed the `-b` parameter, which indicated that we wanted to convert the standard SAM output that is human-readable into the compressed BAM format. Notice how I ran `head` to only get the top 10 lines from the file by default. You can remove the `| head` (we will do this next step) to see the entire file. Be aware that alignment files are typically massive decompressed in most metagenomics samples, reaching 10's of GBs in size in some cases. 


Now, let's do something similar to the final step in the alignment pipe command because we want to make the file permanently viewable. That is, we want to remove the dependence on using `samtools view` everytime we want to look at the file. We tweak a small amount of code & instead run (to make a SAM file):

```
samtools view -h alignment/miseq.bam -o alignment/miseq.sam
```

- `-o` Specify the output filename, in this case, the `miseq.sam` file
- `view` Subcommand to view the content of whatever file in the position index
- `-h`  We want to include the header (metadata of the alignment)




### Long (ONT) Reads.

Expected Runtime: 1 minute

#### Running Minimap2 to generate a BAM (alignment) file

For single-end, long reads we recommend Minimap2, as it has shown to provide more efficient and accurate results over other aligners for a laptop deployment environment

```

READS=fastq/ont_reads.fastq.gz
REFERENCE=references/test.fasta.gz

minimap2 \
     -x map-ont \
    $REFERENCE \
    $READS \
    -L -a | samtools sort | samtools view -b -h -o alignment/ont.bam  

```

- `-x map-ont` Specifies that we want minimap2 to assume that the data is `ont` data. 
- `$REFERENCE` A few lines above, we define our environment variable: FASTA file. This is positional and pefore the read positions
- `$READS` The list of READS we want to align. In our case, it is the example ONT reads we've been looking at
- `-L` Use CIGAR ops. Unimportant for explanation but useful for downstream steps
- `-a` Output in the SAM format (standard alignment format)
- `| samtools sort` We go ahead and output the stdout from the alignment algorithm to samtools to sort on position and reference found.
- `| samtools view` We pipe the sort to `view` which is a subcommand that lets use either view or convert formats of our alignments. 
- `-o` Specify the output filename, in this case, the `miseq.sam` file
- `-h`  We want to include the header (metadata of the alignment)
- `-b` Convert the SAM output to BAM format (compressed SAM, can be many magnitudes smaller in size)

Expected command lint stdout/stderr 

======================================================================

(**DO NOT TYPE THIS**)

```
[M::mm_idx_gen::0.867*1.23] collected minimizers
[M::mm_idx_gen::1.105*1.61] sorted minimizers
[M::main::1.105*1.61] loaded/built the index for 38 target sequence(s)
[M::mm_mapopt_update::1.229*1.55] mid_occ = 31
[M::mm_idx_stat] kmer size: 15; skip: 10; is_hpc: 0; #seq: 38
[M::mm_idx_stat::1.309*1.51] distinct minimizers: 8386701 (66.12% are singletons); average occurrences: 1.514; average spacing: 5.345; total length: 67856416
[M::worker_pipeline::3.033*2.28] mapped 3000 sequences
[M::main] Version: 2.26-r1175
[M::main] CMD: minimap2 -x map-ont -L -a references/test.fasta.gz fastq/ont_reads.fastq.gz
[M::main] Real time: 3.055 sec; CPU: 6.930 sec; Peak RSS: 0.709 GB
```
======================================================================

## Get general alignment statistics

```
samtools flagstat alignment/miseq.bam
```

You should get output that looks like:

======================================================================

(**DO NOT TYPE THIS**)

```
78014 + 0 in total (QC-passed reads + QC-failed reads)
78014 + 0 primary
0 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
70770 + 0 mapped (90.71% : N/A)
70770 + 0 primary mapped (90.71% : N/A)
78014 + 0 paired in sequencing
39007 + 0 read1
39007 + 0 read2
2682 + 0 properly paired (3.44% : N/A)
70694 + 0 with itself and mate mapped
76 + 0 singletons (0.10% : N/A)
4 + 0 with mate mapped to a different chr
2 + 0 with mate mapped to a different chr (mapQ>=5)
```

======================================================================




## Get general Coverage Stats for your alignments

```
samtools coverage alignment/miseq.bam
```

Expected output 

======================================================================

(**DO NOT TYPE THIS**)

```
#rname  startpos        endpos  numreads        covbases        coverage        meandepth       meanbaseq       meanmapq
Respiratory_syncytial_virus_A   1       15191   152     14824   97.5841 3.01178 32.5    42
Staphylococcus_aureus_subsp._aureus_NCTC_8325   1       2821361 11173   1859975 65.9247 1.07963 33.2    41
Neisseria_gonorrhoeae_strain_TUM19854   1       2167602 8046    1400912 64.6296 1.04874 33      39.4
Pseudomonas_aeruginosa_PAO1     1       6264404 41623   5425654 86.6109 1.99994 32.6    41.4
Bacillus_subtilis_subsp._subtilis_str._168      1       4215606 9682    2098744 49.7851 0.690362        32.6    41.3
Listeria_monocytogenes_EGD-e    1       2944528 1       124     0.0042112       4.2112e-05      40      0
Salmonella_enterica_subsp._enterica_serovar_Typhimurium_str_LT2 1       4857450 47      5659    0.116501        0.00120866      40     2.57
Escherichia_coli_str._K-12_substr_MG1655        1       4641652 36      4726    0.101817        0.00104165      39.2    7.36
Limosilactobacillus_fermentum_strain_EFEL6800   1       2068538 10      1128    0.0545313       0.000602841     40      0.1
```

======================================================================

See discussion for meaning of each column for coverage.

Now, do the same for the minimap2 coverage information

```
samtools coverage alignment/ont.bam
```

======================================================================

(**DO NOT TYPE THIS**)

```
#rname  startpos        endpos  numreads        covbases        coverage        meandepth       meanbaseq       meanmapq
Staphylococcus_aureus_subsp._aureus_NCTC_8325   1       2821361 907     1629969 57.7724 0.85742 14      59.5
Pseudomonas_aeruginosa_PAO1     1       6264404 8       117273  1.87205 0.0187205       14      60
Bacillus_subtilis_subsp._subtilis_str._168      1       4215606 874     1801738 42.7397 0.555923        14      59.4
Listeria_monocytogenes_EGD-e    1       2944528 211     897089  30.4663 0.370027        14      58.4
Salmonella_enterica_subsp._enterica_serovar_Typhimurium_str_LT2 1       4857450 42      342289  7.04668 0.0738289       14      60
Escherichia_coli_str._K-12_substr_MG1655        1       4641652 134     795631  17.1411 0.189285        14      60
Limosilactobacillus_fermentum_strain_EFEL6800   1       2068538 97      514396  24.8676 0.28864 14      60
Limosilactobacillus_fermentum_strain_EFEL6800_plasmid_pLBF347   1       34793   121     34793   100     16.5382 14      59.5
Saccharomyces_cerevisiae_S288C_chromosome_I     1       230218  47      84078   36.521  0.540918        14      55.3

```
======================================================================

### Making a Histogram of our coverage

```
samtools coverage --histogram  alignment/miseq.bam -o alignment/miseq.histogram
```

It should look like this, with the command run: `less alignment/miseq.histogram`

**Hint** Use the "up" and "down" arrow keys to scroll through the file on your terminal

======================================================================

(**DO NOT TYPE THIS**)

```
Bacillus_subtilis_subsp._subtilis_str._168 (4.22Mbp)
>  51.64% │     ▅  ▄    ▇▁ ▁   ▁   ▅▂        ▃▁             █│ Number of reads: 9682
>  45.90% │▆▆▇▇ ██▇██ ▇▄██▇█▂▇▆█▃█ ██▅▇ ▃▇ ▆▂██▄▄▁▃█ ▆ ▇  ▇▇█│     (4 filtered)
>  40.16% │██████████▇████████████▇████▁██ █████████▆█▇█▃▅███│ Covered bases:   2.10Mbp
>  34.43% │███████████████████████████████▇██████████████████│ Percent covered: 49.79%
>  28.69% │██████████████████████████████████████████████████│ Mean coverage:   0.69x
>  22.95% │██████████████████████████████████████████████████│ Mean baseQ:      32.6
>  17.21% │██████████████████████████████████████████████████│ Mean mapQ:       41.3
>  11.48% │██████████████████████████████████████████████████│ 
>   5.74% │██████████████████████████████████████████████████│ Histo bin width: 84.3Kbp
>   0.00% │██████████████████████████████████████████████████│ Histo max bin:   57.379%
          1       843.1K    1.69M     2.53M     3.37M      4.22M  

Salmonella_enterica_subsp._enterica_serovar_Typhimurium_str_LT2 (4.86Mbp)
>   0.84% │        █                                         │ Number of reads: 47
>   0.75% │        █                                         │     (19 filtered)
>   0.66% │        █                                         │ Covered bases:   5.7Kbp
>   0.56% │        █                                ▇        │ Percent covered: 0.1165%
>   0.47% │▄       █ ▄                              █        │ Mean coverage:   0.00121x
>   0.38% │█▁      █ █                              █   ▁    │ Mean baseQ:      40
>   0.28% │██      █ █                              █   █    │ Mean mapQ:       2.57
>   0.19% │██▆  ▆  █ █        ▆                     █   █ ▆▆ │ 
>   0.09% │███  █ ▃█ █ ▃ ▃    █     ▃   ▃         ▃ █▃ ▃█ ██▃│ Histo bin width: 97.1Kbp
>   0.00% │███  █ ██ █ █ █    █     █   █         █ ██ ██ ███│ Histo max bin:   0.93876%
          1       971.5K    1.94M     2.91M     3.89M      4.86M  
```
======================================================================

Where are the gaps? What has a "better" breadth or depth of coverage?

### Understanding parameter adjustments with Alignment (minimap2)

What if we, instead, wanted to constrain the quality of the mapping that took place, where we only get the BEST scores available. Let's adjust the minimum mapq (mapping quality) score to 60, which equates to 

```
READS=fastq/ont_reads.fastq.gz
REFERENCE=references/test.fasta.gz

minimap2 \
     -x map-ont \
    $REFERENCE \
    $READS \
    -L -a | samtools sort | samtools view -b -h -o alignment/ont.q60.bam -q 60  && samtools coverage alignment/ont.q60.bam
```

- `| samtools sort` We go ahead and output the stdout from the alignment algorithm to samtools to sort on position and reference found.


Expected stdout/stderr 

======================================================================

(**DO NOT TYPE THIS**)

```
[M::mm_idx_gen::0.873*1.22] collected minimizers
[M::mm_idx_gen::1.110*1.60] sorted minimizers
[M::main::1.110*1.60] loaded/built the index for 38 target sequence(s)
[M::mm_mapopt_update::1.233*1.54] mid_occ = 31
[M::mm_idx_stat] kmer size: 15; skip: 10; is_hpc: 0; #seq: 38
[M::mm_idx_stat::1.316*1.50] distinct minimizers: 8386701 (66.12% are singletons); average occurrences: 1.514; average spacing: 5.345; total length: 67856416
[M::worker_pipeline::3.046*2.27] mapped 3000 sequences
[M::main] Version: 2.26-r1175
[M::main] CMD: minimap2 -x map-ont -L -a references/test.fasta.gz fastq/ont_reads.fastq.gz
[M::main] Real time: 3.069 sec; CPU: 6.940 sec; Peak RSS: 0.736 GB
```

```
#rname  startpos        endpos  numreads        covbases        coverage        meandepth       meanbaseq       meanmapq
Staphylococcus_aureus_subsp._aureus_NCTC_8325   1       2821361 897     1623800 57.5538 0.852678        14      60
Pseudomonas_aeruginosa_PAO1     1       6264404 8       117273  1.87205 0.0187205       14      60
Bacillus_subtilis_subsp._subtilis_str._168      1       4215606 861     1788953 42.4364 0.548462        14      60
Listeria_monocytogenes_EGD-e    1       2944528 201     878599  29.8384 0.361071        14      60
Salmonella_enterica_subsp._enterica_serovar_Typhimurium_str_LT2 1       4857450 42      342289  7.04668 0.0738289       14      60
Escherichia_coli_str._K-12_substr_MG1655        1       4641652 134     795631  17.1411 0.189285        14      60
Limosilactobacillus_fermentum_strain_EFEL6800   1       2068538 97      514396  24.8676 0.28864 14      60
Limosilactobacillus_fermentum_strain_EFEL6800_plasmid_pLBF347   1       34793   120     34793   100     16.5099 14      60
Saccharomyces_cerevisiae_S288C_chromosome_I     1       230218  42      84076   36.5202 0.535249        14      60

```
======================================================================


Notice that only the reads with Q60 mapq have been filtered down. The number of covbases should be lower as well as meandepth and coverage. 


#### Sorting and Indexing a BAM file for quick lookups

Let's first sort and index the ONT reads

```
samtools sort -o alignment/ont.sorted.bam alignment/ont.bam \
    && mv alignment/ont.sorted.bam alignment/ont.bam \
    && samtools index alignment/ont.bam

```

- `-o` Output filename as a sorted BAM file
- `| samtools sort` We go ahead and output the stdout from the alignment algorithm to samtools to sort on position and reference found.
- `&& mv alignment/ont.sorted.bam alignment/ont.bam` We're going to go ahead and replace the new sorted bam with the old one. This is a better file, as it allows lookups to be quicker. The sorted does not harm anything as it relates to the original BAM contents. 
- `&&  samtools index alignment/ont.bam` We run a 3rd command that indexes the `bam` file for consensus purposes

And for Miseq reads (Illumina)

```
samtools sort -o alignment/miseq.sorted.bam alignment/miseq.bam \
    && mv alignment/miseq.sorted.bam alignment/miseq.bam \
    && samtools index alignment/miseq.bam
```

You should notice a `.bai` file in the new directory. This will be used for making consensus files in the future for reference-based alignments.

## Variant-calling

What if we want to take a look at what variations are in our data relative to the reference genome we used? In order to use that, we have to use another tool called `bcftools` which can not only create these variant-called files (.vcf) but also run [assembly](#reference-based-assembly)

In order to run variant analysis, we have to type and run this command for the miseq data

Unfortunately, `bcftools` needs your FASTA file to be decompressed, so let's decompress a `.gz` file (`test.fasta.gz`)!

To do this, let's run:

```
gzip -df --keep references/test.fasta.gz
```

`gzip` is used to decompress `.gz` files, which is a common format of compression in Unix, much like `.zip` is for Windows systems. All you need to know is that `.gz` means the file is compressed and not readable by human eyes. 

Next, let's use a large command to make a variant file. Don't worry, we'll break apart each piece. 

```
mkdir -p variants

bcftools \
    mpileup \
    --fasta-ref references/test.fasta  \
    alignment/miseq.bam \
    | bcftools call -mv -Oz -o variants/miseq.bcf; 
```

Look at the contents of the command:

- `bcftools` is the primary suite of tools we can use to make our assembly
- `mpileup` is the subcommand of `bcftools` toolkit to extract variants using a reference
- `--fasta-ref` is the location of your local fasta file to get the variant comparison from
- `alignment/miseq.bam` our positional placement of the alignment file we made for the miseq reads
- `| bcftools call` is us piping the content of the `mpileup` command 
- `-m` multiallelic-caller
- `-v` Only show variants in our file
- `-O` Type of output. we specify `z` afterwards for compressed: 
  - `Output type: 'b' compressed BCF; 'u' uncompressed BCF; 'z' compressed VCF; 'v' uncompressed VCF [v]`
- `-o` output filename set to `variants/miseq.bcf`


======================================================================

**ONLY DO THIS STEP IF YOU HAVE ISSUES WITH libopenblas or gsl when trying to run bcftools**

If you experience an error with bcftools due to library issues

```
conda install -y -c conda-forge bcftools "conda-forge::blas=*=openblas" gsl=2.7=he838d99_0

```

======================================================================


Since we need to index things for a downstream step from our vcf we then need to run:

```
bcftools index -f variants/miseq.bcf; 
```

- `index` is a subcommand to index the vcf file
- `variants/miseq.bcf; ` positional input for the vcf file. An index file will be made in the same directory with the `.csi` extension.


Congrats! You made your first variant-calling file. Let's take a look at the contents:

**Hint** the output format is compressed (`.bcf` extension)! That means we need to run `gzip` to view it. If we run `-d` (decompress) and `-c` the output will go to your stdout/stderr and only in your terminal contents. It wont make a file but allows us to quickly view things if we pipe it to `less`

```
bcftools view variants/miseq.bcf  | less
```

- `-d` Decompress the bcf file (compressed vcf filename)
- `-c` Put the contents to the terminal rather than make a new file

To See contents:
======================================================================

(**DO NOT TYPE THIS**)!

```
#fileformat=VCFv4.2
##FILTER=<ID=PASS,Description="All filters passed">
##bcftoolsVersion=1.18+htslib-1.19.1
##bcftoolsCommand=mpileup --fasta-ref references/test.fasta alignment/miseq.bam
##reference=file://references/test.fasta
....
```

======================================================================


Near the top (we opened it in `less`, use `q` to quit) there is a lot of metadata. Unimportant, for the most part to use, but to downstream steps.

Let's use the down-arrows on our keyboard to scroll to the actual contents of the variant analysis, which looks like 

======================================================================

(**DO NOT TYPE THIS**):

```
...
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  alignment/miseq.bam
Staphylococcus_aureus_subsp._aureus_NCTC_8325   4580    .       G       A       10.7923 .       DP=1;SGB=-0.379885;MQ0F=0;AC=2;AN
=2;DP4=0,0,0,1;MQ=42    GT:PL   1/1:40,3,0
Staphylococcus_aureus_subsp._aureus_NCTC_8325   5229    .       C       A       10.7923 .       DP=1;SGB=-0.379885;MQ0F=0;AC=2;AN
=2;DP4=0,0,1,0;MQ=42    GT:PL   1/1:40,3,0
Staphylococcus_aureus_subsp._aureus_NCTC_8325   11300   .       G       A       10.7923 .       DP=1;SGB=-0.379885;MQ0F=0;AC=2;AN
=2;DP4=0,0,1,0;MQ=42    GT:PL   1/1:40,3,0
...
```

======================================================================

To search quickly for a piece of text, you can type `/` like if we wanted to search for position `2584777` with `/2584777`

You can see here that the `REF` and `ALT` BOTH have values, compared to other lines where **just** `REF` was present. If there is **no** `ALT` there is no variant/SNP. But if there is one then there is a variant called at that position for that reference!


## Reference-based Assembly

Now that we've created a BAM file and indexed it, we need to make a consensus (FASTA) file from this information. 


```
cat references/test.fasta | bcftools \
   consensus \
   variants/miseq.bcf > alignment/miseq.consensus.fna
```

- `cat references/test.fasta` we first output the contents of the fasta file into our terminal
- `| bcftools ` we pipe the contents to bcftools 
- `consensus` subcommand of `bcftools` to make a consensus from the upcoming information
-  `variants/miseq.bcf` positional input to set a `.vcf` file which contains all the variants that will be mapped, position-wise, to the reference FASTA.
- `> alignment/miseq.consensus.fna` Redirect the output (which would normally be on the terminal) into the consensus file

You'll get an output that states something like: `Applied <x number of> variants`

You've now made a consensus FASTA file that can be viewed in IGV 

======================================================================

(**DO NOT TYPE THIS**)!

```
Neisseria_gonorrhoeae_strain_TUM19854   983869  .       G       A       10.7923 .       DP=1;SGB=-0.379885;MQ0F=0;AC=2;AN=2;DP4=0,0,1,0;MQ=42    GT:PL   1/1:40,3,0
```
======================================================================
For example, let's look at position 983869 of Neisseria gonorrhoeae in the file ^ and in IGV

![IGV](https://github.com/jhuapl-bio/omics_workshop/blob/main/imgs/IGV_variant_ng.png)



[Day 4 - Metagenomics](Day-4-Metagenomics)



## Finding New Packages

Next, we will look into finding some additional bioinformatics tools on conda. Let's look at visualizing our bam output with `nanoplot`. This tool takes in a FASTQ file from ONT and generates QC plots for it OR we can visualize our BAM files like the alignment/miseq.bam files we made


1. First, let's install it with:
```
conda install -c bioconda nanoplot
```

2. Next, we run the command on our ont.fastq files:

```
NanoPlot -t 12 --fastq fastq/ont.fastq.gz -o plots
```

You can then take a look at the plots in the "plots" directory


