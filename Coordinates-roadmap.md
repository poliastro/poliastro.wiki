* [x] Improve SpiceyPy package to work also on Windows (https://github.com/conda-forge/cspice-feedstock and https://github.com/conda-forge/spiceypy-feedstock)
* [ ] Contribute new reference frames back to astropy.coordinates https://github.com/astropy/astropy/pull/6508#issuecomment-349755041
* [ ] Create a validation framework against SPICE for all dynamical and planetary based reference frames https://github.com/poliastro/poliastro/issues/109
* [ ] Include reference frames as part of `Orbit` objects, perhaps making them a `*Representation` object from astropy.coordinates https://github.com/poliastro/poliastro/issues/257
* [ ] Stabilize the conversion machinery between all the new frames (i.e. merge the poliastro.coordinates and poliastro.frames modules)
* [ ] Use these new frames in plotting instead of the (p, q, w) tuple https://github.com/poliastro/poliastro/blob/4cb694af1ddbd7d6d6b21965b8a6d93f3c35bc84/src/poliastro/plotting.py#L86-L102