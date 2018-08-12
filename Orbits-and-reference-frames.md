## Problem

**Target**: poliastro 0.11

It is unclear what is the reference frame used by `Orbit` objects, because it's implicit.

### Related issues

* Try creating a ClassicalElementsRepresentation https://github.com/poliastro/poliastro/issues/257
* Document clearly the reference frames that are used https://github.com/poliastro/poliastro/issues/288
* Add Earth Center Earth Fixed (ECEF) reference frames https://github.com/poliastro/poliastro/issues/429

### Explanation

It's a common issue with poliastro that the user wants to:

* Define orbits in a specific frame, possibly a rotating one, or
* Know which frame is used specifically, possibly to convert to some other frame

and now there are no good tools for that. It's stated [in the docs](https://docs.poliastro.space/en/latest/user_guide.html#from-position-and-velocity) that

> The assumed or implicit reference system is an inertial reference system. For the case of the Solar System, we can consider it to be the International Celestial Reference System or ICRS.

but it's not very clear either.

On the other hand, when `Orbit.sample` is called, a plain `CartesianRepresentation` object is returned with no information about the reference frame whatsoever.

More problems:

* `Orbit.from_body_ephem` gives orbits in ICRS, but this is almost never the frame of interest for spacecraft, since we want to focus on orbiting around a specific body (the Earth, the Sun).
* ?

## Some ideas for requirements

* The user shouldn't be able to easily `propagate` a planet, since this gives incorrect and misleading results with respect to any proper ephemerides (even medium precision ones)
  - Still, the user should be able to easily retrieve orbit data from planets ([#313](https://github.com/poliastro/poliastro/issues/313)?) as well as to plot them
* `Body` objects should be as simple as possible, and in particular they should not store information about their orbit
  - Still, I should have rotational information available somewhere else
* The result of `Orbit.sample` should have the appropriate reference frame
* The user should be able to define an `Orbit` using data in any reference frame, including rotating ones
  - Still, when propagating, I should be careful not to use data in a rotating frame

## Solution

[TBD]