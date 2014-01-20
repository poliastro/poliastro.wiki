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

man = Maneuver(parking).hohmann(a=7000 * u.km).inclination(inc=80 * u.deg)
man.total_cost()
man.time_of_flight()
man.final_state()

man0 = Maneuver(parking, [])
assert (parking, []) == man0
man1 = man0.hohmann(a=7000 * u.km)
assert (parking, [(0, dv1), (t_trans, dv2)]) == man1
man2 = man1.inclination(inc=80 * u.deg)
assert (parking, [...]) == man2

# Notice that I discourage sum ( man0 + man1 ) and mutability ( man0.extend() )
# Notice that I know nothing about the intermediate states, though I can
# compute them if I feel inclined to do so:
man1.final_state()
man2.final_state()

# I can even do this:
man2_bis = Maneuver(*man1).inclination(inc=80 * u.deg)
# Internally computing the intermediate state
assert man2_bis == man2
# This works because of unpacking. I can save the * to the user
# providing a more flexible API though, but it's not worth it.
man = Maneuver(parking).hohmann(a=7000 * u.km)
                       .inclination(inc=80 * u.deg)
                       .circularize()  # Notice I added this here

man.states()  # Compute all intermediate states, including first and last
# Internally, this is just propagating.
# I can see you whining because you may compute states twice -
# fear no more! You can cache them in the implementation.
man.states()[-1]  # Also works for final state

# The only problem I see right now is that it's difficult
# to decouple propagation from maneuver computation. People
# might end up doing this to propagate an orbit:
Maneuver(state, [(1 * u.h, [0, 0, 0] * u.km / u.s)]).final_state()

# IDEA! Pass the propagator as a first argument, or leave it by default!
from propagators import kepler
Maneuver(state, propagator=kepler)
# All subsequent chained methods use the same propagator
man0.propagate()  # Finds final state (parking in this case)
man1.propagate()  # Finds final state (state after Hohmann transfer)
man2.propagate()  # Finds final state
man2.propagate(t=man2.tof)  # Finds final state
man2.propagate(t=2 * u.h)  # State after two hours (can be before or after final state)

# So what if I change the bloody name and just call it Orbit?
final = Orbit(parking).hohmann(a=7000 * u.km).propagate()

# The only problem I see is that, if I specify a dt, the final state
# might not be covered
Orbit(parking).hohmann(a=7000 * u.km).propagate(dt=1000 * u.year)  # What should this be?

```

## Recap

After the [[API Refactor: Summary and recap]], new ideas:

```
parking = State.circular(Earth, alt=500 * u.km, i=30 * u.deg, arglat=180 * u.deg)

man_hohmann = Maneuver.hohmann(parking, a=7000 * u.km)  # Going back to what I had

orbit = Orbit(parking)  # I can also forget about chaining
orbit.add_maneuver(man_hohmann)
orbit.propagate()

transfer_orbit = orbit.state

man_inc = Maneuver.inclination(transfer_orbit, inc=80 * u.deg)

orbit.add_maneuver(man_inc)
orbit.propagate()

# I see no direct way to compute total cost or time of flight

final = orbit.state

```

## Other ideas

* Are `Maneuver` objects mutable?
* It got obvious I didn't put too much thinking on the implementation on `Maneuver` yet, but be sure don't overcomplicate the thing because it's seriously dangerous - i.e. no `__slots__` or strange things.
* I don't think I should take perturbations into account at this point. The real problem of finding a maneuver involves iterating, or nonlinear optimization techniques, to which this would be just a starting point.

****

Related:

* There's tons of duplicated code in Hohmann transfers, bielliptic transfers and just circularization maneuvers because all involve similar operations. I see an opportunity to refactor.

****


Crazy idea while I was thinking of SimPy and generators:

```
orbit = Orbit(parking).hohmann(a=7000 * u.km)
                      .inclination(inc=80 * u.deg)
                      .circularize()

for event in orbit.events():
    print(event)
    orbit.propagate(until=event)  # Orbit is stateful!

```