## Problem

**Target**: poliastro 0.6

The `twobody` package suffers from circular imports and the plotting code does too much.

### Explanation

In [31159b9](https://github.com/poliastro/poliastro/commit/31159b95d33a1e9f7a27b678ec1c9272527d3fe1) the `twobody` package was split into modules, leaving a `State` class and several specefic subclasses for each representation of a state (position & velocity, classical elements and equinoctial elements). The problem is that putting the imports at the beginning was leading to circular import problems, and therefore they had to be written at the bottom:

https://github.com/poliastro/poliastro/blob/0c6062e/src/poliastro/twobody/core.py#L384

On the other hand, to avoid too many propagations the plotting code is taking advantage of the classical elements to sample the orbit, hence replacing a proper propagation function.

https://github.com/poliastro/poliastro/blob/0c6062e/src/poliastro/plotting.py#L98-L117

This is clearly a hack and a failure to separate concerns, as well as a possible example of premature optimization.

Finally, with the current codebase there is no API to plot orbital segments, resulting in noisy plots that are difficult to read.

![Orbit](https://pbs.twimg.com/media/CngdRUNWcAAxNW6.jpg)

## Solution

The following steps were planned to solve the problem:

* Decouple `State` so no more circular imports are needed.
  - Perhaps separate a `State` factory from the base methods that shall be overridden.
* Move PQW conversion outside of plotting in anticipation of a future framework for reference systems conversion ([#108](https://github.com/poliastro/poliastro/issues/108)).
* Export `State` propagation as a dataframe or another format that is easy to manipulate.
  - Maybe an intermediate object will be needed?
* Use this intermediate representation for plotting, thus allowing poliastro to plot just orbital segments.

### Practical issues

The `State` class, which serves as parent, has two methods, `propagate` and `apply_maneuver`, that make use of the factory constructors and therefore complicate the separation:

https://github.com/poliastro/poliastro/blob/0c6062e/src/poliastro/twobody/core.py#L325-L363

In fact, after a trivial separation these are the only ones that lead to failing tests.

## References

These resources and codebases served as help or inspiration:

* About proper object design https://glyph.twistedmatrix.com/2016/08/attrs.html
* The refactor of the LTI code in the `scipy.signal` package https://github.com/scipy/scipy/pull/4881
* Explanation of circular import pitfalls https://gist.github.com/datagrok/40bf84d5870c41a77dc6
* The `SkyCoord` object in astropy http://docs.astropy.org/en/v1.2.1/coordinates/skycoord.html
* Some issues regarding the support for velocities in astropy https://github.com/astropy/astropy/issues/3544 https://github.com/astropy/astropy/issues/4344 https://github.com/astropy/astropy/pull/5231