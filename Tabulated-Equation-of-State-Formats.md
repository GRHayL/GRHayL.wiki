We provide an overview of how to handle equation of state (EOS) tables. All examples will use `Python` since the programs are simpler to implement and we can focus our discussion on specific details of the files.

# HDF5

The contents of [HDF5](https://www.hdfgroup.org/solutions/hdf5/) tables are assumed to match the ones in [stellarcollapse](https://stellarcollapse.org). These tables provide hydrodynamic quantities as functions of $(\rho, T, Y_{\rm e})$ — the baryonic density, temperature, and electron fraction, respectively. The files are expected to have (at least) the following datasets:

```Python
>>> from h5py import File as h5f
>>> with h5f("Hempel_SFHoEOS_rho222_temp180_ye60_version_1.1_20120817.h5", "r") as table:
...     print(table.keys())
... 
<KeysViewHDF5 ['Abar', 'X3he', 'X4li', 'Xa', 'Xd', 'Xh', 'Xn', 'Xp', 'Xt', 'Zbar', 'cs2', 'dedt', 'dpderho', 'dpdrhoe', 'energy_shift', 'entropy', 'gamma', 'logenergy', 'logpress', 'logrho', 'logtemp', 'mu_e', 'mu_n', 'mu_p', 'muhat', 'munu', 'pointsrho', 'pointstemp', 'pointsye', 'timestamp', 'ye']>
```

Note, however, that the gems in `GRHayL` do not require all of these quantities. The core quantities are:

| Table key | Quantity | Description | 
|:---------:|:--------:|:------------|
| logrho | $\log \rho$ | Natural logarithm of the density (in ${\rm g/cm^{3}}$) |
| logtemp | $\log T$ | Natural logarithm of the temperature ($T$ in MeV) |
| ye | $Y_{\rm e}$ | The electron fraction |
| logpress | $\log P$ | Natural logarithm of the pressure ($P$ in ${\rm dyne/cm^{2}}$) |
| logenergy | $\log(\epsilon+\epsilon_{0})$ | Natural logarithm of the specific internal energy ($\epsilon$ in ${\rm erg/g}$) |
| energy_shift | $\epsilon_{0}$ | Shift added to the energy to avoid negative arguments in the logarithm (in ${\rm erg/g}$) |
| entropy | $S$ | The specific entropy (in $k_{\rm b}/$ baryon) |
| mu_e | $\mu_{\rm e}$ | The chemical potential of the electron (in MeV) |
| mu_n | $\mu_{\rm n}$ | The chemical potential of the neutron (in MeV) |
| mu_p | $\mu_{\rm p}$ | The chemical potential of the proton (in MeV) |
| munu | $\mu_{\nu}$ | The chemical potential of the neutrino $\mu_{\nu} = \mu_{\rm n} - \mu_{\rm p} + \mu_{\rm e}$ (in MeV) |
| muhat | $\hat\mu$ | The quantity $\hat\mu = \mu_{\rm n} - \mu_{\rm p}$ (in MeV) |
| cs2 | $c_{\rm s}^{2}$ | The speed of sound squared (in ${\rm cm^{2}/s^{2}}$) |
| xn | $X_{\rm n}$ | The neutron mass fraction |
| xp | $X_{\rm p}$ | The proton mass fraction|
| xa | $X_{\rm a}$ | The alpha particle mass fraction |
| xh | $X_{\rm h}$ | The heavy nuclei mass fraction |
| xl | $X_{\rm l}$ | The light nuclei mass fraction |

# ASCII

The contents of ASCII tables are expected to match those of the 3D tables available in the [CompOSE database](https://compose.obspm.fr/). More specifically, for a given equation of state `eos`, the following files are required:

* `eos.t` — contains the temperature in MeV
* `eos.nb` — contains the baryon number density in ${\rm fm^{-3}}$
* `eos.yq` — contains the charge fraction of strongly interacting particles
* `eos.thermo` — contains pressure per baryon, entropy per baryon, scaled baryon chemical potential, scaled charge chemical potential, scaled effective lepton chemical potential, scaled free energy per baryon, and scaled internal energy per baryon.
* `eos.compo` —  contains the mass fractions

Most of these quantities require adjustments to match those obtained from the HDF5 tables. Here we describe the necessary conversions.

## `eos.t`, `eos.nb`, and `eos.yq`

All these files are quite simple to read. Here is an example using [this table](https://compose.obspm.fr/eos/141):

```Python
>>> t  = loadtxt("eos.t")
>>> nb = loadtxt("eos.nb")
>>> yq = loadtxt("eos.yq")
>>> n_t , t  = int(t[1] ),  t[2:]
>>> n_nb, nb = int(nb[1]), nb[2:]
>>> n_yq, yq = int(yq[1]), yq[2:]
>>> if n_t==len(t) and n_nb==len(nb) and n_yq==len(yq):
...     print("Successfully read in eos.t, eos.nb, and eos.yq")
...     print("n_t  =", n_t)
...     print("n_nb =", n_nb)
...     print("n_yq =", n_yq)
... 
Successfully read in eos.t, eos.nb, and eos.yq
n_t  = 163
n_nb = 391
n_yq = 66
```
