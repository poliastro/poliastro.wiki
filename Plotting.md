# Goals

Orbit visualization or plotting is **essential** to any Astrodynamics analysis. poliastro should make it trivial.

* Plotting a single orbit with all the necessary information should be _one line of code_, ideally _not requiring an extra import_
* Plotting should work in 3D as well as 2D
* Plotting in the notebook should be _interactive_ and allow zoom, pan, show/hide of individual elements... While plot outside the notebook should remain straightforward
* Plots containing several orbits should be informative and prevent common mistakes (see [[Plotting multiple orbits: use cases]])
* Plotting should be flexible enough so power users can customize the results as much as they can
* Plotting should follow common patterns already found in other Python projects, for example pandas

# Current status

```python
from poliastro.examples import iss
from poliastro.plotting import plot

plot(iss)
```

# Ideas

## Plotting a single orbit

```python
from poliastro.examples import iss

iss.plot()
```

* If possible, we should avoid circular dependencies between `poliastro.plotting` and `poliastro.twobody.Orbit` (or ugly imports will be needed)
* To separate interactive vs batch workflows, should we do automatic backend selection? Add an extra parameter to `Orbit.plot`? Offer a totally different API instead?