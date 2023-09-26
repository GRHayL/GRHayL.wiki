Authors: Samuel Cupp, Leo Werneck, and Zach Etienne

### Required and recommended citations:
* **(Required)** GRHayL (TBD)
* **(Recommended)** Etienne, Z. B., Paschalidis, V., Haas R., Mösta P., and Shapiro, S. L. IllinoisGRMHD: an open-source, user-friendly GRMHD code for dynamical spacetimes. Class. Quantum Grav. 32 (2015) 175009. ([arxiv:1501.07276](http://arxiv.org/abs/1501.07276)).

In addition, citation of the papers associated with the specific method are also recommended.

# Introduction

The `Con2Prim` gem provides a variety of conservative-to-primitive routines for both hybrid and tabulated equation of state. There is no (known) closed-form solution that allows for directly computing the primitive variables from the conservative variables, so this inversion must be done numerically using an iterative solver. Here we briefly describe the provided Con2Prim methods and link to the function documentation pages.

# Simple Hybrid EOS

The routines provided for the hybrid (a.k.a. piecewise polytrope) equation of state are given in the table below.

| Method                    | Function Name                       | Method Paper |
|:-------------------------:|:-----------------------------------:|:------------:|
| Noble2D                   | [[ghl_Noble2D]]                     | [Noble _et al._ (2006)](https://arxiv.org/abs/astro-ph/0512420) |
| Noble1D with entropy      | [[ghl_Noble1D_entropy]]             | [Noble _et al._ (2009)](https://arxiv.org/abs/0808.3140) |
| Font1D                    | [[ghl_Font1D]]                      | [Font _et al._ (2000)](https://arxiv.org/abs/gr-qc/9811015) |
| Palenzuela1D              | [[ghl_hybrid_Palenzuela1D_energy]]  | [Palenzuela _et al._ (2015)](https://arxiv.org/abs/1505.01607) |
| Palenzuela1D with entropy | [[ghl_hybrid_Palenzuela1D_entropy]] | [Werneck _et al._ (2023)](https://arxiv.org/abs/2208.14487) |

The `simple` EOS can also use all these methods **except** for Font1D which assumes that there's a split between cold and thermal parts.

# Tabulated EOS

The routines provided for the hybrid (a.k.a. piecewise polytrope) equation of state are given in the table below.

| Method                    | Function Name                       | Method Paper |
|:-------------------------:|:-----------------------------------:|:------------:|
| Newman1D                  | [[ghl_Newman1D_energy]]             | [Newman & Hamlin (2014)](https://epubs.siam.org/doi/10.1137/140956749) |
| Newman1D with entropy     | [[ghl_Newman1D_entropy]]            | [Werneck _et al._ (2023)](https://arxiv.org/abs/2208.14487) |
| Palenzuela1D              | [[ghl_hybrid_Palenzuela1D_energy]]  | [Palenzuela _et al._ (2015)](https://arxiv.org/abs/1505.01607) |
| Palenzuela1D with entropy | [[ghl_hybrid_Palenzuela1D_entropy]] | [Werneck _et al._ (2023)](https://arxiv.org/abs/2208.14487) |