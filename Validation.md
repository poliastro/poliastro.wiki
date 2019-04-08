_Validation is hard._ The current approach in poliastro is to add unit tests that check whether poliastro gives the same result as the solved examples of popular Astrodynamics textbooks (see and http://docs.poliastro.space/en/latest/references.html#books-and-papers).

However, it's unlikely that we will find textbook examples for slightly complicated things. There is very little material between extremely simple examples and full fledged simulations made for operational purposes. This is why we need to validate poliastro against external software.

The simplest approach I can think of is:

1) Run a simulation with some external software: SPICE, GMAT or STK (see below).
2) Copy-paste the results and hardcode them in the test.

However, it is a requirement to have a reproducible way to generate these values. If we start adding tests to poliastro like this one:

```
def test_propagation_something(...):
    # Values from a simulation in STK
    a = 1.09823095
```

and the user has no way to recover those hardcoded values, then everything is black magic and there is absolutely no reason anyone should trust our results. This is why scripting the simulations is important. 

### Available software

These are our options:

* SPICE is available free of charge and has a nice Python interface (SpiceyPy http://spiceypy.readthedocs.io/), so it's the perfect candidate. Unfortunately, I was not able to sort out the installation on Windows for the conda-forge packages (see discussion in https://github.com/conda-forge/staged-recipes/pull/4115) so for the moment the only option is to use the original installation procedure http://spiceypy.readthedocs.io/en/master/installation.html#installation
* GMAT is scriptable and free (http://www.gmatcentral.org/), which makes it nice (see https://gist.github.com/Juanlu001/9c97a06dfea80488b39d14e5624f7a6b). However, it sometimes crashes and ~doesn't look like it's actively maintained~ the contributor documentation is outdated (http://bugs.gmatcentral.org/projects/GMT/issues/GMT-6511). It even has Python scripting, although with some caveats (http://forums.gmatcentral.org/viewtopic.php?f=48&t=49258).
* STK is the commonly used commercial solution (https://agi.com/products/engineering-tools). It has a free of charge version, it's very powerful and it's scriptable (http://help.agi.com/stkdevkit/index.htm#stkObjects/ObjModPythonCodeSamples.htm). However, its major drawback is that it works only on Windows and probably has the typical restrictions for USA military things (perhaps it cannot be used in Iran, Syria...?)
* Orekit is an open-source space dynamics library written in Java. A Python wrapper is maintained by [@petrushy](https://github.com/petrushy) (https://gitlab.orekit.org/orekit-labs/python-wrapper), which allows to include Orekit in the test cases.