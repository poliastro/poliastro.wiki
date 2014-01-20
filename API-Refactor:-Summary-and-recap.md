* `State` objects store coordinates and are responsible of conversion between them.
* `Maneuver` objects describe maneuvers: changes in the orbit at a point in time. They are an ordered list of pairs (t, Δv). They know nothing about propagation<sup>*</sup>.
* `Orbit` objects depart from a `State` and are responsible of propagation, with possible intermediate `Maneuvers`: they are kind of a description of the mission, and are subject to plotting.

<sup>*</sup>**Note**: Possible future expansion would be admitting (t, Δv, duration=0) or (t, `Impulse`) to generalize for non instantaneous burns.