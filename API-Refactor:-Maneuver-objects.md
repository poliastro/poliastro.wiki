The `Maneuver` objects would represent a transition between two states via an intermediate set of instantaneous burns.

It's easy to simply store Δv and Δt: this way, the maneuver is always possible.

`man = Maneuver([(dt_1, dv_1), (dt_2, dv_2)])`

Notice I can have a nonzero `dt_1` if I want to specify a `Maneuver` whose application is delayed in time from the initial state. Otherwise I can just set it to 0. Besides, as explained in [[API Refactor: Summary and recap]] there is no knowledge about propagation here - it belongs to `Orbit` objects, best showcased in [[API Refactor: Maneuver example]].

There are several helper functions to compute the impulses from well known maneuvers:

```
from poliastro import *

Maneuver.inclination(state1, inc=state1.inc + 5 * u.deg)
Maneuver.hohmann(state1, a=9000 * u.km)
Maneuver.bielliptic(state1, a_i=20000 * u.km, a=9000 * u.km)
Maneuver.lambert(state1, state2)  # Two full timed states
```

### Properties and methods

Some properties and methods:

* `.combine()`: performs a vector sum of adjacent impulses to reduce total cost. Returns a new `Maneuver`.
* `.total_cost`
* `.time_of_flight`

****

Consider that a `Maneuver` can be represented too as a vector of times and a vector of Δv. This is interesting because imagine I have a dense vector of times and all Δv are zero: **the use case for plotting an orbit**! And I can extend this approach for the case when there are actual burs too and plot a complete mission. Think about it: this is a hint that a Maneuver can be a more general form of something (or a subclass or something).

***

**Future**: It's easy to extend this concept to continuous-thrust maneuvers. Possibility would be admitting (t, Δv, duration=0) or (t, `Impulse`) to generalize for non instantaneous burns.

### Continuous thrust

The `Maneuver` code is aging already. Some pending issues:

* [ ] Fix class docstring
* [ ] Prepare for continuous thrust to introduce duration of impulse
* [ ] Rethink indexing
* [ ] Prevent units from messing up as shown in http://poliastro.github.io/user_guide.html#changing-the-orbit-maneuver-objects
* [ ] Enhance instantiation

Notice that if you just provide a starting time, a magnitude and a duration *you are implying a certain control law*. For instance, orekit only implements constant thrust maneuvers:

https://www.orekit.org/forge/projects/orekit/wiki/Forces

You can state that limitation and make the impulse tangent to the velocity, but then documenting an alternative approach would be nice.

**Note**: In your implementation the impulses already have a direction, because they are vectors! Moreover: they are changes in velocity, and not accelerations (as would be natural for low thrust maneuvers). Perhaps a totally different class is needed.

**Idea**: Perhaps the laws for applying a `Maneuver` should be in the `Maneuver` object itself, or rather in its individual impulses.