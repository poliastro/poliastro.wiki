This is a rough idea on how I'd like to solve the problem of putting a satellite in a frozen orbit with a = 7000 km and i = 80 degrees from a parking circular orbit of h = 500 km and i = 30 degrees. As a first step, I'm finding out **which is the best method to reach the optimal circular orbit previous to the eccentricity correction**.

Notice that I don't know in advance the size of that orbit (it's part of the question), so for now I can assume it will have a = 7000 km, though this is not the correct answer.

```
from poliastro import *

parking = State.circular(Earth, alt=500 * u.km, i=30 * u.deg, arglat=180 * u.deg)

# Option a) bielliptic transfer + inclination change

pass

# Here I may try some different values for the intermediate
# transfer orbit. *Or* I can create a function to verify
# in which conditions this is preferable to a Hohmann transfer.

# Option b) Hohmann transfer + inclination change

# I first considered defining the final frozen orbit and obtaining
# the previous circular one using `.circularize()`, but it proved to
# be a source of complications so I should
# probably not rely on the final position in the very
# first place.

# Options

man_hoh, intermediate_1 = Maneuver.hohmann(parking, a=7000 * u.km)
man_inc, final_circular = Maneuver.inclination(intermediate_1, inc=80 * u.deg)
man_b = man_hoh + man_inc
# Fair enough

# Wouldn't it be awesome to do *Maneuver chaining* though? I see a pattern
# here: I always seek the initial and final state of the Maneuver. Maybe
# it doesn't make sense to not store them.

man_b, final_circular = Maneuver.hohmann(parking, a=7000 * u.km)
                                .inclination(inc=80 * u.deg)

#man_b = Maneuver.hohmann(parking, a=7000 * u.km)
#intermediate_1 = man_b.perform(parking)  # Notice the intermediate calculation
#man_b += Maneuver.inclination(intermediate_1, inc=80 * u.deg)
# Dismissed - don't like to repeat parking twice

#man_b = Maneuver.hohmann(parking, a=7000 * u.km)
#man_b += Maneuver.inclination(man_b.final_state, inc=80 * u.deg)  # Notice how this is the same as above
# Dismissed - final state depends on initial state, Maneuvers are free of that

#man_b, intermediate_1 = Maneuver.hohmann(parking, a=7000 * u.km)
#man_b += Maneuver.inclination(intermediate_1, inc=80 * u.deg)[0]  # Notice the ugly index
# Dismissed - don't like the ugly index

#man_b = Maneuver.hohmann(parking, a=7000 * u.km)
#man_b.extend(Maneuver.inclination, inc=80 * u.deg)  # Notice the weird syntax
#man_b = Maneuver.hohmann(parking, a=7000 * u.km)
#man_b.extend(man_b.inclination, inc=80 * u.deg)  # Notice how this is slightly briefer and weirder
# Dismissed - weird

#man_b = Maneuver.hohmann(parking, a=7000 * u.km)
#man_b += man_b.inclination(inc=80 * u.deg)  # Notice the implicit thing
# Here Maneuver.inclination and Maneuver().inclination mean different things I think...
# Dismissed - failed semantics

```

## Other ideas

* Are `Maneuver` objects mutable?
* `Maneuver` objects can be sliceable! I just have to [define the `__getitem__` method](http://docs.python.org/3/reference/datamodel.html#object.__getitem__) or subclass conveniently.
* Now that I think of it... aren't `Maneuver` objects just tuples? **Answer**: No! they also define properties/methods like `total_cost` and `total_time_of_flight`.
* It got obvious I didn't put too much thinking on the implementation on `Maneuver` yet, but be sure don't overcomplicate the thing because it's seriously dangerous - i.e. no `__slots__` or strange things.
* I don't think I should take perturbations into account at this point. The real problem of finding a maneuver involves iterating, or nonlinear optimization techniques, to which this would be just a starting point.
* If `State`s are immutable (which of course they should) there's no problem in returning a different object with a method, see http://stackoverflow.com/questions/13062423/is-making-in-place-operations-return-the-object-a-bad-idea and http://en.wikipedia.org/wiki/Command-query_separation, so I think it's okay to just leave `frozen.circularize()`.
* Should the condition of coaligned positions be relaxed when computing the Hohmann transfer?
  * Return `Maneuver([(0, dv1), (t_transfer_hohmann, dv2), (t_propagation, 0)])` to still reach the final state.
  * Not reach the final state, but one in the same orbit with a different position. Awkward.
* What happened to the old idea of summing `State1 + Maneuver = State2`? **Answer**: see [[API Refactor: Maneuver objects]] for the definition of the `perform()` method.
* Should `circularize` be part of `State` objects (hence returning the circularized state) or the `Maneuver` objects (hence returning the necessary maneuver)? Or, similarly as the question above, should really be in `Maneuver` and return both? Because:
  * `state.circularize()` returning `State, Maneuver` feels weird. **Note**: Or maybe not, if all the *methods* of a `State` which change it must return the corresponding `Maneuver` too.
    * This invites to other methods like `state.change_inclination()` or `state.change_ANY_PROPERTY()`. Beware.
  * Having `state.circularize()` return `State` and `Maneuver.circularize(state)` return `Maneuver` feels horrible and probably should not exist.

****

Related:

* There's tons of duplicated code in Hohmann transfers, bielliptic transfers and just circularization maneuvers because all involve similar operations. I see an opportunity to refactor.

To create a frozen orbit:

```
# This is interesting: with this parameters, I should be able
# to find out the eccentricity using the classical formulation.
# In case it is not possible with these parameters, and exception
# should be raised. But what if there are two possibilities?
#ss_final = State.frozen(Earth, a=7000 * u.km, i=80 * u.deg)
```