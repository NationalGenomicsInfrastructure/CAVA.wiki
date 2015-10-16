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

The example file contains PacBio reads spanning the BCR-ABL1 fusion gene from [Cavelier et al., 2015](http://www.biomedcentral.com/1471-2407/15/45). This sample contains two TKI resistance mutations BCR-ABL1 gene, T315I and F359C. To investigate these mutations, we first need to extract query sequences. Here we do this by adding +-20bp bases surrounding each mutation:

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
  1: mutation sequence
  2: number reference reads, forward
  3: number alternative reads, forward
  4: number other reads, forward
  5: frequency of alternative reads, forward
  6: number reference reads, reverse complement
  7: number alternative reads, reverse complement
  8: number other reads, reverse complement
  9: frequency of alternative reads, reverse complement
 10: number reference reads, total
 11: number alternative reads, total
 12: number other reads, total
 13: frequency of alternative reads, total
```
The results show that T315 is found at a frequency of 57.2%, and F359C is present at 2.2%. 

To analyze the reads in more detail, instead run the cava command using the -d flag. This will produce more detailed output on the format:
```
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/17323/ccs  TCCCGTAGGTCATGAACTCAATGATGATATAGAACGGGGGC alt_rev 0
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/134509/ccs TCCCGTAGGTCATGAACTCAGTGATGATATAGAACGGGGGC ref_rev 0
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/145302/ccs GCCCCCGTTCTATATCATCACTGAGTTCATGACCTACGGGA ref_fwd 0
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/52008/ccs  TCCCGTAGGTCATGAACTCAATGATGATATAGAACGGGGGC alt_rev 0
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/138784/ccs TCCCGTAGGTCATGAACTCAGTGATGATATAGAACGGGGGC ref_rev 0
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/126326/ccs TCCCGTAGGTCATGAACTCAATGATGATATAGAACGGGGGC alt_rev 0
m131106_074947_42203_c100596652550000001823108505221466_s1_p0/128179/ccs GCCCCCGTTCTATATCATCACTGAGTTCATGACCTACGGGA ref_fwd 0
...
```
Every matching read is represented by a line in this detailed output format and 4 columns:
```
  1: read ID (taken from header in FASTA file)
  2: matching sequence within read (match to query sequence)
  3: match type (reference fwd/rev, or alternative fwd/rev)
  4: number of single base mismatches when comparing read sequence to query sequence
```
By producing this detailed file format for both T315I and F359C it is simple to study the clonal composition of mutations within each read, just by matching read IDs from both files. 

 
