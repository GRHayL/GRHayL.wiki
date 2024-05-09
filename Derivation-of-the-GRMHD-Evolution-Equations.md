## Author: Samuel Cupp

# Table of Contents
1. [Introduction](#Introduction)
2. [Deriving the stress-energy tensor](#deriving-the-stress-energy-tensor)
   1. [Solving for $F_{\alpha\beta}F^{\alpha\beta}$](#solving-for-f_alphabetafalphabeta)

# Introduction

When considering the evolution of magnetohydrodynamics in a general relativistic setting, there are generally two sets of variables that are used. These are the primitive variables

$$
\mathbf{P} = \left( \rho_0, P, v^i, B^i \right)
$$

and the conservative variables

$$
\mathbf{C} = \left( \rho_*, \tilde{\tau}, \tilde{S}_i, \tilde{B}^i \right).
$$

The primitive variables are the more 'natural' choice, and most equations are defined in terms of these variables, like expressions for the stress-energy tensor. However, evolution of $\mathbf{P}$ directly is unstable, and so a more reliable choice of evolution variables is required. This leads to the conservative variables. Evolution of $\mathbf{C}$ also has the benefit of automatically ensuring that the constraints are satisfied, but these variables come at the cost of requiring complicated reconstruction of the primitive variables. GRHayL provides functionality to facilitate the evolution of $\mathbf{C}$, and so I derive these core evolution equations here. The derivation in this document is based on the work by [Duez _et al_](https://arxiv.org/abs/astro-ph/0503420), and I have simply re-derived their results.

# Deriving the stress-energy tensor
In order to find evolution equations for the conserved quantities for the system, we start by finding a convenient form of the electromagnetic energy-momentum tensor $T_{EM}^{\mu\nu}$, which is defined as

$$
T\_{EM}^{\mu\nu} = \frac{1}{4\pi}\left( F^{\mu\lambda}F^{\nu}\_{\ \ \ \lambda} - \frac{1}{4}g^{\mu\nu}F\_{\alpha\beta}F^{\alpha\beta} \right)
$$

where $F^{\mu\nu}$ is the Faraday tensor. We want to examine this with respect to an arbitrary observer with normalized four-velocity $\xi^\mu$. If we consider the electromagnetic fields in the rest frame of this observer,

$$
\xi_\mu E^\mu = 0 = \xi_\mu B^\mu
$$

since $E$ and $B$ are purely spatial. The Faraday tensor can then be decomposed in terms of $E$ and $B$:

$$
F^{\mu\nu} = \xi^\mu E^\nu - \xi^\nu E^\mu + \xi_\gamma \epsilon^{\gamma\mu\nu\delta} B_{\delta}.
$$

where $\epsilon^{\gamma\mu\nu\delta}$ is the Levi-Civita tensor.

## Solving for $F_{\alpha\beta}F^{\alpha\beta}$

Now, we simply want to find an expression for of $T_{EM}^{\mu\nu}$ in terms of $\xi$, $E$, and $B$. Let's first consider the relatively simpler term

$$
\begin{aligned}
F\_{\alpha\beta}F^{\alpha\beta} &= \left(\xi\_\alpha E\_\beta - \xi\_\beta E\_\alpha + \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} B\_{\delta}\right) \left(\xi^\alpha E^\beta - \xi^\beta E^\alpha + \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} B\_{\mu}\right) \\
&= \xi\_\alpha \xi^\alpha E\_\beta E^\beta - \xi\_\alpha E^\alpha E\_\beta \xi^\beta - E\_\alpha \xi^\alpha \xi\_\beta E^\beta + \xi\_\beta \xi^\beta E\_\alpha E^\alpha + \xi\_\alpha E\_\beta \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} B\_{\mu} - \xi\_\beta E\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} B\_{\mu} \\
&\ \ \ \ \ + \xi^\alpha E^\beta \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} B\_{\delta} - \xi^\beta E^\alpha \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} B\_{\delta} +  \xi\_\sigma \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} \epsilon^{\sigma\alpha\beta\mu} B\_{\delta} B\_{\mu} \\ 
&= -2E\_\beta E^\beta + 4\xi\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} E\_\beta B_{\mu} + \xi\_\sigma \xi^\gamma \epsilon\_{\gamma\alpha\beta\delta} \epsilon^{\sigma\alpha\beta\mu} B^{\delta} B\_{\mu}
\end{aligned}
$$

where we have used $\xi^\mu \xi_\mu=-1$ and the permutation rules of the Levi-Civita tensor. Further simplification requires abusing the properties of the Levi-Civita tensor, which is given in [Appendix A](#levi_civita):

\begin{align}
F_{\alpha\beta}F^{\alpha\beta} &= -2E_\beta E^\beta + 4\xi_\alpha \xi_\sigma \epsilon^{\sigma\alpha\beta\mu} E_\beta B_{\mu}
  + 2\xi_\sigma \xi^\gamma (\delta^\sigma_\delta \delta^\mu_\gamma - \delta^\sigma_\gamma \delta^\mu_\delta) B^{\delta} B_{\mu} \\
%
&= -2E_\beta E^\beta + 4\xi_\alpha \xi_\sigma \epsilon^{\sigma\alpha\beta\mu} E_\beta B_{\mu}
  + 2\xi_\sigma \xi^\mu B^{\sigma} B_{\mu} - 2\xi_\sigma \xi^\sigma B^{\mu} B_{\mu} \\
%
&= -2E_\beta E^\beta + 4\xi_\alpha \xi_\sigma \epsilon^{\sigma\alpha\beta\mu} E_\beta B_{\mu}
  + 2B^{\mu} B_{\mu}
\end{align}

Now, since we are in the rest frame of the observer, the spatial components of the observer's velocity are zero. Then, 
\begin{align}
\xi_\alpha \xi_\sigma \epsilon^{\sigma\alpha\beta\mu} &= \xi_0 \xi_\sigma \epsilon^{\sigma 0\beta\mu} \\
&= \xi_0^2 \epsilon^{0 0\beta\mu} \\
&= 0
\end{align}

since any components of the Levi-Civita tensor with repeated indices are zero. Therefore,

$$
F_{\alpha\beta}F^{\alpha\beta} = -2E^\beta E_\beta + 2B^{\mu} B_{\mu}
$$