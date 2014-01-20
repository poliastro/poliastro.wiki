This is a rough idea on how I'd like to solve the problem of putting a satellite in a frozen orbit with a = 7000 km and i = 80 degrees from a parking circular orbit of h = 500 km and i = 30 degrees. As a first step, I'm finding out **which is the best method to reach the optimal circular orbit previous to the eccentricity correction**.

Notice that I don't know in advance the size of that orbit (it's part of the question), so for now I can assume it will have a = 7000 km, though this is not the correct answer.

```
from poliastro import *

parking = State.circular(Earth, alt=500 * u.km, i=30 * u.deg)
final_circular = State.circular(Earth, a=7000 * u.km, inc=80 * u.deg,
                                arglat=180 * u.deg)  # Notice I'm setting arglat in advance

# Option a) bielliptic transfer + inclination change

# Here I may try some different values for the intermediate
# transfer orbit. *Or* I can create a function to verify
# in which conditions this is preferable to a Hohmann transfer.

# Option b) Hohmann transfer + inclination change

# I first considered defining the final frozen orbit and obtaining
# the previous circular one using `.circularize()`, but it proved to
# be a source of complications so I should
# probably not rely on the final position in the very
# first place.

intermediate_1 = State.circular(Earth, a=7000 * u.km, inc=30 * u.deg,
                                arglat=180 * u.deg)

man_hohmann = Maneuver.compute(parking, intermediate_1, method='hohmann')
# I specified coaligned positions in advance so no problems here.
# For discussion about relaxation of this condition see notes.

# The point is that here I *know* the intermediate steps, I just
# want to compute the cost of the corresponding maneuvers!

# Now comes the next question: the change of inclination
man_1 = man_hohmann + Maneuver.compute(intermediate_1, final_circular,
                                       method='inclination-only')

man_1 = man_hohmann + Maneuver.change_inclination(intermediate_1, inc=80 * u.deg)

# Dismissed, see notes
#ss_changed, man_inc = intermediate_1.change_inc(80 * u.deg)
#man_1 = man_hohmann + man_inc
#ss_changed, man_inc = intermediate.change(inc=80 * u.deg)
#man_1 = man_hohmann + man_inc

```

### Inclination change

Notice that an inclination change can occur only at the nodes!

* Option 1: Big overkill. I have to check if initial and final orbit exactly the same (except inclination) and if I am at the nodes. Pro: not a new function to learn.
* Option 2: Seems the most reasonable. Keeps the code in the same place. I could even wait for a nodal crossing, thus returning a delayed maneuver. I don't like the wording right now, but that's fair.
* Option 3 and 4: Obvious syntax burden, mixes responsibilities and invites to think about other strange changes. I think I should completely dismiss the idea of having these sort of methods there.

Chosen `Maneuver`, perhaps I should relax the assumption that `compute` must accept two `State`s. See it this way:

* To compute a change of inclination, I can just pass the initial state, the new inclination (or delta).
* To compute a Hohmann transfer, I can just pass the initial state and the new semimajor axis, which is the only thing I care.
* To compute a bielliptic transfer, do like Hohmann but with the additional intermediate semimajor axis.

Advantages:

* Less preconditions to check.
* Less initialization.
* The method stops getting in my way, and starts actually helping me.

I could even forget about `compute` altogether and provide ad-hoc methods, which need-not a common interface:

```
Maneuver.inclination(state1, inc=state1.inc + 5 * u.deg)
Maneuver.hohmann(state1, a=9000 * u.km)  # Accepts a, p, R...? -> Complicates code
Maneuver.bielliptic(state1, a_i=20000 * u.km, a=9000 * u.km)  # Watch out with the naming
Maneuver.lambert(state1, state2)  # Two full timed states
```

Plus, it's nice to have the possibility to accept several parameters, but be careful because it complicates the code.

## Other ideas

* `Maneuver` objects can be sliceable! I just have to [define the `__getitem__` method](http://docs.python.org/3/reference/datamodel.html#object.__getitem__) or subclass conveniently.
* Now that I think of it... aren't `Maneuver` objects just tuples? **Answer**: No! they also define properties/methods like `total_cost` and `total_time_of_flight`.
* It got obvious I didn't put too much thinking on the implementation on `Maneuver` yet, but be sure don't overcomplicate the thing because it's seriously dangerous - i.e. no `__slots__` or strange things.
* I don't think I should take perturbations into account at this point. The real problem of finding a maneuver involves iterating, or nonlinear optimization techniques, to which this would be just a starting point.
* If `State`s are immutable (which of course they should) there's no problem in returning a different object with a method, see http://stackoverflow.com/questions/13062423/is-making-in-place-operations-return-the-object-a-bad-idea and http://en.wikipedia.org/wiki/Command-query_separation, so I think it's okay to just leave `frozen.circularize()`.
* Should the condition of coaligned positions be relaxed when computing the Hohmann transfer?
  * Return `Maneuver([(0, dv1), (t_transfer_hohmann, dv2), (t_propagation, 0)])` to still reach the final state.
  * Not reach the final state, but one in the same orbit with a different position. Awkward.
* What happened to the old idea of summing `State1 + Maneuver = State2`? **Answer**: see [[API Refactor: Maneuver objects]] for the definition of the `perform()` method.
* Should `Maneuver.compute` return a `Maneuver` **and** the final `State`? **Answer**: Not really, I'm already providing it as argument.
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