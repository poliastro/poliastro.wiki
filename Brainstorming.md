## Mini roadmap

## Ideas

* Groundtracks
* Phasing satellites
* Efficiency of deorbiting methods

**Subclassing `State`**: The absence of a period in hyperbolic and parabolic orbits triggered the idea of making subclasses of States with extra properties. However, this complicates things because in that case a Maneuver could change the class of a State.