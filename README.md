---
author: Huw A. Ogilvie
title: StarBEAST2 v1.0.0 tutorial
subtitle: Estimating species trees using StarBEAST2
beastversion_tutorial: 2.7.x
workflow: Basic workflow
status: current
keywords:
- multispecies coalescent
- species tree
- molecular clock
- relaxed clock
packages:
- StarBEAST2
domains:
- macroevolution
- population genetics
---


# Background

StarBEAST2 is a Bayesian implementation of the multispecies coalescent (MSC)
that jointly infers gene and species trees directly from multiple sequence alignments.
Trees inferred using this method contain not only topological relationships, but
also estimates of species divergences times and gene coalescence times. Such trees
are therefore often described as _time trees_.

This tutorial walks through through how to set up three kinds of species
tree analyses using StarBEAST2. The first is basic species tree reconstruction using
a strict nuclear clock rate.  The second is a relaxed clock analysis where a separate
molecular clock rate is estimated for each species branch. The third is a
_total evidence_ analysis where the times and rates and jointly estimated by integrating
fossil data into the model.

This tutorial is identical to the tutorial hosted [here](https://github.com/genomescale/starbeast2/releases/tag/v1.0.0).