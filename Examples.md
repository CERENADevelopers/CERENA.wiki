## Simulation results for the JAK-STAT signaling pathway

![Schematic of the JAK-STAT pathway](https://github.com/CERENADevelopers/CERENA/raw/gh-pages/images/Jak_simulation_result.png)

Schematic of the simpliﬁed JAK-STAT signaling pathway [1].
Upon activation, the Epo receptor triggers the phosphorylation of cytoplasmic STAT followed by dimerization and translocation of phosphorylated STAT into the nucleus.

The intermediate states npSTAT1 to npSTAT5 are used to model the delayed export of STAT from the nucleus.

CERENA can be used to describe the dynamics of JAK-STAT signaling pathway and proved to be more efficient than other packages/implementations.

[1] _Raue A, Kreutz C, Maiwald T, Bachmann J, Schilling M, Klingm¨uller U, et al. Structural and practical_
_identiﬁability analysis of partially observed dynamical models by exploiting the proﬁle likelihood. Bioinf._
_2009 May;25(25):1923–1929._


***


## The three-stage gene expression model

![Three-stage gene expression model](https://github.com/CERENADevelopers/CERENA/raw/gh-pages/images/3_stages_gene_model.png)

The three-stage gene expression model [2] is extended by a feedback loop to introduce a nonlinearity.  

This model includes a gene with a promotor switching between on- and off-states. 
Transcription of mRNA takes place if the promotor is in the on-state, and the transcribed mRNA can be translated into protein.

The model also incorporates a protein-induced activation of the promoter which establishes a positive feedback
loop.

This process was implemented and simulated in CERENA and yielded results which agree well with the
reference solution.

[2] _Shahrezaei V, Swain PS. Analytical distributions for stochastic gene expression. Proc Natl Acad Sci_
_USA. 2008 Nov;105(45):17256–17261._
