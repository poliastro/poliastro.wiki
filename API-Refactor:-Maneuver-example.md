This is a rough idea on how I'd like to solve the problem of putting a satellite in a frozen orbit with a = 7000 km and i = 80 degrees from a parking circular orbit of h = 500 km and i = 30 degrees.

```
from poliastro import *

parking = State.circular(Earth, alt=500 * u.km, i=30 * u.deg)
# This is interesting: with this parameters, I should be able
# to find out the eccentricity using the classical formulation.
# In case it is not possible with these parameters, and exception
# should be raised. But what if there are two possibilities?
#frozen = State.frozen(Earth, a=7000 * u.km, i=80 * u.deg)

# Option a) bielliptic transfer + inclination change
# Here I may try some different values for the intermediate
# transfer orbit. *Or* I can create a function to verify
# in which conditions this is preferable to a Hohmann transfer.

# Option b) Hohmann transfer + inclination change
final_circular = frozen.circularize()  # One way
final_circular = State.circularize(frozen)  # Another way
# The point here is that the returned state will be in
# any position, which makes it difficult to then pass it
# to a Hohmann transfer:
man1 = Maneuver.compute(parking, final_circular, method='hohmann')
# This will likely raise an Exception for not being coaligned
# positions.
# I can see the current way of computing the Hohmann transfer gets on
# my way every time. Should I probably relax the assumption
# of coaligned positions? After all, from the point I'm on the
# right orbit I just have to wait for some time (given that
# there are no perturbations, which I'm not dealing with so far)
# Or maybe return something like this:
# Maneuver([(0, dv1), (t_transfer_hohmann, dv2), (t_propagation, 0)])
# Think about it.

# Watch out, we got a badass over here!
final_circular_apsis = parking + man1[:2]

```

Ideas from this:

* `Maneuver` objects can be sliceable! I just have to [define the `__getitem__` method](http://docs.python.org/3/reference/datamodel.html#object.__getitem__) or subclass conveniently.
* Now that I think of it... aren't `Maneuver` objects just tuples? **Answer**: No! they also define properties/methods like `total_cost` and `total_time_of_flight`.
* It got obvious I didn't put too much thinking on the implementation on `Maneuver` yet, but be sure don't overcomplicate the thing because it's seriously dangerous - i.e. no `__slots__` or strange things.
* I don't think I should take perturbations into account at this point. The real problem of finding a maneuver involves iterating, or nonlinear optimization techniques, to which this would be just a starting point.
* The computation of the Hohmann transfer as seen above between non-coaligned positions is not trivial, but certainly feasible I think.
* What happened to the old idea of summing `State1 + Maneuver = State2`? **Answer**: it assumes a propagator (though I sait I wouldn't consider perturbations yet), and plus it invites to think `State1 - State2` equals something, which indeed is a call to `Maneuver.compute`. Therefore there's a function somewhere that does exactly this, and should be present before any syntactic sugar is added.