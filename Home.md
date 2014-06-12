## InSiDeR -- usage and parameters

![parameters explained](https://github.com/UppsalaGenomeCenter/InSiDeR/raw/master/wiki/insider_wiki_s.jpg)

### Usage:
    ./insider.pl [options] --help -i -o -offset -minp -mins -minc --silent

### Parameters:
    -i      InSiDeR input file (SAM format).

    -o      Output file for InSiDeR results.

    -offset Offest between left-end and right-end soft clipped alignments in
            host genome, used when searching for insertion sites (default=10).

    -minp   Minimum number of soft clipped reads starting at the exact same
            position in the insertion site peak. This number of reads is
            required for both the left-end and right-end alignments (default=3).

    -mins   Minimum number soft clipped reads starting at the exact same
            position in the insertion site peak, when taking both left-end
            and right-end alignments into account (default=10).

    -minc   Minimum number of soft clipped bases required for a read to be
            considered in the InSiDeR analysis (default=20).

    --silent Do not print status to stdout.


## InSiDeR -- example run
To try InSiDeR, download the InSiDeR code and the example SAM file [example.tar.gz](https://export.uppmax.uu.se/b2010015/files/insider/example.tar.gz).

Execute the following command:
`./insider.pl -i example.sam -o out.txt`

The SAM file contains reads from a mouse neural stem cell line infected with RCAS-GFP control viruses ([Swartling et al.,2012](http://www.ncbi.nlm.nih.gov/pubmed/22624711)). Sequencing libraries were prepared by hybridization capture targeting the RCAS-GFP integration sites. The libraries were sequenced on an Ion Torrent PGM system (400bp read lengths). Reads were aligned to the mouse reference sequence (mm9) using the T-Map algorithm. 

## InSiDeR -- output format
InSiDeR reports the genomic coordinates for insertion sites. Below are the results from the example run: 

`[ameur@milou-b insider]$ cat out.txt 
chr13	41598641	41598649	101	83
chr15	64142107	64142112	4	6
[ameur@milou-b insider]$ `


`chr13   41598641        41598649        101     83`

`chr15   64142107        64142112        4       6`

Each row corresponds to a predicted integration event. Columns 1,2 and 3 contains the range where in the prediction integration was detected. Columns 4 and 5 contains information on the number of left-end and right-end alignments for the integration event.  