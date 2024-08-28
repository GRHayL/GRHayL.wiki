## Author: Samuel Cupp

# Table of Contents
1. [Introduction](#Introduction)
2. [Deriving the stress-energy tensor](#deriving-the-stress-energy-tensor)
   1. [Solving for term 1](#solving-for-f_alphabetafalphabeta)
   2. [Solving for term 2](#solving-for-fmulambdafnu_--lambda)
   3. [Finishing touches](#finishing-touches)
3. [Evolution equations for the conservative variables](#evolution-equations-for-the-conservative-variables)
   1. [Evolution equation for the fluid density](#evolution-equation-for-the-fluid-density)
   2. [Evolution equation for momentum density variable](#evolution-equation-for-momentum-density-variable)
   3. [Evolution equation for energy density variable](#evolution-equation-for-energy-density-variable)
   4. [Evolution equation for the magnetic field](#evolution-equation-for-the-magnetic-field)
   5. [Summary of the conservative variable evolution equations](#summary-of-the-conservative-variable-evolution-equations)
4. [Appendices](#appendices)
   1. [Levi-Civita contractions](#levi-civita-contractions)
   2. [Extrinsic curvature identities](#extrinsic-curvature-identities)

************************************************************************

# Introduction

When considering the evolution of magnetohydrodynamics in a general relativistic setting, there are generally two sets of variables that are used. These are the primitive variables

$$
\mathbf{P} = \left( \rho_b, P, v^i, B^i \right)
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

By rescaling $B^\mu$ by a factor of $\sqrt{4\pi}$, we remove this factor from all subsequent hydrodynamic evolution equations. As the induction equations relate $B^i$, $E^i$, and $A_i$, rescaling all quantities results in identical evolution equations for the magnetic sector regardless of this choice. This effectively removes many unneeded mathematical operations that would occur on every point, at every time step, for nearly every hydrodynamic function. For the remainder of this documentation--and everywhere else in the GRHayL documentation--magnetic quantities are assumed to be rescaled by this factor.

Now, we want to examine this with respect to an arbitrary observer with normalized four-velocity $\xi^\mu$. If we consider the electromagnetic fields in the rest frame of this observer,

$$
\xi_\mu E^\mu = 0 = \xi_\mu B^\mu
$$

since $E$ and $B$ are purely spatial. The Faraday tensor can then be decomposed in terms of $E$ and $B$:

$$
F^{\mu\nu} = \sqrt{4\pi} \left( \xi^\mu E^\nu - \xi^\nu E^\mu + \xi_\gamma \epsilon^{\gamma\mu\nu\delta} B_{\delta} \right).
$$

where $\epsilon^{\gamma\mu\nu\delta}$ is the Levi-Civita tensor. As many elements of the subsequent derivation revolves around ~~abusing~~taking advantage of various identities and symmetries of this tensor, I refer readers to the [appendix](#levi-civita-contractions) for more details about these identities.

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

where we have again used the relations $\xi^\mu \xi_\mu=-1$ and $\xi_\mu E^\mu = 0 = \xi_\mu B^\mu$. We've also taken the liberty to re-label dummy indices to simplify the resulting expression. To simplify the final term, we must (unfortunately) once again rely on the generalized Kronecker delta. This time we use the second (far more complicated) expression in the [appendix](#levi-civita-contractions):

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

************************************************************************

# Evolution Equations for the Conservative Variables

Before discussing the evolution variables, recall the 3+1 decomposition which is used for GRMHD evolution. The metric is given by the line element

$$
ds^2 = -\alpha^2 dt^2 + \gamma\_{i j}\left(dx^i + \beta^j dt\right)\left(dx^j + \beta^i dt\right)
$$

where $\alpha$, $\beta^i$, and $\gamma\_{i j}$ are the lapse, shift, and spatial 3-metric, respectively. These quantities are used in the definitions of the conservative variables which we will soon introduce.

In GRMHD simulations, there are two sets of variables which are used during evolution. The first set, called primitive variables, are

$$
\mathbf{P} = \left\( \rho\_b, P, v^i, B^i \right\)
$$

where $\rho_b$ is the fluid rest-mass density, $P$ is the pressure, $v^i$ is the rescaled three-velocity $u^i/u^0$, and $B^i$ is the magnetic field. An important sidenote here is that different GRMHD codes define different velocities. As an example, the widely used GRHydro thorn in the Einstein Toolkit uses the Valencia formalism defined by

$$
\tilde{v}^i = \frac{u^i}{W} + \frac{\beta^i}{\alpha}
$$

where $W=\sqrt{1-\tilde{v}^i \tilde{v}_i}$ is the Lorentz factor. The quantity $v^i$ used by IllinoisGRMHD is **not** the Valencia three-velocity, so those interested in seeing more about the Valencia formulation of the evolution equations can look to the [GRHydro paper](https://arxiv.org/abs/1304.5544) and its references.

The second set, the conservative variables, are

$$
\mathbf{C} = \left\( \tilde{D}, \tilde{\tau}, \tilde{S}_i, \tilde{B}^i \right\)
$$

where

$$
\mathbf{C} = 
\begin{bmatrix}
  \tilde{D} \\
  \tilde{\tau} \\
  \tilde{S}\_{i} \\
  \tilde{B}^{i}
\end{bmatrix}
\equiv
\sqrt{\gamma}
\begin{bmatrix}
  W \rho_b \\
  \tau \\
  S\_{i} \\
  B^{i}
\end{bmatrix}
= \sqrt{\gamma}
\begin{bmatrix}
  W \rho_b \\
  \alpha^{2} T^{00} - W \rho_b \\
  \alpha T^{0}\_{i} \\
  B^{i}
\end{bmatrix}
$$

The variable $\tilde{D} \equiv \sqrt{\gamma} W \rho_b$ is also referred to as $\rho_*$, and both notations are used in the literature. All of our previous derivation, of course, only considered the electromagnetic contribution. We do not derive the hydrodynamic part of the stress-energy tensor and instead merely state that in the ideal MHD limit the full stress energy tensor takes the form

$$
T^{\mu\nu} = \rho\_b h u^\mu u^\nu + P g^{\mu\nu} + T\_{EM}^{\mu\nu}
$$

where $h = 1 + \epsilon + P/\rho_b$ is the enthalpy and $\epsilon$ is the specific internal energy. Our next step is to derive the actual evolution equations for our evolution variables $\mathbf{C}$. To this end, we will use the identity

$$
\Gamma^\nu\_{\gamma\nu} = \frac{1}{\sqrt{-g}} \partial\_\gamma\sqrt{-g}
$$

to simplify the equations. We will be frequently using this to condense two terms into one in the following way:

$$
\begin{aligned}
\partial\_\nu T\_\mu^\nu + \Gamma^\nu\_{\gamma\nu} T^\gamma\_\mu &= \partial\_\nu T\_\mu^\nu + \frac{1}{\sqrt{-g}} T^\gamma_\mu \partial\_\gamma\sqrt{-g} \\
&= \partial\_\nu T\_\mu^\nu + \frac{1}{\sqrt{-g}} T^\gamma\_\mu \partial\_\gamma\sqrt{-g} \\
&= \frac{1}{\sqrt{-g}} \left(\sqrt{-g} \partial\_\nu T\_\mu^\nu + T^\gamma\_\mu \partial\_\gamma\sqrt{-g}\right) \\
&= \frac{1}{\sqrt{-g}} \partial\_\gamma \left(\sqrt{-g}T^\gamma\_\mu\right)
\end{aligned}
$$

************************************************************************

## Evolution Equation for the Fluid Density

The first evolution equation comes from the baryon number conservation equation

$$
\begin{aligned}
0 &= \nabla\_\nu\left( \rho\_b u^\nu \right) \\
&= \partial\_\nu\left( \rho\_b u^\nu \right) + \Gamma^\nu\_{\gamma\nu} \rho\_b u^\gamma \\
&= \partial\_\nu\left( \rho\_b u^\nu \right) + \rho_b u^\gamma \frac{1}{\sqrt{-g}} \partial\_\gamma\sqrt{-g} \\
&= \frac{1}{\sqrt{-g}}\partial\_\nu \left(\sqrt{-g}\rho\_b u^\nu \right) \\
&= \partial\_t \left( \alpha\sqrt{\gamma}\rho_b u^0 \right) + \partial_i \left( \alpha\sqrt{\gamma}\rho_0 u^i \right) \\
&= \partial\_t \left( \sqrt{\gamma} W \rho_b \right) + \partial_i \left( \sqrt{\gamma} u^i \frac{W}{u^0} \rho_0 \right) \\
&= \partial\_t \tilde{D} + \partial\_i \left( \frac{\tilde{D}}{u^0} u^i \right) \\
&= \partial\_t \tilde{D} + \partial\_i \left( \tilde{D} v^i \right)
\end{aligned}
$$

************************************************************************

## Evolution Equation for Momentum Density Variable

The next two sections derive their equations from the energy-momentum conservation equation

$$
\begin{aligned}
\nabla\_\nu T\_\mu^\nu &= 0 \\
&= \partial\_\nu T\_\mu^\nu + \Gamma^\nu\_{\gamma\nu} T^\gamma\_\mu - \Gamma^\gamma\_{\mu\nu} T^\nu\_\gamma
\end{aligned}
$$

Rearranging and using the identity for $\Gamma^\nu\_{\gamma\nu}$, we get

$$
\frac{1}{\sqrt{-g}}\partial\_\nu \left(\sqrt{-g} T\_\mu^\nu \right) = \Gamma^\gamma\_{\mu\nu} T^\nu\_\gamma
$$

For the momentum density variable $\tilde{S}_i$, we consider the indices $\mu\in\{1,2,3\}$. Replacing $\mu$ with $i$ to find the evolution equation,

$$
\begin{aligned}
\frac{1}{\sqrt{-g}}\partial\_\nu \left(\sqrt{-g} T\_i^\nu \right) &= \Gamma^\gamma\_{i\nu} T^\nu\_\gamma \\
%
\frac{1}{\sqrt{-g}}\partial\_t \left(\sqrt{-g} T\_i^0 \right) + \frac{1}{\sqrt{-g}}\partial\_j \left(\sqrt{-g} T\_i^j \right) &= \frac{1}{2}T^\nu\_\gamma g^{\gamma\beta}\left( g\_{\beta\nu, i} + g\_{i\beta, \nu} - g\_{i\nu, \beta} \right) \\
%
\partial\_t \tilde{S}\_i + \partial\_j \left(\alpha\sqrt{\gamma} T\_i^j \right) &= \frac{\alpha\sqrt{\gamma}}{2} T^{\beta\nu}g\_{\beta\nu, i} + \frac{\alpha\sqrt{\gamma}}{2} T^{\beta\nu}\left( g\_{i\beta, \nu} - g\_{i\nu, \beta} \right) \\
%
\partial\_t \tilde{S}\_i + \partial\_j \left(\alpha\sqrt{\gamma} T\_i^j \right) &= \frac{\alpha\sqrt{\gamma}}{2} T^{\beta\nu}g\_{\beta\nu,i}
\end{aligned}
$$

************************************************************************

## Evolution Equation for Energy Density Variable

The energy evolution equation comes from the same conservation equation as the previous section, but with $\mu=0$. However, we choose to start with $\mu$ raised instead of lowered. Then,

$$
\begin{aligned}
0 &= \nabla\_\nu T^{\mu\nu} \\
&= \partial\_\nu T^{\mu\nu} + \Gamma^\mu\_{\sigma\nu} T^{\sigma\nu} + \Gamma^\nu\_{\sigma\nu} T^{\mu\sigma} \\
&= \frac{1}{\sqrt{-g}}\partial\_\nu \left(\sqrt{-g} T^{\mu\nu} \right) + \Gamma^\mu\_{\sigma\nu} T^{\sigma\nu}
\end{aligned}
$$

Setting $\mu=0$,

$$
\begin{aligned}
\frac{1}{\sqrt{-g}}\partial\_\nu \left(\sqrt{-g} T^{0\nu} \right) &= -\Gamma^0\_{\sigma\nu} T^{\sigma\nu} \\
\partial\_t \left(\alpha\sqrt{\gamma} T^{00} \right) + \partial\_i \left(\alpha\sqrt{\gamma} T^{0i} \right) &= -\alpha\sqrt{\gamma}\Gamma^0\_{\sigma\nu} T^{\sigma\nu} \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{\sigma\nu} g^{0\beta}\left( g\_{\beta\sigma,\nu} + g\_{\beta\nu,\sigma} - g\_{\sigma\nu,\beta} \right) \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{\sigma\nu} g^{0\beta}\left(2 g\_{\beta\sigma,\nu} - g\_{\sigma\nu,\beta} \right)
\end{aligned}
$$

where the final step follows from the fact that $T^{\sigma\nu}$ is symmetric. Now, we will consider the right-hand side for various components of $T^{\sigma\nu}$. For these derivations, we will use derivations relating to the extrinsic curvature in the [appendix](#extrinsic-curvature-identities). For $T^{00}$,

$$
\begin{aligned}
-\frac{\alpha\sqrt{\gamma}}{2} T^{00} g^{0\beta}\left(2 g\_{\beta 0,0} - g\_{00,\beta} \right) &= -\frac{\alpha\sqrt{\gamma}}{2} T^{00} \left[2 \left(g^{00} g\_{00,0} + g^{0i}g\_{0i,0}\right) - g^{00}g\_{00,0} - g^{0i}g\_{00,i} \right] \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{00} \left( g^{00} g\_{00,0} + 2g^{0i}g\_{0i,0}  - g^{0i}g\_{00,i} \right) \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{00} \left[ -\alpha^{-2} \partial_t \left(\beta^2 - \alpha^2\right) + \frac{2\beta^i}{\alpha^2} \partial\_t \beta\_i - \frac{\beta^i}{\alpha^2} \partial\_i \left(\beta^2 - \alpha^2\right) \right] \\
&= -\frac{\sqrt{\gamma}}{2\alpha} T^{00} \left[ -\partial\_t \left(\beta^2 - \alpha^2\right) + 2\beta^i \partial\_t \beta\_i - \beta^i \partial\_i \left(\beta^2 - \alpha^2\right) \right] \\
&= -\frac{\sqrt{\gamma}}{\alpha} T^{00} \left( \alpha\partial\_t \alpha + \beta^i \alpha\partial\_i \alpha - \beta^i \beta^j \partial\_i \beta\_j \right) \\
&= \sqrt{\gamma} T^{00} \left( \beta^i \beta^j K\_{ij} - \partial\_t \alpha - \beta^i \partial\_i \alpha \right)
\end{aligned}
$$

where we have used the identity in the [appendix](#extrinsic-curvature-identities). Next, we look at the mixed term $T^{0i} + T^{i0}$:

$$
\begin{aligned}
-\frac{\alpha\sqrt{\gamma}}{2} T^{0i} g^{0\beta}\left(2 g\_{\beta 0,i} - g\_{0i,\beta} + 2 g\_{\beta i,0} - g\_{i 0,\beta} \right) &= -\alpha\sqrt{\gamma} T^{0i} \left[ g^{00}\left( g\_{00,i} + g\_{0i,0} \right) + g^{0j}\left( g\_{0j,i} + g\_{ij,0} \right) - \left(g^{00} g\_{0i,0} + g^{0j} g\_{0i,j}\right) \right] \\
&= -\alpha\sqrt{\gamma} T^{0i} \left[ g^{00} g\_{00,i} + g^{0j}\left( g\_{0j,i} + g\_{ij,0} - g\_{0i,j} \right) \right] \\
&= -\alpha\sqrt{\gamma} T^{0i} \left[ -\alpha^{-2} \partial\_i \left( \beta^2 - \alpha^2 \right) + \frac{\beta^j}{\alpha^2} \left( \partial\_i \beta\_j + \partial\_t \gamma\_{ij} - \partial\_j \beta\_i \right) \right] \\
&= -\frac{\sqrt{\gamma}}{\alpha} T^{0i} \left[ 2\alpha\partial\_i \alpha + \beta^j \left( \partial\_t \gamma\_{ij} - \partial\_i \beta\_j - \partial\_j \beta\_i \right) \right] \\
&= -\frac{\sqrt{\gamma}}{\alpha} T^{0i} \left[ 2\alpha\partial\_i \alpha + \beta^j \left( - 2\alpha K\_{ij} - 2\Gamma^k\_{ij}\beta\_k \right) \right] \\
&= 2\sqrt{\gamma} T^{0i} \left( \beta^j K\_{ij} - \partial\_i \alpha \right) + \frac{2\sqrt{\gamma}}{\alpha} T^{0i} \beta^j \Gamma^k\_{ij}\beta\_k \\
&= 2\sqrt{\gamma} T^{0i} \left( \beta^j K\_{ij} - \partial\_i \alpha \right)
\end{aligned}
$$

Finally, for $T^{ij}$ we have

$$
\begin{aligned}
-\frac{\alpha\sqrt{\gamma}}{2} T^{ij} g^{0\beta}\left(2 g\_{\beta i,j} - g\_{ij,\beta} \right) &= -\frac{\alpha\sqrt{\gamma}}{2} T^{ij} \left[ 2\left(g^{00} g\_{0i,j} + g^{0k} g\_{ki,j}\right) - g^{0\beta} g\_{ij,\beta} \right] \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{ij} \left[ 2\left(g^{00} \partial\_j \beta_i + g^{0k} \partial\_j \gamma\_{ki}\right) - g^{0\beta} \partial\_\beta \gamma\_{ij} \right] \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{ij} \left[ g^{00}\left( 2\partial\_j \beta\_i - \partial\_t \gamma\_{ij} \right) + g^{0k}\left( 2\partial\_j \gamma\_{ki} - \partial\_k \gamma\_{ij} \right) \right] \\
&= -\frac{\alpha\sqrt{\gamma}}{2} T^{ij} \left[ -\alpha^{-2}\left( 2\partial\_j \beta\_i - \partial\_t \gamma\_{ij} \right) + \frac{\beta^k}{\alpha^2}\left( 2\partial\_j \gamma\_{ki} - \partial\_k \gamma\_{ij} \right) \right] \\
\end{aligned}
$$

We can see that, thanks to the symmetry of $T^{ij}$,

$$
\begin{aligned}
T^{ij}\beta^k\left(2\partial\_j \gamma\_{ki} - \partial\_k \gamma\_{ij}\right) &= T^{ij}\beta\_n g^{kn}\left(\partial\_j \gamma\_{ki} + \partial\_i \gamma\_{kj} - \partial\_k \gamma\_{ij}\right) \\
&= 2T^{ij}\Gamma^k\_{ij}\beta\_k
\end{aligned}
$$

Using this and using the definition of $K_{ij}$ to replace $\partial_t \gamma_{ij}$,

$$
\begin{aligned}
-\frac{\alpha\sqrt{\gamma}}{2} T^{ij} g^{0\beta}\left(2 g\_{\beta i,j} - g\_{ij,\beta} \right) &= \frac{\sqrt{\gamma}}{2\alpha} T^{ij} \left( 2\partial\_j \beta\_i + 2\alpha K\_{ij} - \partial\_i\beta\_j - \partial\_j\beta_i + 2\Gamma^k\_{ij}\beta\_k - 2\Gamma^k\_{ij}\beta\_k \right) \\
&= \frac{\sqrt{\gamma}}{2\alpha} T^{ij} \left( 2\alpha K\_{ij} + \partial\_j \beta\_i - \partial\_i\beta\_j \right) \\
&= \sqrt{\gamma} T^{ij} K\_{ij} \\
\end{aligned}
$$

where the final step again follows from the symmetry of $T^{ij}$. Putting all this together and multiplying through by $\alpha$,

$$
\begin{aligned}
\alpha\partial\_t \left(\alpha\sqrt{\gamma} T^{00} \right) + \alpha\partial\_i \left(\alpha\sqrt{\gamma} T^{0i} \right) &= \alpha\sqrt{\gamma} T^{00} \left( \beta^i \beta^j K\_{ij} - \partial\_t \alpha - \beta^i \partial\_i \alpha \right) \\
&\ \ \ \ \ \ \ + 2\alpha\sqrt{\gamma} T^{0i} \left( \beta^j K\_{ij} - \partial\_i \alpha \right) + \alpha\sqrt{\gamma} T^{ij} K\_{ij} \\
\alpha\sqrt{\gamma} T^{00}\partial\_t \alpha + 2\alpha\sqrt{\gamma} T^{0i}\partial\_i \alpha + \alpha\partial\_t \left(\alpha\sqrt{\gamma} T^{00} \right) + \alpha\partial\_i \left(\alpha\sqrt{\gamma} T^{0i} \right) &= \alpha\sqrt{\gamma} T^{00} \left( \beta^i \beta^j K\_{ij} - \beta^i \partial\_i \alpha \right) + 2\alpha\sqrt{\gamma} T^{0i}\beta^j K\_{ij} \\
&\ \ \ \ \ \ \ - \alpha\sqrt{\gamma} T^{0i} \partial\_i \alpha + \alpha\sqrt{\gamma} T^{ij} K\_{ij} \\
\partial\_t \left(\alpha^2\sqrt{\gamma} T^{00} \right) + \partial\_i \left(\alpha^2\sqrt{\gamma} T^{0i} \right) &= \alpha\sqrt{\gamma} \left[ \left( T^{00} \beta^i \beta^j + 2T^{0i}\beta^j + T^{ij} \right) K\_{ij} - \left( T^{00} \beta^i + T^{0i} \right)\partial\_i \alpha \right]
\end{aligned}
$$

We have finally arrived at the evolution equation. However, we still need to get it in terms of the evolution variable $\tilde{\tau} = \alpha^2 \sqrt{\gamma} T^{00} - \tilde{D}$. To do so, we can add the fluid density evolution equation to the left-hand side. We also define the source term

$$
s = \alpha\sqrt{\gamma} \left[ \left( T^{00} \beta^i \beta^j + 2T^{0i}\beta^j + T^{ij} \right) K\_{ij} - \left( T^{00} \beta^i + T^{0i} \right)\partial\_i \alpha \right]
$$

Then, the energy evolution equation becomes

$$
\begin{aligned}
\partial\_t \left(\alpha^2\sqrt{\gamma} T^{00} \right) + \partial\_i \left(\alpha^2\sqrt{\gamma} T^{0i} \right) - \partial\_t \tilde{D} - \partial\_i \left(\tilde{D} v^i \right) &= s \\
\partial\_t \tilde{\tau} + \partial\_i \left(\alpha^2\sqrt{\gamma} T^{0i} - \tilde{D} v^i \right) &= s
\end{aligned}
$$

************************************************************************

## Evolution Equation for the Magnetic Field

For evolution of magnetic fields, we elect to evolve the magnetic vector potential $A_i$ instead of directly evolving $B^i$. This ensures that the constraints are always satisfied (i.e. numerical errors will not introduce magnetic monopoles). While unimportant for this derivation, using a vector potential which is on a staggered grid with respect to the hydrodynamic variables is vital for preserving the numerical accuracy on mesh boundaries in a mesh refinement scheme (fixed or adaptive). Cell-centered $A_i$ evolution can still violate the constraint equations around mesh boundaries if $A_i$ is not edge-centered instead of cell-centered.

To find a convenient start for the derivation, I find the dual of Maxwell's equation. Recall that the dual of the Faraday tensor is

$$
F^{*\mu\nu} = \frac{1}{2} \epsilon^{\mu\nu\alpha\beta}F\_{\alpha\beta}
$$

Also, since the covariant derivative of the metric is 0,

$$
\epsilon^{\alpha\lambda\mu\nu} F\_{\mu\nu;\lambda} = \nabla\_\lambda \left(\epsilon^{\alpha\lambda\mu\nu} F\_{\mu\nu}\right) = 2\nabla\_\lambda F^{*\alpha\lambda}
$$

Therefore, Maxwell's equation becomes

$$
\begin{aligned}
0 &= \epsilon^{\alpha\lambda\mu\nu} F\_{[\mu\nu;\lambda]} \\
&= \epsilon^{\alpha\lambda\mu\nu} \left( F\_{\mu\nu;\lambda} - F\_{\lambda\nu;\mu} + F\_{\nu\lambda;\mu} - F\_{\mu\lambda;\nu} + F\_{\lambda\mu;\nu} - F\_{\nu\mu;\lambda} \right) \\
&= \epsilon^{\alpha\lambda\mu\nu}F\_{\mu\nu;\lambda} + \epsilon^{\alpha\lambda\mu\nu} \nabla\_\mu \left( F\_{\nu\lambda} - F\_{\lambda\nu} \right) + \epsilon^{\alpha\lambda\mu\nu} \nabla\_\nu \left( F\_{\lambda\mu} - F\_{\mu\lambda}\right) - \epsilon^{\alpha\lambda\mu\nu}\nabla\_\lambda F\_{\nu\mu} \\
&= 2\nabla\_\lambda F^{*\alpha\lambda} + 2\epsilon^{\alpha\lambda\mu\nu} \nabla\_\mu F\_{\nu\lambda} + 2\epsilon^{\alpha\lambda\mu\nu} \nabla\_\nu F\_{\lambda\mu} - \epsilon^{\alpha\lambda\mu\nu}\nabla\_\lambda F\_{\nu\mu}
\end{aligned}
$$

By exploiting the symmetries of the Levi-Civita tensor,

$$
\begin{aligned}
0 &= 2\nabla\_\lambda F^{\*\alpha\lambda} + 2\epsilon^{\alpha\mu\nu\lambda} \nabla\_\mu F\_{\nu\lambda} + 2\epsilon^{\alpha\nu\lambda\mu} \nabla\_\nu F\_{\lambda\mu} + \epsilon^{\alpha\lambda\nu\mu}\nabla\_\lambda F\_{\nu\mu} \\
&= 2\nabla\_\lambda F^{\*\alpha\lambda} + 4\nabla\_\mu F^{\*\alpha\mu} + 4\nabla\_\nu F^{\*\alpha\nu} + 2\nabla\_\lambda F^{\*\alpha\lambda} \\
&= 12\nabla\_\lambda F^{\*\alpha\lambda} \\
&= \nabla\_\lambda F^{\*\alpha\lambda} \\
&= \partial\_\lambda F^{\*\alpha\lambda} + \Gamma^\alpha\_{\beta\lambda} F^{\*\beta\lambda} + \Gamma^\lambda\_{\beta\lambda} F^{\*\alpha\beta} \\
&= \frac{1}{\sqrt{-g}}\partial\_\lambda \left(\sqrt{-g} F^{\*\alpha\lambda}\right)
\end{aligned}
$$

where the first $\Gamma$ term disappears because it is summing over the multiplication of symmetric and anti-symmetric objects. We can now find the magnetic equations from this. Taking the time component simply gives us the no-monopole constraint. To see this, we need to first consider the individual components of the dual. Recall that we defined $B$ to be

$$
B^\mu = \frac{1}{2\sqrt{4\pi}} \epsilon^{\mu\nu\beta\alpha}n\_\nu F\_{\alpha\beta} = \frac{1}{\sqrt{4\pi}} n\_\nu F^{*\nu\mu}
$$

Since $B$ for the normal observer is purely spatial ($B^\mu n_\mu=0$), this implies that $F^{*00}=0$. Then, the time component of the magnetic equations is

$$
\begin{aligned}
0 &= \frac{1}{\sqrt{-g}}\partial\_\lambda \left(\sqrt{-g} F^{*0\lambda}\right) \\
&= \partial\_i \left(\alpha\sqrt{\gamma} F^{*0i}\right) \\
&= \partial\_i \left( \alpha\sqrt{\gamma} \frac{B^i}{\alpha}\right) \\
&= \partial\_i \left(\tilde{B}^i \right)
\end{aligned}
$$

Before examining the spatial components of Maxwell's equations, we will do some preliminary work to make our lives easier later. In the co-moving frame,

$$
\begin{aligned}
\frac{1}{\sqrt{4\pi}} F^{\mu\nu} &= u^\mu E^\nu - u^\nu E^\mu + u\_\gamma \epsilon^{\gamma\mu\nu\delta} B\_{\delta} \\
&= u\_\gamma \epsilon^{\gamma\mu\nu\delta} B\_{\delta}
\end{aligned}
$$

Then, the dual is

$$
\begin{aligned}
\frac{1}{\sqrt{4\pi}} F^{*\mu\nu} &= \frac{1}{2\sqrt{4\pi}} \epsilon^{\mu\nu\alpha\beta} F\_{\alpha\beta} \\
&= \frac{1}{2} \epsilon^{\mu\nu\alpha\beta} u^\gamma \epsilon\_{\gamma\alpha\beta\delta} B^{\delta} \\
&= \frac{1}{2} \epsilon^{\alpha\beta\mu\nu}\epsilon\_{\alpha\beta\gamma\delta} u^\gamma  B^{\delta} \\
&= \left( \delta^\mu\_\delta \delta^\nu\_\gamma - \delta^\mu\_\gamma \delta^\nu\_\delta \right) u^\gamma  B^{\delta} \\
&= u^\nu  B^{\mu} - u^\mu  B^{\nu}
\end{aligned}
$$

where we have again used the Levi-Civita identity from the [appendix](#levi-civita-contractions). Next, we need to find a relationship between the magnetic field of the normal observer and the co-moving observer. For clarity, let the co-moving magnetic field be $B^\mu_{(u)}$ and the normal magnetic field be $B^\mu$. Then, we can define a projection operator

$$
P^{\mu\nu} = g^{\mu\nu} + u^\mu u^\nu
$$

Naturally, the projection of the co-moving magnetic field should simply project back into the same field:

$$
\begin{aligned}
P^\mu\_\nu B^\nu\_{(u)} &= \left( \delta^\mu\_\nu + u^\mu u\_\nu \right)B^\nu\_{(u)} \\
&= B^\mu\_{(u)}
\end{aligned}
$$

where we have used the orthogonality relation $u_\nu B^\nu_{(u)}=0$. Projecting the normal observer's magnetic field,

$$
\begin{aligned}
P^\mu\_\nu B^\nu &= \frac{1}{\sqrt{4\pi}} P^\mu\_\nu n\_\alpha F^{*\alpha\nu} \\
&= P^\mu\_\nu n\_\alpha \left( u^\nu  B^{\alpha}\_{(u)} - u^\alpha  B^{\nu}\_{(u)} \right) \\
&= n\_\alpha \left( \delta^\mu\_\nu + u^\mu u\_\nu \right) \left( u^\nu  B^{\alpha}\_{(u)} - u^\alpha  B^{\nu}\_{(u)} \right) \\
&= n\_\alpha \left( u^\mu  B^{\alpha}\_{(u)} +  u^\mu u\_\nu u^\nu  B^{\alpha}\_{(u)} - u^\alpha  B^{\mu}\_{(u)} - u^\mu u\_\nu u^\alpha  B^{\nu}\_{(u)} \right) \\
&= n\_\alpha u^\mu B^{\alpha}\_{(u)} \left( 1 + u\_\nu u^\nu \right) - n\_\alpha u^\alpha \left( B^{\mu}\_{(u)} + u^\mu u\_\nu B^{\nu}\_{(u)} \right) \\
&= - \alpha u^0 B^{\mu}\_{(u)} \\
\Rightarrow B^{\mu}\_{(u)} &= \frac{B^\mu + u^\mu u\_\nu B^\nu}{\alpha u^0}
\end{aligned}
$$

Since we will only need the spatial component for our purposes,

$$
\begin{aligned}
B^{i}\_{(u)} &= \frac{B^i + u^i u\_\nu B^\nu}{\alpha u^0} \\
&= \frac{B^i + u^i u\_j B^j}{\alpha u^0} \\
&= \frac{B^i}{\alpha u^0} + \frac{v^i u\_j B^j}{\alpha}
\end{aligned}
$$

where $v^i$ is the conservative variable $u^i/u^0$. Finally, the spatial components of the dual of Maxwell's equations gives the induction equation for the magnetic field:

$$
\begin{aligned}
0 &= \frac{1}{\sqrt{-g}}\partial\_\nu \left(\sqrt{-g} F^{*i \nu}\right) \\
0 &= \partial\_t \left(\alpha\sqrt{\gamma} F^{*i 0}\right) + \partial\_j \left(\alpha\sqrt{\gamma} F^{*i j}\right) \\
0 &= \partial\_t \left(\sqrt{\gamma} B^i \right) + \partial\_j \left(\alpha\sqrt{\gamma} \left[ u^j B^i\_{(u)} - u^i B^j\_{(u)} \right] \right) \\
0 &= \partial\_t \tilde{B}^i + \partial\_j \left(\alpha\sqrt{\gamma} \left[ u^j \left( \frac{B^i}{\alpha u^0} + \frac{v^i u\_k B^k}{\alpha} \right) - u^i \left( \frac{B^j}{\alpha u^0} + \frac{v^j u\_k B^k}{\alpha} \right) \right] \right) \\
0 &= \partial\_t \tilde{B}^i  + \partial\_j \left(v^j \tilde{B}^i - v^i \tilde{B}^j + \frac{\sqrt{\gamma}}{u^0}\left[ u^j u^i u\_k B^k - u^i u^j u\_k B^k \right] \right) \\
0 &= \partial\_t \tilde{B}^i  + \partial\_j \left(v^j \tilde{B}^i - v^i \tilde{B}^j \right)
\end{aligned}
$$

************************************************************************

## Summary of the Conservative Variable Evolution Equations

In the previous sections, we have derived the evolution equations for the conservative variables \mathbf{C}. To summarize, these are

$$
\begin{aligned}
\partial\_t \tilde{D} + \partial\_i \left(\tilde{D} v^i \right) &= 0 \\
\partial\_t \tilde{\tau} + \partial\_i \left(\alpha^2\sqrt{\gamma} T^{0i} - \tilde{D} v^i \right) &= s \\
\partial\_t \tilde{S}\_i + \partial\_j \left(\alpha\sqrt{\gamma} T\_i^j \right) &= \frac{\alpha\sqrt{\gamma}}{2} T^{\beta\nu}g\_{\beta\nu,i} \\
\partial\_t \tilde{B}^i  + \partial\_j \left(v^j \tilde{B}^i - v^i \tilde{B}^j \right) &= 0
\end{aligned}
$$

where

$$
s = \alpha\sqrt{\gamma} \left[ \left( T^{00} \beta^i \beta^j + 2T^{0i}\beta^j + T^{ij} \right) K\_{ij} - \left( T^{00} \beta^i + T^{0i} \right)\partial\_i \alpha \right]
$$

************************************************************************

# Appendices

## Levi-Civita Contractions

In order to simplify the various combinations of $F^{\mu\nu}$, contractions of the Levi-Civita tensor are required. First, summing over the first indices of two such tensors yields

$$
\begin{aligned}
\epsilon^{\alpha\beta\sigma\mu} \epsilon\_{\alpha\beta\gamma\delta} &= -\delta^{\beta\sigma\mu}\_{\ \ \ \ \ \ \ \ \ \beta\gamma\delta} \\
&= -\delta^\beta_\beta \delta^{\sigma\mu}\_{\gamma\delta} + \delta^\beta\_\gamma \delta^{\sigma\mu}\_{\beta\delta} - \delta^\beta\_\delta \delta^{\sigma\mu}\_{\beta\gamma} \\
&= -4 \left(\delta^\sigma\_\gamma \delta^\mu\_\delta - \delta^\sigma\_\delta \delta^\mu\_\gamma\right) + \delta^\beta\_\gamma \left(\delta^\sigma\_\beta \delta^\mu\_\delta - \delta^\sigma\_\delta \delta^\mu\_\beta\right) - \delta^\beta\_\delta \left(\delta^\sigma\_\beta \delta^\mu\_\gamma - \delta^\sigma\_\gamma \delta^\mu\_\beta\right) \\
&= -4 \left(\delta^\sigma\_\gamma \delta^\mu\_\delta - \delta^\sigma\_\delta \delta^\mu\_\gamma\right) + 2\left(\delta^\sigma\_\gamma \delta^\mu\_\delta - \delta^\sigma\_\delta \delta^\mu\_\gamma\right) \\
&= 2\left(\delta^\sigma\_\delta \delta^\mu\_\gamma - \delta^\sigma\_\gamma \delta^\mu\_\delta\right)
\end{aligned}
$$

Second, summing over the third index (with all other components raised) yields

$$
\begin{aligned}
\epsilon^{\gamma\mu\lambda\delta} \epsilon^{\alpha\nu\ \ \ \beta}\_{\ \ \ \ \ \ \lambda} &= g^{\alpha\tau}g^{\nu\phi}g^{\beta\theta} \epsilon^{\gamma\mu\lambda\delta} \epsilon\_{\tau\phi\lambda\theta} \\
&= -g^{\alpha\tau} g^{\nu\phi} g^{\beta\theta} \delta^{\gamma\mu\delta}\_{\tau\phi\theta} \\
&= -g^{\alpha\tau} g^{\nu\phi} g^{\beta\theta} \left( \delta^\gamma\_\tau\delta^{\mu\delta}\_{\phi\theta} - \delta^\gamma\_\phi \delta^{\mu\delta}\_{\tau\theta} + \delta^\gamma\_\theta \delta^{\mu\delta}\_{\tau\phi} \right) \\
&= -g^{\alpha\tau}g^{\nu\phi}g^{\beta\theta} \left( \delta^\gamma\_\tau (\delta^\mu\_\phi \delta^\delta\_\theta - \delta^\mu\_\theta \delta^\delta_\phi) - \delta^\gamma\_\phi (\delta^\mu\_\tau \delta^\delta\_\theta - \delta^\mu\_\theta \delta^\delta\_\tau) + \delta^\gamma\_\theta (\delta^\mu\_\tau \delta^\delta\_\phi - \delta^\mu\_\phi \delta^\delta\_\tau) \right) \\
\end{aligned}
$$

************************************************************************

## Extrinsic Curvature Identities

The source term of the energy equation involves the extrinsic curvature. Defined in terms of the 3+1 formalism quantities, the extrinsic curvature is

$$
\begin{aligned}
K\_{ij} &= -\frac{1}{2\alpha}\left( \partial\_t \gamma\_{ij} - \nabla\_i\beta\_j - \nabla\_j\beta\_i \right) \\
&= -\frac{1}{2\alpha}\left( \partial\_t \gamma\_{ij} - \partial\_i\beta\_j - \partial\_j\beta\_i + 2\Gamma^k\_{ij}\beta\_k \right)
\end{aligned}
$$

As for how the extrinsic curvature enters into the energy equations, it involves several relations between it and the other quantities which we must show. First, consider the contraction of the Christoffel symbol with $\beta^i \beta^j$:

$$
\begin{aligned}
\beta^j \Gamma^k\_{ij}\beta\_k &= \beta^j \beta^k \left( \gamma\_{k i,j} + \gamma\_{k j,i} - \gamma\_{i j,k} \right) \\
&= \beta^j \beta^k \gamma\_{k j,i} \\
&= \alpha^2 \left( \gamma^{jk} - g^{jk} \right) \gamma\_{k j,i} \\
&\propto \gamma^{jk}\partial\_i \gamma\_{k j} - g\_{jk} \partial\_i \gamma^{k j} \\
&\propto \gamma^{jk}\partial\_i \gamma\_{k j} - \gamma\_{jk} \partial\_i \gamma^{k j} \\
&\propto \gamma^{jk} \partial\_i \gamma\_{k j} - \gamma^{jk} \partial\_i \gamma\_{k j} \\
&= 0
\end{aligned}
$$

The change $g_{jk}\rightarrow\gamma_{jk}$ is allowed because the 3-metric is identical to the 4-metric with only spatial indices. We can use this to find a relationship between the partial derivative of $\beta_j$ and the extrinsic curvature:

$$
\begin{aligned}
\beta^i \beta^j \partial\_i \beta\_j &= \beta^i \beta^j \left( 2\alpha K\_{ij} + \partial\_t \gamma\_{ij} - \partial\_j\beta\_i + 2\Gamma^k\_{ij}\beta\_k \right) \\
&= \beta^i \beta^j \left( 2\alpha K\_{ij} + \partial\_t \gamma\_{ij} - \partial\_i\beta\_j + 2\Gamma^k\_{ij}\beta\_k \right) \\
&= \beta^i \beta^j \left( 2\alpha K\_{ij} + \partial\_t \gamma\_{ij} \right) - \beta^i \beta^j\partial\_i\beta\_j \\
&= \beta^i \beta^j \left( \alpha K\_{ij} + \frac{1}{2}\partial\_t \gamma\_{ij} \right) \\
&= \beta^i \beta^j \alpha K\_{ij}
\end{aligned}
$$

where in the second step we use the symmetry of $\beta^i \beta^j$. The final step uses the same trick as with $\beta^j \Gamma^k_{ij}\beta_k$, just with the derivative being $\partial_t$ instead of $\partial_i$.