The `Maneuver` objects would represent a transition between two states via an intermediate set of instantaneous burns.

As explained in [[API Refactor: State objects]] I first thought of `Maneuver` objects in this way:

`Maneuver([(ss_1, dv_1), (ss_2, dv_2), (ss_3, dv_3)])`

That is: a Δv is performed at a specific `State`. But I found this can be problematic in some ways:

* There's a chance someone tries to build an impossible `Maneuver`, i.e. `ss_2` is unreachable from `ss_1`. I would have to check within a given tolerance at instantiation time.
* This checking depends strongly on the propagator. It's clear that perturbations would affect the `Maneuver`.

Instead, I came up with another idea: it's way simpler to just store Δv and Δt. This way, the maneuver is always possible, and to compute the intermediate states I could just simply do something like this:

`ss_initial, ss_a, ss_b, ss_final = Maneuver([(dt_1, dv_1), (dt_2, dv_2)]).perform(ss_initial)`

Notice I can have a nonzero `dt_1` if I want to specify a `Maneuver` whose application is delayed in time from the initial state. Otherwise I can just set it to 0.

**Note**: This `.perform()` operation is less trivial than it seems, and involves selecting a method of propagation. Beautiful.

The only question that remains is if I should also return the initial state. Or I can even make `State` also hold vector values, like `Time` objects, see [[API Refactor: State objects]].

****

Consider that a `Maneuver` can be represented too as a vector of times and a vector of Δv. This is interesting because imagine I have a dense vector of times and all Δv are zero: **the use case for plotting an orbit**! And I can extend this approach for the case when there are actual burs too and plot a complete mission. Think about it: this is a hint that a Maneuver can be a more general form of something (or a subclass or something).

***

**Future**: It's easy to extend this concept to continuous-thrust maneuvers.