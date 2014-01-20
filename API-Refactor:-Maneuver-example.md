This is a rough idea on how I'd like to solve the problem of putting a satellite in a frozen orbit with a = 7000 km and i = 80 degrees from a parking circular orbit of h = 500 km and i = 30 degrees. As a first step, I'm finding out **which is the best method to reach the optimal circular orbit previous to the eccentricity correction**.

Notice that I don't know in advance the size of that orbit (it's part of the question), so for now I can assume it will have a = 7000 km, though this is not the correct answer.

After the [[API Refactor: Summary and recap]], new ideas:

```
from poliastro import *

parking = State.circular(Earth, alt=500 * u.km, i=30 * u.deg, arglat=180 * u.deg)

# Option a) Bielliptic transfer + inclination change

# Here I may try some different values for the intermediate
# transfer orbit. *Or* I can create a function to verify
# in which conditions this is preferable to a Hohmann transfer.

pass

# Option b) Hohmann transfer + inclination change

p_b = Orbit(parking)
p_b.hohmann(a=7000 * u.km)
p_b.inc_change(inc=80 * u.deg)

print(p_b.state)  # Updated after propagation
print(p_b.time_of_flight)  # Added up after propagation
print(p_b.total_cost)  # Added up after all maneuvers

# Internally, the State is propagated after the maneuver is added
#p1 = Orbit(parking)
#p2 = Orbit(parking)
#p1._add_maneuver(Maneuver.hohmann(p.state, a=7000 * u.km)); p1.propagate()
#p2.hohmann(a=7000 * u.km)
#p1 == p2

# Option c) First Hohmann impulse + combined maneuver (inclination change + circularization)

p_c = Orbit(parking)
hohmann_1, hohmann_2 = Maneuver.hohmann(parking, a=7000 * u.km)
p_c.impulse(hohmann_1)
p_c.inc_change(inc=80 * u.deg)
p_c.impulse(hohmann_2)  # p_c.circularize()

print(p_c.state)
print(p_c.time_of_flight)
print(p_c.total_cost)

```

### Propagating and plotting

The only thing I'm missing from this approach (found after many hours of iteration) is a straightforward way to plot the orbit. For example [Plyades stores the whole propagation](https://github.com/helgee/plyades/blob/master/plyades/orbit.py) in the Orbit object using a little dt. The trick is that it's assuming elliptic orbits, so it's straightforward to vectorize: there's only one single line loop to convert mean anomaly to eccentric anomaly. For sure I'm integrating a better propagator.

Problem is that perhaps is a huge waste of resources storing the whole propagation data if I'm not requesting it (for example, if I'm only interested in the final state or the cost of the maneuvers), but if I don't do it I'd have to rewind the `Orbit` object and re-propagate it. Thus it would be interesting to store the initial state.

### Previous developments

Here are some previous ideas I had before developing the above method.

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