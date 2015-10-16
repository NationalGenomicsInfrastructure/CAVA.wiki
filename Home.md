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

### Output format
todo


