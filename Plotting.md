# Goals

Orbit visualization or plotting is **essential** to any Astrodynamics analysis. poliastro should make it trivial.

* Plotting a single orbit with all the necessary information should be _one line of code_, ideally _not requiring an extra import_
* Plotting should work in 3D as well as 2D
* Plotting in the notebook should be _interactive_ and allow zoom, pan, show/hide of individual elements... While plot outside the notebook should remain straightforward
* Plots containing several orbits should be informative and prevent common mistakes (see [[Plotting multiple orbits: use cases]])
* Plotting should be flexible enough so power users can customize the results as much as they can
* Plotting should follow common patterns already found in other Python projects, for example pandas