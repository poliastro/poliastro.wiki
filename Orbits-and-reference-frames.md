## Problem

**Target**: poliastro 0.11

It is unclear what is the reference frame used by `Orbit` objects, because it's implicit.

### Related issues

* Try creating a ClassicalElementsRepresentation https://github.com/poliastro/poliastro/issues/257
* Document clearly the reference frames that are used https://github.com/poliastro/poliastro/issues/288
* Add Earth Center Earth Fixed (ECEF) reference frames https://github.com/poliastro/poliastro/issues/429
*  Allow the user to define an Orbit in any reference frame https://github.com/poliastro/poliastro/issues/434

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

The `Orbit` constructor methods should accept a `frame` parameter and choose one depending on the attractor if not given:

```python
ss = Orbit.from_vectors(Sun, r, v)  # frame=HCRS/HeliocentricEclipticJ2000/?
ss = Orbit.from_vectors(Sun, r, v, frame=HCRS(obstime=Time.now()))
ss = Orbit.from_vectors(Sun, r, v, frame=ICRS)  # Notice that the frame might not have the attractor at its center!
```

What about the `epoch` parameter? Specifying an `epoch` and a `frame` is inconsistent, so we either keep both and make the code fail when both are present, or we remove the `epoch` parameter completely, possibly using a deprecation warning. I lean towards the latter.

```python
# A DeprecationWarning is raised, informing the user that
# frame has been set to HCRS(obstime=Time.now())
ss = Orbit.from_vectors(Sun, r, v, epoch=Time.now())
```

On the other hand, `Orbit.from_vectors(Sun, ICRS(coords))` should not be allowed, since IMHO they mix frame properties and coordinates in the same object. This makes `Orbit` objects similar to `SkyCoord` objects from Astropy.

_Note: Still, sometimes poliastro might return a coordinate frame with coordinates._

When propagating, an internal conversion should be done to some default inertial frame:

```python
ss = Orbit.from_vectors(Earth, r, v, frame=ITRS(obstime=Time.now()))

# This converts internally to GCRS to apply the two body equations,
# but the result frame is again ITRS(obstime=Time.now() + 10 * u.s)
ss_after = ss.propagate(10 * u.s)
```

And properties related to coordinates should be in the proper reference frame:

```python
ss.frame  # ITRS(obstime=Time.now())
ss.sample(10)  # (time, ITRS(obstime=Time.now()))
```

_Note: What to do with `ss.r`, `ss.v` and `ss.rv()`? The way Astropy treats velocities makes returning only `v` non trivial. We should leave them like that for the time being._

### Other

* We should replace `Orbit.from_body_ephem` by something else. This method gives the (wrong) impression that one can reliably `propagate` the position of the planets, but it's a lie. A paradigmatic example is `Orbit.from_body_ephem(Sun)`. Many people might be using it though, so we must find a proper API for this and raise proper `DeprecationWarning`s.
* We should explore the idea of plotting based on frames rather than attractors. This might solve a number of problems, such as trying to plot orbits with different attractors ([#204](https://github.com/poliastro/poliastro/issues/204)).