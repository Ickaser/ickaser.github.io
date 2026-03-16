---
layout: archive
title: "Research Interests"
permalink: /research-interests/
author_profile: true
redirect_from:
  - /research
---

<style type="text/css">
  .image-left {
    display: block;
    margin-left: auto;
    margin-right: auto;
    float: right;
  }
</style>

# Research Background
Lyophilization, better known as freeze drying, is an increasingly common step in development and manufacture of pharmaceuticals—in the last two decades, annual FDA approvals of new lyophilized drug products have [increased threefold](https://pharmahub.org/resources/1118/download/LyoHUB_2024_Annual_Report_DIGITAL_22Mar2024a.pdf). 
Many biologically-derived treatments have a naturally short lifetime in the aqueous state. In a lyophilized solid state, their shelf life can be months or years without refrigeration, in contrast to the ultracold conditions used to ship and store COVID-19 mRNA vaccines. However, lyophilization is a batch process that takes as much as two weeks, hampering both cost and throughput. Process models for lyophilization mitigate this tradeoff by maximizing drying rate within temperature limits.

My experience, both at Purdue and during my Fulbright grant at the Politecnico di Torino in Italy, is in developing and refining new physics-based models, building on the (40-year-old) state-of-the-art model for temperature in a vial during lyophilization. Though my passion lies especially in theory and computational research, models are most useful when they predict reality, so I have gathered, interpreted, and analyzed experimental data to assess model validity. This is true for both my work on experimentally-backed models for microwave heating and rarefied flow in lyophilized porous structures. With that background, I am equipped to bring together experiment, theory, and simulation for the “AI-enabled pharmaceutical innovation” called for by a recent [accord on US pharmaceutical manufacturing.](https://younginstitute.research.purdue.edu/collaborative-accord/)

![Schematic of typical process model for pharmaceutical lyophilization.](../images/2DVial_conv.png)

# Proposed Future Directions
## Emphasis 1: open source models with novice-friendly interfaces
![](../images/gui_window.png){: .image-left}
Experience (including mine) shows that code is essentially useless without good documentation and tutorials. Similarly, new science is most useful to industry when it does not take an expert to digest. My experience maintaining an industrially-relevant Python [library for lyophilization process design](https://lyopronto.geddes.rcac.purdue.edu) confirms that this does not happen automatically. Models need to have a simple, accessible interface (like a web GUI or mobile app) to see adoption outside expert communities, and these interfaces need ongoing maintenance. By creating and maintaining these interfaces, my research group will make models (both the equations and the code) accessible to industry, as well as to colleagues in other academic units. In contrast to previous efforts in the field of lyophilization, we will draw on software engineering best practices (like unit testing and continuous integration) to ensure models and their interfaces are reliable and maintainable. A first case will be developing an interactive application for microwave-assisted lyophilization, then using it to develop and showcase a new design space analogous to what is used for conventional lyophilization. Test suites ensure model implementations remain reliable and maintainable, justifying their use in the regulatory approval processes which shape the pharmaceutical industry.
## Emphasis 2: end-to-end model for mass transfer in lyophilization
The mass transfer resistance of the partially-dried product is key to understanding the drying rate and therefore duration of lyophilization. The state of the art model for conventional lyophilization empirically describes this resistance with three empirical parameters that are known to depend on virtually every aspect of the process, from formulation composition to freezing and even the drying conditions themselves. This limits the usefulness of tabulated parameter values, and since each measurement of mass transfer resistance requires a full lyophilization cycle, process development can easily become very material-intensive and time-consuming.
Part of my PhD work has been directed towards predicting the mass transfer resistance for lyophilization without requiring a new lyophilization cycle each time. This problem requires robust understanding of ice crystal nucleation and growth during freezing, mechanical behavior of porous product structures as ice crystals sublimate away, and rarefied vapor flow through porous structures—topics which have begun to get answers in scientific literature, but which will take probably years more of interdisciplinary effort to assemble into a coherent, generalizable model for lyophilization. My lab will work toward this goal, developing experimental expertise (such as in pore visualization), computational simulations (for porous flow), and collaborations with experts in neighboring fields (such as thermodynamics of crystallization and freezing). 

## Emphasis 3: expand to new and other drying technologies
As highlighted by the [Lyo2040 technology roadmap](https://www.lyoroadmap.org/), there are a variety of emerging drying technologies which address the weaknesses of traditional lyophilization, such as spray drying, spray freeze drying, microwave-assisted lyophilization, and “lyo beads”. The relevant mechanisms of heat and mass transfer differ from one process to another, and from a physics perspective each involves some unique phenomena (such as spray atomization or the microwave electromagnetism), but all of these techniques fundamentally deal with removing water from a temperature-sensitive aqueous solution. In this, the lessons learned from one drying approach may be useful to another—particularly as regards technology development and regulatory approval. My lab will work towards developing models with a unified framework for understanding these processes, not only in mathematical notation but numerical implementation, facilitating head-to-head evaluation of which methods might be most suitable for a new drug product, given some preliminary low-cost measurements (such as freeze-drying microscopy and direct scanning calorimetry). 
