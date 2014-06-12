Welcome to the InSiDeR wiki!

## InSiDeR parameters

![parameters explained](https://github.com/UppsalaGenomeCenter/InSiDeR/raw/master/wiki/insider_wiki_s.jpg)

Usage:
    ./insider.pl [options] --help -i -o -offset -minp -mins -minc --silent

[ameur@milou-b insider]$ ./insider.pl --help
Usage:
    ./insider.pl [options] --help -i -o -offset -minp -mins -minc --silent

Options:
    [REQUIRED]
    -i      InSiDeR input file (SAM format).

    -o      Output file for InSiDeR results.

    [OPTIONAL]
    -offset Offest between left-end and right-end soft clipped alignments in
            host genome, used when searching for insertion sites (default
            10).

    -minp   Minimum number of soft clipped reads starting at the exact same
            position in the insertion site peak. This number of reads is
            required for both the left-end and right-end alignments.
            (default=3).

    -mins   Minimum number soft clipped reads starting at the exact same
            position in the insertion site peak, when taking both left-end
            and right-end alignments into account (default=10).

    -minc   Minimum number of soft clipped bases required for a read to be
            considered in the InSiDeR analysis (default=20).

    --silent Do not print status to stdout.

Usage:
    ./insider.pl [options] --help -i -o -offset -minp -mins -minc --silent

[ameur@milou-b insider]$ ./insider.pl --help
Usage:
    ./insider.pl [options] --help -i -o -offset -minp -mins -minc --silent

Options:
    [REQUIRED]
    -i      InSiDeR input file (SAM format).

    -o      Output file for InSiDeR results.

    [OPTIONAL]
    -offset Offest between left-end and right-end soft clipped alignments in
            host genome, used when searching for insertion sites (default
            10).

    -minp   Minimum number of soft clipped reads starting at the exact same
            position in the insertion site peak. This number of reads is
            required for both the left-end and right-end alignments.
            (default=3).

    -mins   Minimum number soft clipped reads starting at the exact same
            position in the insertion site peak, when taking both left-end
            and right-end alignments into account (default=10).

    -minc   Minimum number of soft clipped bases required for a read to be
            considered in the InSiDeR analysis (default=20).

    --silent Do not print status to stdout.




Parameters:

## InSiDeR example

`./insider.pl -i example.sam -o out.txt`