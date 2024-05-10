## Author: Samuel Cupp

# Table of Contents
1. [Introduction](#Introduction)
2. [Deriving the stress-energy tensor](#deriving-the-stress-energy-tensor)
   1. [Solving for term 1](#solving-for-f_alphabetafalphabeta)
   2. [Solving for term 2](#solving-for-fmulambdafnu_--lambda)
   3. [Finishing Touches](#finishing-touches)

************************************************************************

# Introduction

When considering the evolution of magnetohydrodynamics in a general relativistic setting, there are generally two sets of variables that are used. These are the primitive variables

$$
\mathbf{P} = \left( \rho_0, P, v^i, B^i \right)
$$

and the conservative variables

$$
\mathbf{C} = \left( \rho_*, \tilde{\tau}, \tilde{S}_i, \tilde{B}^i \right).
$$

The primitive variables are the more 'natural' choice, and most equations are defined in terms of these variables, like expressions for the stress-energy tensor. However, evolution of $\mathbf{P}$ directly is unstable, and so a more reliable choice of evolution variables is required. This leads to the conservative variables. Evolution of $\mathbf{C}$ also has the benefit of automatically ensuring that the constraints are satisfied, but these variables come at the cost of requiring complicated reconstruction of the primitive variables. GRHayL provides functionality to facilitate the evolution of $\mathbf{C}$, and so I derive these core evolution equations here. The derivation in this document is based on the work by [Duez _et al_](https://arxiv.org/abs/astro-ph/0503420), and I have simply re-derived their results. The only deviation from the original paper is a rescaling we apply to $B^i$, which is also described below.

************************************************************************

# Deriving the stress-energy tensor
In order to find evolution equations for the conserved quantities for the system, we start by finding a convenient form of the electromagnetic energy-momentum tensor $T_{EM}^{\mu\nu}$, which is defined as

$$
T\_{EM}^{\mu\nu} = \frac{1}{4\pi}\left( F^{\mu\lambda}F^{\nu}\_{\ \ \ \lambda} - \frac{1}{4}g^{\mu\nu}F\_{\alpha\beta}F^{\alpha\beta} \right)
$$

where $F^{\mu\nu}$ is the Faraday tensor. The magnetic field is given by

$$
\mathcal{B}^\mu = \frac{1}{2} \epsilon^{\mu\nu\beta\alpha}n_\nu F_{\alpha\beta} = n_\nu F^{*\nu\mu},
$$

where

$$
F^{*\mu\nu} = \frac{1}{2} \epsilon^{\mu\nu\alpha\beta}F_{\alpha\beta}
$$

is the dual of the Faraday tensor. **However, in GRHayL we instead use the rescaled magnetic field**

$$
B^\mu = \frac{1}{\sqrt{4\pi}}\mathcal{B}^\mu.
$$

By rescaling $B^\mu$ by a factor of $\sqrt{4\pi}$, we remove this factor from all subsequent hydrodynamic evolution equations. As the induction equations relate $B^i$, $E^i$, and $A_i$, rescaling all quantities results in identical evolution equations for the magnetic sector regardless of this choice. This effectively removes many unneeded mathematical operations that would occur on every point, at every time step, for nearly every hydrodynamic function. For the remainder of this documentation---and everywhere else in the GRHayL documentation---magnetic quantities are assumed to be rescaled by this factor.

Now, we want to examine this with respect to an arbitrary observer with normalized four-velocity $\xi^\mu$. If we consider the electromagnetic fields in the rest frame of this observer,

$$
\xi_\mu E^\mu = 0 = \xi_\mu B^\mu
$$

since $E$ and $B$ are purely spatial. The Faraday tensor can then be decomposed in terms of $E$ and $B$:

$$
F^{\mu\nu} = \sqrt{4\pi} \left( \xi^\mu E^\nu - \xi^\nu E^\mu + \xi_\gamma \epsilon^{\gamma\mu\nu\delta} B_{\delta} \right).
$$

where $\epsilon^{\gamma\mu\nu\delta}$ is the Levi-Civita tensor. As many elements of the subsequent derivation revolves around ~~abusing~~taking advantage of various identities and symmetries of this tensor, I refer readers to the [Appendix](#??) for more details about these identities.

************************************************************************

## Solving for $F_{\alpha\beta}F^{\alpha\beta}$

Now, we simply want to find an expression for of $T_{EM}^{\mu\nu}$ in terms of $\xi$, $E$, and $B$. Let's first consider the relatively simpler term

$$
\begin{aligned}
\frac{1}{\sqrt{4\pi}} F\_{\alpha\beta}F^{\alpha\beta} &= \left(\xi\_\alpha E\_\beta - \xi\_\beta E\_\alpha + \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} B\_{\delta}\right) \left(\xi^\alpha E^\beta - \xi^\beta E^\alpha + \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} B\_{\mu}\right) \\
&= \xi\_\alpha \xi^\alpha E\_\beta E^\beta - \xi\_\alpha E^\alpha E\_\beta \xi^\beta - E\_\alpha \xi^\alpha \xi\_\beta E^\beta + \xi\_\beta \xi^\beta E\_\alpha E^\alpha + \xi\_\alpha E\_\beta \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} B\_{\mu} - \xi\_\beta E\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} B\_{\mu} \\
&\ \ \ \ \ + \xi^\alpha E^\beta \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} B\_{\delta} - \xi^\beta E^\alpha \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} B\_{\delta} +  \xi\_\sigma \xi\_\gamma {\epsilon^{\gamma\ \ \ \ \ \ \delta}\_{\ \ \ \alpha\beta}} \epsilon^{\sigma\alpha\beta\mu} B\_{\delta} B\_{\mu} \\ 
&= -2E\_\beta E^\beta + 4\xi\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} E\_\beta B_{\mu} + \xi\_\sigma \xi^\gamma \epsilon\_{\gamma\alpha\beta\delta} \epsilon^{\sigma\alpha\beta\mu} B^{\delta} B\_{\mu}
\end{aligned}
$$

where we have used $\xi^\mu \xi_\mu=-1$ and the permutation rules of the Levi-Civita tensor. By consideration of the properties of the Levi-Civita tensor, we can further simplify this expression:

$$
\begin{aligned}
\frac{1}{\sqrt{4\pi}} F\_{\alpha\beta}F^{\alpha\beta} &= -2E\_\beta E^\beta + 4\xi\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} E\_\beta B\_{\mu} + 2\xi\_\sigma \xi^\gamma (\delta^\sigma\_\delta \delta^\mu\_\gamma - \delta^\sigma\_\gamma \delta^\mu\_\delta) B^{\delta} B\_{\mu} \\
&= -2E\_\beta E^\beta + 4\xi\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} E\_\beta B\_{\mu} + 2\xi\_\sigma \xi^\mu B^{\sigma} B\_{\mu} - 2\xi\_\sigma \xi^\sigma B^{\mu} B\_{\mu} \\
&= -2E\_\beta E^\beta + 4\xi\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} E\_\beta B\_{\mu} + 2B^{\mu} B\_{\mu}
\end{aligned}
$$

Now, since we are in the rest frame of the observer, the spatial components of the observer's velocity are zero. Then,

$$
\begin{align}
\xi\_\alpha \xi\_\sigma \epsilon^{\sigma\alpha\beta\mu} &= \xi\_0 \xi\_\sigma \epsilon^{\sigma 0\beta\mu} \\
&= \xi\_0^2 \epsilon^{0 0\beta\mu} \\
&= 0
\end{align}
$$

since any components of the Levi-Civita tensor with repeated indices are zero. Therefore,

$$
\frac{1}{\sqrt{4\pi}} F_{\alpha\beta}F^{\alpha\beta} = -2E^\beta E_\beta + 2B^{\mu} B_{\mu}
$$

************************************************************************

## Solving for $F^{\mu\lambda}F^{\nu}_{\ \ \lambda}$

In this section, we tackle the term $F^{\mu\lambda}F^{\nu}_{\ \ \ \lambda}$ in the energy-momentum tensor.

$$
\begin{aligned}
\frac{1}{\sqrt{4\pi}} F^{\mu\lambda}F^{\nu}\_{\ \ \ \lambda} &= \left(\xi^\mu E^\lambda - \xi^\lambda E^\mu + \xi\_\gamma \epsilon^{\gamma\mu\lambda\delta} B\_{\delta}\right) \left(\xi^\nu E\_\lambda - \xi\_\lambda E^\nu + \xi\_\alpha \epsilon^{\alpha\nu\ \ \ \beta}\_{\ \ \ \ \ \ \lambda} B_{\beta}\right) \\
&= \xi^\mu E^\lambda \xi^\nu E\_\lambda - \xi^\mu E^\lambda \xi\_\lambda E^\nu -\xi^\lambda E^\mu \xi^\nu E\_\lambda + \xi^\lambda E^\mu \xi\_\lambda E^\nu \\
&\ \ \ \ \ + \xi^\mu E\_\lambda \xi\_\alpha \epsilon^{\alpha\nu\lambda\beta} B\_{\beta} - \xi\_\lambda E^\mu \xi\_\alpha \epsilon^{\alpha\nu\lambda\beta} B\_{\beta} + \xi\_\gamma \epsilon^{\gamma\mu\lambda\delta} B\_{\delta} \xi^\nu E\_\lambda \\
&\ \ \ \ \ - \xi\_\gamma \epsilon^{\gamma\mu\lambda\delta} B\_{\delta} \xi\_\lambda E^\nu + \xi\_\gamma \epsilon^{\gamma\mu\lambda\delta} B\_{\delta} \xi\_\alpha \epsilon^{\alpha\nu\ \ \ \beta}\_{\ \ \ \ \ \ \lambda} B_{\beta} \\
&= \xi^\mu \xi^\nu E^\lambda E\_\lambda - E^\mu E^\nu +  \xi\_\alpha E\_\lambda B\_{\beta} (\xi^\mu \epsilon^{\alpha\nu\lambda\beta} + \xi^\nu \epsilon^{\alpha\mu\lambda\beta}) \\
&\ \ \ \ \ - \xi\_\lambda \xi\_\alpha B\_{\beta} (\epsilon^{\alpha\nu\lambda\beta} E^\mu + \epsilon^{\alpha\mu\lambda\beta} E^\nu) + \xi\_\alpha \xi\_\gamma \epsilon^{\gamma\mu\lambda\delta} \epsilon^{\alpha\nu\ \ \ \beta}\_{\ \ \ \ \ \ \lambda} B\_{\delta} B\_{\beta}
\end{aligned}
$$

where we have again used the relations $\xi^\mu \xi_\mu=-1$ and $\xi_\mu E^\mu = 0 = \xi_\mu B^\mu$. We've also taken the liberty to re-label dummy indices to simplify the resulting expression. To simplify the final term, we must (unfortunately) once again rely on the generalized Kronecker delta. This time we use the second (far more complicated) expression in [Appendix A](#??):

$$
\begin{aligned}
\xi\_\alpha \xi\_\gamma \epsilon^{\gamma\mu\lambda\delta} \epsilon^{\alpha\nu\ \ \ \beta}\_{\ \ \ \ \ \ \lambda} B\_{\delta} B\_{\beta} &= -g^{\nu\phi} \xi^\alpha \xi\_\gamma B\_{\delta} B^{\beta} \left( \delta^\gamma\_\alpha (\delta^\mu\_\phi \delta^\delta\_\beta - \delta^\mu\_\beta \delta^\delta\_\phi) - \delta^\gamma\_\phi (\delta^\mu\_\alpha \delta^\delta\_\beta - \delta^\mu\_\beta \delta^\delta\_\alpha) + \delta^\gamma\_\beta (\delta^\mu\_\alpha  \delta^\delta\_\phi - \delta^\mu\_\phi \delta^\delta\_\alpha) \right) \\
&= -g^{\nu\phi} \xi^\alpha \xi\_\alpha B\_{\delta} B^{\beta} (\delta^\mu\_\phi \delta^\delta\_\beta - \delta^\mu\_\beta \delta^\delta\_\phi) + g^{\nu\gamma} \xi^\alpha \xi\_\gamma B\_{\delta} B^{\beta} (\delta^\mu\_\alpha \delta^\delta\_\beta - \delta^\mu\_\beta \delta^\delta\_\alpha) - g^{\nu\phi} \xi^\alpha \xi\_\beta B\_{\delta} B^{\beta} (\delta^\mu\_\alpha  \delta^\delta\_\phi - \delta^\mu\_\phi \delta^\delta\_\alpha) \\
&= -g^{\mu\nu} \xi^\alpha \xi\_\alpha B\_{\beta} B^{\beta} + g^{\nu\delta} \xi^\alpha \xi\_\alpha B\_{\delta} B^{\mu} + g^{\nu\gamma} \xi^\mu \xi\_\gamma B\_{\beta} B^{\beta} - g^{\nu\gamma} \xi^\alpha \xi\_\gamma B\_{\alpha} B^{\mu} - g^{\nu\delta} \xi^\mu \xi\_\beta B\_{\delta} B^{\beta} + g^{\mu\nu} \xi^\alpha \xi\_\beta B\_{\alpha} B^{\beta} \\
&= g^{\mu\nu} B\_{\beta} B^{\beta} - B^{\mu} B^{\nu} + \xi^\mu \xi^\nu B\_{\beta} B^{\beta} \\
\end{aligned}
$$

which leaves us with

$$
\begin{aligned}
\frac{1}{\sqrt{4\pi}} F^{\mu\lambda}F^{\nu}\_{\ \ \ \lambda} &= \xi^\mu \xi^\nu E^\lambda E\_\lambda - E^\mu E^\nu +  \xi\_\alpha E\_\lambda B\_{\beta} (\xi^\mu \epsilon^{\alpha\nu\lambda\beta} + \xi^\nu \epsilon^{\alpha\mu\lambda\beta}) \\
&\ \ \ \ \ - \xi\_\lambda \xi\_\alpha B\_{\beta} (\epsilon^{\alpha\nu\lambda\beta} E^\mu + \epsilon^{\alpha\mu\lambda\beta} E^\nu) + g^{\mu\nu} B\_{\beta} B^{\beta} - B^{\mu} B^{\nu} + \xi^\mu \xi^\nu B\_{\beta} B^{\beta} \\
&= \xi^\mu \xi^\nu E^\lambda E\_\lambda + \left(g^{\mu\nu} + \xi^\mu \xi^\nu\right) B\_{\beta} B^{\beta} - E^\mu E^\nu - B^{\mu} B^{\nu} +  \xi\_\alpha E\_\lambda B\_{\beta} \left(\xi^\mu \epsilon^{\alpha\nu\lambda\beta} + \xi^\nu \epsilon^{\alpha\mu\lambda\beta}\right)
\end{aligned}
$$

where we have again used the fact that $\xi_\alpha \xi_\sigma \epsilon^{\sigma\alpha\beta\mu} = 0$.


************************************************************************

## Finishing Touches

Now we just need to put all these pieces together. The final expression for the electromagnetic stress-energy tensor for an arbitrary observer is

$$
\begin{aligned}
T\_{EM}^{\mu\nu}|\_{\xi\rightarrow n} &= \xi^\mu \xi^\nu E^\lambda E\_\lambda + \left(g^{\mu\nu} + \xi^\mu \xi^\nu\right) B\_{\beta} B^{\beta} - E^\mu E^\nu - B^{\mu} B^{\nu} + \xi\_\alpha E\_\lambda B\_{\beta} \left(\xi^\mu \epsilon^{\alpha\nu\lambda\beta} + \xi^\nu \epsilon^{\alpha\mu\lambda\beta}\right) \\
&\ \ \ \ \ - \frac{1}{4}g^{\mu\nu}\left( -2E^\beta E\_\beta + 2B^{\mu} B\_{\mu} \right) \\
&= \frac{1}{2}\left(g^{\mu\nu} + 2\xi^\mu \xi^\nu\right)\left(E^\alpha E\_\alpha + B^{\alpha} B\_{\alpha}\right) - \left(E^\mu E^\nu + B^{\mu} B^{\nu}\right) + \xi\_\alpha E\_\lambda B\_{\beta} \left(\xi^\mu \epsilon^{\alpha\nu\lambda\beta} + \xi^\nu \epsilon^{\alpha\mu\lambda\beta} \right)
\end{aligned}
$$

As a reminder, all the factors of $\frac{1}{4\pi}$ have been absorbed by $E$ and $B$ due to our choice of rescaling. Now, we can consider two special cases. First, let's consider the normal observer, in which case the normalized 4-velocity becomes the unit normal vector $\xi\rightarrow n$

$$
\begin{aligned}
n^\nu &= \left( \frac{1}{\alpha}, -\frac{\beta^i}{\alpha} \right) \\
n_\nu &= \left( -\alpha, 0 \right).
\end{aligned}
$$

If we also define

$$
\xi_\alpha \epsilon^{\alpha\nu\lambda\beta} \equiv \epsilon^{\nu\lambda\beta}
$$

then the stress-energy tensor becomes

$$
T\_{EM}^{\mu\nu}|\_{\xi\rightarrow n} = \frac{1}{2}\left(g^{\mu\nu} + 2n^\mu n^\nu\right)\left(E^\alpha E\_\alpha + B\_{\alpha} B^{\alpha}\right) - \left(E^\mu E^\nu + B^{\mu} B^{\nu}\right) + E\_\alpha B\_{\beta} n^{(\mu} \epsilon^{\nu)\alpha\beta}
$$

We can also consider the observer co-moving with the fluid. We can call this co-moving velocity $u_\mu$. In the case of ideal conditions (that is to say, a fluid with perfect conductivity), we have (from Ohm's law) that

$$
u_\mu F^{\mu\nu}=0
$$

which implies that

$$
E^\mu = \frac{1}{\sqrt{4\pi}} u_\nu F^{\mu\nu} = 0
$$

Since $E^\mu = 0$, the stress-energy tensor simplifies significantly in this frame:

$$
T\_{EM}^{\mu\nu}|\_{\xi\rightarrow u} = \frac{1}{2}\left(g^{\mu\nu} + 2u^\mu u^\nu\right)B\_{\beta} B^{\beta} - B^{\mu} B^{\nu}
$$

For clarity, we henceforth refer to the magnetic field in the co-moving frame as $B^\mu_{(u)}$. The more common expression for the stress-energy tensor defines a variable $b^\mu$. However, this variable is identical to our rescaled magnetic field in the co-moving frame:

$$
b^\mu = B^\mu_{(u)}
$$

In terms of $b$, the electromagnetic energy-momentum tensor is given by

$$
T\_{EM}^{\mu\nu}|\_{\xi\rightarrow u} = b^2\left(\frac{1}{2}g^{\mu\nu} + u^\mu u^\nu\right) - b^{\mu} b^{\nu}
$$