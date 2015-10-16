## CAVA -- Usage and parameters

### Usage:
./cava.pl [options] --help -f -m -max_mm -d -h_off --silent 
### Parameters:
    -f      FASTA formatted file containing reads.

    -m      Mutation string to use for screening FASTA file.

    -max_mm Maximum number of mismatches allowed in mutation string (default
            = 5).

    -d      Print detailed matching info for each read (default = no).

    -h_off  If set, use of hash tables is reduced in the matching. This
            slows down the program but reduces memory consumption (default =
            hash on).

### Example run
To try CAVA, download the CAVA perl code:

   `git clone https://github.com/NationalGenomicsInfrastructure/CAVA.git`

Next, unpack the example file: 

 `gunzip bcr-abl1_testdata_reads_of_insert_filtered.fasta.gz`

The example file contains PacBio reads spanning the BCR-ABL1 fusion gene from the study [Cavelier et al., 2015](http://www.biomedcentral.com/1471-2407/15/45). This particular sample contains two TKI resistance mutations in the BCR-ABL1 gene T315I and F359C. To investigate these mutations, we first need to construct query sequences that represents the two mutations. Here we do this by adding +-20bp bases surrounding the mutation positions:

 `T315I: GCCCCCGTTCTATATCATCA[C/T]TGAGTTCATGACCTACGGGA`

 `F359C: GTACCTGGAGAAGAAAAACT[T/G]CATCCACAGAGATCTTGCTG` 

Now, we can run CAVA on these mutations:

 `./cava.pl -f bcr-abl1_testdata_reads_of_insert_filtered.fasta -m GCCCCCGTTCTATATCATCA[C/T]TGAGTTCATGACCTACGGGA #T315I`

 `./cava.pl -f bcr-abl1_testdata_reads_of_insert_filtered.fasta -m GTACCTGGAGAAGAAAAACT[T/G]CATCCACAGAGATCTTGCTG #F359C`


### Output format
The two runs above gives the following results:
```
GCCCCCGTTCTATATCATCA[C/T]TGAGTTCATGACCTACGGGA 2800 3741 1  0.571843472944054  2965 3964 0  0.57208832443354   5765  7705 1  0.57196941578205
GTACCTGGAGAAGAAAAACT[T/G]CATCCACAGAGATCTTGCTG 5742 119  15 0.0202518720217835 6062 144  17 0.0231399646472762 11804 263  32 0.0217373336639392
```
There are 13 columns in the output:
```
- col1: mutation sequence
- col2: number reference reads, forward
- col3: number alternative reads, forward
- col4: number other reads, forward
- col5: frequency of alternative reads, forward
- col6: number reference reads, reverse complement
- col7: number alternative reads, reverse complement
- col8: number other reads, reverse complement
- col9: frequency of alternative reads, reverse complement
- col10: number reference reads, total
- col11: number alternative reads, total
- col12: number other reads, total
- col13: frequency of alternative reads, total
```
In the above example T315 is found at a frequency of 57.2%, while F359C is present at a frequency of 2.2%. 

To analyze the reads in more detail, for example to study the clonal distribution of mutations instead run the cava command using the -d flag. This will produce more detailed output on the format:

 
