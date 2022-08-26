#Retrieval of Sequences
To print accession numbers on a file to upload to batch- Entrez We created a python script named seq1.py in giraffe analysis folder This code generated the accession numbers, the challenge was it had a white space in it for every accession number outputted

`seq = 596685`

`Start="LT"`

`for i in range (596685,598170):`

    `print (Start,i)`

To remove the whitespace in the accession numbers The following code was used on bash

`$ seq1.py | sed -r 's/\s+//g' > sequences1 `

Sequences1 was then uploaded to batch Entrez for retrieval of sequences, the sequences were the downloaded from NCBI. 20 sequences were downloaded for each species/sub-species in the dataset To get the downloaded sequences into one file the following code was run

  `$ cat *.fasta >> giraffe.fasta`

To confirm that we had 180 sequences the following code was used

  `grep -c "^>" giraffe.fasta`


## TREE ANALYSES
* The goal was to use whatever tools has been used in the paper to recreate the results they had, but for most tools listed from the paper in the tree analyses section we had challenges using them.
### EXAMPLES
1. Using of BEAST for Bayesian phylogenies inference -
BEAST required the use of beagle in the local machine, installing beagle was challenge because when we run `make test` the test failed showing that installation of beagle was not successful.
>  BEAGLE is a high-performance library that can perform the core calculations at the heart of most Bayesian and Maximum Likelihood phylogenetics package.

Because the challenge was beagle in the command-line we opted to install the windows version of BEAST but this still had its own challenges because the program could not run without beagle, installing beagle on windows was also not successful.
As a result we opted to use a web portal that could run the analyses on HPC- CIPRES science gateway.
CIPRES Science Gateway- The CIPRES Science Gateway (CSG) provides browser-based access to computationally demanding phylogenetic codes run on large HPC resources. 
