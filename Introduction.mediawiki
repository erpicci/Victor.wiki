* **Phylo** - Molecular **PHYLO**genesis

# Phylo
The **Phylo** package allows building and manipulating [phylogenetic trees](https://en.wikipedia.org/wiki/Phylogenetic_tree) and [multiple sequence alignments](https://en.wikipedia.org/wiki/Multiple_sequence_alignment). It relies on the _Align2_ package, with which shares the modular object oriented design. This package is written in C++11 and follows the Strategy Pattern.

[[File:https://raw.githubusercontent.com/wiki/erpicci/Victor/Phyltree.svg|thumb|upright=1.3|alt=Phylogenetic tree overview|Overview of the phylogenetic tree building process.]]

There are three main components in the packages are:
* **DistanceMatrix** - stores information about sequences and distances among them
* **PhylogeneticTree** - represents a phylogenetic tree, where leaves are sequences; there are two interchangeable types of trees: _RootedTree_ and _UnrootedTree_. It is possible to switch from the latter to the former transparently (the underling rooting technique is the _midpoint rooting_), or by manually specifying a root node. The Visitor Design Pattern is available for this tree hierarchy
* **MultipleAlignment** - a multiple sequence alignment

There are several strategies to construct each of the main components:
* **DistanceMatrixBuilder** - builds a _DistanceMatrix_ from a set of sequences:
  * _IdentityPercentage_ - estimates a distance as one minus the percent identity after a global alignment
  * _LevenshteinDistance_ - uses the [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance Levenshtein distance) metrics
  * _FengDolittleDistance_ - distance metrics proposed by [Feng and Doolittle](http://www.ncbi.nlm.nih.gov/pubmed/3118049)
* **ClusteringAlgorithm**: produces a _PhylogeneticTree_ from a _DistanceMatrix_:
  * _UPGMA_ ([Michener and Sokal](http://www.jstor.org/stable/2406046?seq=1#page_scan_tab_contents))
  * _Fitch-Margoliash_ ([Fitch and Margoliash](http://biologie-lernprogramme.de/daten/programme/js/homologer/daten/lit/fitch_phylogeny_construction.pdf))
  * _Neihbor Joining_ ([Saitou and Nei](http://mbe.oxfordjournals.org/content/4/4/406.short))
* **MultipleAlignmentAlgorithm** - produces a _MultipleAlignment_ from a set of sequences:
  * _Feng-Doolittle_ ([Feng and Doolittle](http://dna.bio.puc.cl/cardex/papersbio252/Grupo06-2013.pdf))
  * _ClustalW_ ([Thompson, Higgins and Gibson](http://nar.oxfordjournals.org/content/22/22/4673.full.pdf))

For a more detailed overview, please refer to the [[Features]] page.

[[File:Msa.svg|thumb|upright=2.8|center|alt=Multiple alignment overview|Overview of the multiple sequence alignment process.]]