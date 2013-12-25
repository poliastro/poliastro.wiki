These are the notes I took while thinking about the refactoring of the API. In this case, computing a simple Hohmann transfer.

***

**Vallado, example 6.1.**

* Attractor = Earth
* Initial altitude = 191.34411 km
* Final altitude = 35781.34857

*Find out: cost (delta v), time of flight*

## Refs

* [Hohmann] http://en.wikipedia.org/wiki/Hohmann_transfer_orbit
* [IPython] http://nbviewer.ipython.org/github/ipython/ipython/blob/master/examples/notebooks/Custom%20Display%20Logic.ipynb

```
from poliastro import *

# First issue I see here: these are circular orbits!

orbit_i = State.circular(Earth, alt=191.34411 * u.km)
orbit_f = State.circular(Earth, alt=35781.34857 * u.km)

# Second problem: in principle I have no information about
# in which plane lie each orbit, and this stops us from
# calculating the transfer. I could assume both are equatorial
# but it's a strong assumption probably.
# What about this? kwargs make the API obscure, but maybe there's
# a way to fix it.
# def circular(body, **kwargs)
#     """default kwargs:
#     either alt or radius
#     inc, if not provided is zero (equatorial)
# Problem solved.

# The Hohmann transfer is only defined, in theory, between
# circular orbits (see [Hohmann]).
# Imagine I want to transfer between two coaligned ellipses. I can
# implement a method to circularize an elliptical orbit at apsis, and then
# use that with the Hohmann transfer method.

# Option 1:
maneuver = transfer.hohmann(orbit_i, orbit_f)
# Some checks have to be performed before the calculation, namely:
# - The two orbits are circular (ecc == 0? different class?)
# - The two circular orbits are coplanar (inc_1 == inc_2? h vector?)
assert maneuver == Maneuver([(orbit_i, maneuver[0].dv), (orbit_f, maneuver[1].dv)])
# Looks nice, but actually there is a problem with it:
# I just defined the circular orbits, but then there is no apsis
# and I cannot ensure orbit_i and orbit_f are coaligned at the beginning
# (see v, fig. 1)
# Solutions:
# - maneuver[1].orbit != orbit_f
# - Additional check: the phase shift is 180º
orbit_f = State.circular(Earth, alt=35781.34857 * u.km, lon=180 * u.deg)
# - Option 2
# Advantages:
# - More appealing
# - I save the "body" argument, probably consistent with other functions
# Disadvantages:
# - Stated above
# - From the user's perspective, more involved
# - I will ignore most of the information of the State

# Option 2:
maneuver = transfer.hohmann(body, orbit_i.a, orbit_f.a)
# Advantages:
# - Simpler in approach, I use the algorithm almost directly
# - No checkings or preconditions
# Disadvantages:
# - I don't see a clear way to return a maneuver, since I lost the
#   informacion of the original State
# - Probably not consistent with the rest of the functions
# I can go a step further and specify that all internal
# algorithms work in canonical units, but then the
# results may be less manageable

# Whatever the result is
print(maneuver.cost, maneuver.time_of_flight)  # also maybe maneuver.tof
print(maneuver)  # Nice printing of all the information?
maneuver.plot()  # This would be awesome
# What about the IPython notebook? [IPython]

# Notice this thing about the transfers:
# - For Hohmann, I ignore the times since it's a result of the problem
# - For Lambert, if they are equal I have to specify it (again, ignoring)
# Maybe I have to think again about storing time information in State
# objects. What about defining an Orbit from a State and a Time?

# CODE

# Option 1

orbit_i = State.circular(Earth, alt=191.34411 * u.km)
orbit_f = State.circular(Earth, alt=35781.34857 * u.km, lon=180 * u.deg)

maneuver = transfer.hohmann(orbit_i, orbit_f)

print(maneuver)

# ---

# Option 2

R_i = Earth.R + 191.34411 * u.km
R_f = Earth.R + 35781.34857 * u.km

maneuver = transfer.hohmann(Earth, R_i, R_f)

print(maneuver)

# ---

# What about this other option?

orbit_i = State.circular(Earth, alt=191.34411 * u.km)
orbit_f = State.circular(Earth, alt=35781.34857 * u.km, lon=180 * u.deg)

man = Maneuver.compute(orbit_i, orbit_f, method='hohmann')
assert isinstance(man, Maneuver)

print(man)

# And this for the more procedural API

from poliastro import maneuver

R_i = Earth.R + 191.34411 * u.km
R_f = Earth.R + 35781.34857 * u.km

res_hohmann = maneuver.compute_hohmann(Earth.k, R_i, R_f)  # This ain't a Maneuver

print(res_hohmann)
```