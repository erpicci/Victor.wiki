# Phylo library
The Phylo library is about [phylogenetic trees](https://en.wikipedia.org/wiki/Phylogenetic_tree) and [multiple sequence alignments](https://en.wikipedia.org/wiki/Multiple_sequence_alignment). For an overview and explanation of Phylo classes, please refer to the [Doxygen documentation](http://protein.bio.unipd.it/victor_doxygen/index.html). The key items in the Phylo library are the distance matrix, phylogenetic tree and multiple sequence alignment.

In order to build a distance matrix from an alignment, a distance metric must be specified. There are three available metrics:
* _Percent identity_: distance for each pair of sequences is estimated as one minus the percent identity divided by one hundred, after a global alignment is performed
* _Levensthein distance_: distance is estimated as the minimum number of substitutions (without taking in account properties of the residues, such as mutation probability)
* Feng-Doolittle distance: distance metric proposed by [Feng and Doolittle](http://www.ncbi.nlm.nih.gov/pubmed/3118049)

Phylogenetic trees can be built from a distance matrix using a clustering algorithm. There are three available clustering algorithms:
* _UPGMA_: produces a rooted tree in the form of a [cladogram](https://en.wikipedia.org/wiki/Cladogram)
* _Fitch-Margoliash_: produces an unrooted tree where distances represents relations ancestors and descendants
* _Neighbor Joining_: produces an unrooted tree similar to Fitch-Margoliash

Multiple sequence alignments can be built from set of sequences. There are two multiple sequence alignment algorithms supported:
* _Feng-Doolittle_: a mature multiple sequence alignment algorithm
* _ClustalW_: an improved version of the original [Clustal](https://en.wikipedia.org/wiki/Clustal), which uses sequence weighting, position specific gap open and extension penalties and dynamic weight matrix choice to improve quality of alignment



## Building a phylogenetic tree
**phyltree** allows to generate a phylogenetic tree from an alignment.

`phyltree --in path/to/alignment.fasta`

The behaviour of the program can be tuned with optional parameters (such as the distance metrics or the clustering algorithm). The complete documentation for these additional parameters can be viewed with

`phyltree -h`

By default, the resulting phylogenetic tree is printed on screen. For more information, see the [[Tutorial]].



## Building a multiple alignment
**fengdoolittle** is an implementation of the omonymous multiple sequence alignment algorithm. **clustalw** is a clone of the original (but now unsupported) ClustalW program, an improved version of Clustal which allows to build a multiple sequence alignment from a set of sequences using some advance features, such as position-specific gap opening and extension penalties, sequence weighting and use of different substitution matrices as the alignment procedes.

The easiest way to compute a multiple sequence alignment is by running the command:

`clustalw --in path/to/alignment.fasta -m /path/to/substitution_matrix.dat`

which will output the resulting multiple alignment on the screen. The behaviour of the alignment can be changed trhough optional paramters. For a complete reference, launch

`clustalw -h`

For a complete documentation, see the [[Tutorial]].