## How BiG-SCAPE Cluster works, in a nutshell

BiG-SCAPE 2 can be run in 3 [workflows](BiG-SCAPE-Workflows): [Cluster](BiG-SCAPE-Workflows#big-scape-cluster), 
[Query](BiG-SCAPE-Workflows#big-scape-query), and [Benchmark](BiG-SCAPE-Workflows#big-scape-benchmark).

`bigscape cluster` performs clustering of BGCs into GCFs. This is the equivalent of running BiG-SCAPE 1’s 
bigscape.py. With `bigscape query` you can search for BGCs that show similarity to a user provided query 
BGC/.gbk, and `bigscape benchmark` compares the results of a BiG-SCAPE 2 Cluster mode run, BiG-SCAPE 1 
run or [BiG-SLiCE](https://github.com/medema-group/bigslice) run against a user-provided set 
of BGC <-> GCF assignments.

BiG-SCAPE Cluster reads BGC information stored in [antiSMASH](https://antismash.secondarymetabolites.org) 
processed GenBank files, and uses a phmm([profile hidden Markov Models](https://www.ebi.ac.uk/training/online/courses/pfam-creating-protein-families/what-are-profile-hidden-markov-models-hmms/)) database (commonly, [Pfam](http://pfam.xfam.org/)) database 
and `hmmscan` from the [HMMER](http://hmmer.org/) suite to predict protein protein domains in each sequence, 
thus summarizing each BGC as a linear set of protein domains. BGCs can be grouped in bins by their given 
[antiSMASH class/category](https://docs.antismash.secondarymetabolites.org/glossary/#protocluster-types), 
or grouped into a single mixed bin (by using --mix). For every pair of BGCs in the bin, the pair is first 
aligned (based on a user-defined alignment mode) which allows the [region to compare](Defining_the_comparable_region) 
to be defined. Then, the pairwise [distance](Distance_Calculation) between the pair of BGCs is calculated as the 
weighted combination of the Jaccard, Adjacency Index (AI) and Domain Sequence Similarity (DSS) indices 
(more detail [here](Distance_Calculation#Weight_Distribution)). A cutoff is then applied to these distance 
values, and clustering with [Affinity propagation](http://www.psi.toronto.edu/affinitypropagation/faq.html) is 
applied to generate Gene Cluster Families (GCFs). BiG-SCAPE 2 also allows more than one cutoff to be provided 
per run, in which case a set of GCFs will be generated for each cutoff.

Learn more about the BiG-SCAPE modes and options with python `bigscape.py --help`, the [tutorials](Tutorials) or by reading through this wiki. We suggest going through this wiki in the following order:

- [Installing and Running BiG-SCAPE](Installing-and-Running-BiG-SCAPE)
- [BiG-SCAPE Workflows](BiG-SCAPE-Workflows)
- [SQLite Database](SQLite-Database)
- [MIBiG & References](MIBiG-&-References)
- [antiSMASH Record Types](antiSMASH-Record-Types)
- [BiG-SCAPE Classes](BiG-SCAPE-Classes)
- [Domain Detection](Domain-Detection)
- [Defining the Comparable Region](Defining-the-Comparable-Region)
- [Distance Calculation](Distance-Calculation)
- [GCF Calling](GCF-Calling)
- [Config File](Config-File)
- [Parameters](Parameters)
- [Tutorials](Tutorials)
- [Changelog](Changelog)


