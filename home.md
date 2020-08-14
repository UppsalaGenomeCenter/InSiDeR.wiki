## Insider -- Usage and parameters

![parameters explained](https://github.com/UppsalaGenomeCenter/insider/raw/master/wiki/insider_wiki_s.jpg)

### Usage:
    ./insider.pl [options] --help -i -o -ots -offset -minp -mins -minc --silent

### Parameters:
    -i      Insider input file (SAM format).

    -o      Output file for Insider results.

    -ots    Set this flag for analysis of CRISPR-Cas9 cleavage sites in 
            off-target sequencing (OTS) data.

    -offset Offset between left-end and right-end soft clipped alignments in
            host genome, used when searching for insertion sites (default=10).

    -minp   Minimum number of soft clipped reads starting at the exact same
            position in the insertion site peak. This number of reads is
            required for both the left-end and right-end alignments (default=3).

    -mins   Minimum number soft clipped reads starting at the exact same
            position in the insertion site peak, when taking both left-end
            and right-end alignments into account (default=10).

    -minc   Minimum number of soft clipped bases required for a read to be
            considered in the Insider analysis (default=20).

    --silent Do not print status to stdout.


### How to run Insider 
In this example, we will use Insider for detection of CRISPR-Cas9 off-target sites in the human genome. The data was generated using the Nano-OTS protocol presented in [this study](https://doi.org/10.1101/2020.02.09.940486).
 
First, download the Insider perl code using the following command:

   `git clone https://github.com/UppsalaGenomeCenter/insider.git`

and the example SAM file [example.tar.gz](https://export.uppmax.uu.se/b2010015/files/insider/example.tar.gz).

Unpack the example file and execute the following command:


    ./insider.pl -i example.sam -o out.txt

The example SAM file contains reads from a mouse neural stem cell line infected with RCAS-GFP control viruses ([Swartling et al.,2012](http://www.ncbi.nlm.nih.gov/pubmed/22624711)). Sequencing libraries were prepared by hybridization capture targeting the RCAS-GFP integration sites. The libraries were sequenced on an Ion Torrent PGM system (400bp read lengths). Reads were aligned to the mouse reference sequence (mm9) using the T-Map algorithm. 

### Output format
Insider reports the genomic coordinates for insertion sites.

```
chr13	41598641	41598649	101	83
chr15	64142107	64142112	4	6
```

Each row corresponds to a predicted integration event. Columns 1,2 and 3 contains the range where in the prediction integration was detected. Columns 4 and 5 contains information on the number of left-end and right-end alignments for the integration event.

