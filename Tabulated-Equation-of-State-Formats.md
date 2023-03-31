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
| logtemp | $\log T$ | Natural logarithm of the temperature (in MeV) |
| ye | $Y_{\rm e}$ | The electron fraction |
| logpress | $\log P$ | Natural logarithm of the pressure (in cgs units) |
| logenergy | $\log(\epsilon+\epsilon_{0})$ | Natural logarithm of the specific internal energy (in cgs units) |
| energy_shift | $\epsilon_{0}$ | Shift added to the energy to avoid negative arguments in the logarithm |
| entropy | $S$ | The entropy |
| mu_e | $\mu_{\rm e}$ | The chemical potential of the electron |
| mu_e | $\mu_{\rm e}$ | The chemical potential of the electron |
