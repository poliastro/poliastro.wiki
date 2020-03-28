# Motivation

We [have been discussing for a while](https://github.com/poliastro/poliastro/issues/445) about the dangers of `Orbit.from_body_ephem`. To reiterate, take this example:

```python
>>> earth = Orbit.from_body_ephem(Earth, epoch)
>>> earth.propagate(30 * u.day)
```

This is literally the worst way to get the orbit of the Earth 30 days from now. Why? Because we already know the ephemerides:

```python
>>> earth_p30d = Orbit.from_body_ephem(Earth, epoch + dt.timedelta(days=30))
```

therefore:

* there's nothing stopping the user from propagating an orbit that _shouldn't be propagated_
* there's not an easy way to get the trajectory of the Earth using poliastro APIs

In [[Body orbits]] we already discussed that there are several different use cases and that we should distinguish between osculating orbits and realistic trajectories. Studying the motion of a spacecraft should be fundamentally different from studying the motion of a planet whose realistic trajectory can be retrieved by better means than propagation.

To summarize:

> Perhaps it's a good opportunity to separate the orbit creation in two conceptual fields: orbits of spacecraft and orbits of natural bodies. For the former we want propagation, for the latter we need ephemerides

([Source](https://github.com/poliastro/poliastro/pull/825#issuecomment-568205764))

# Proposal 1

* Deprecate `Orbit.from_body_ephem`, `Orbit.from_horizons`, and `Orbit.from_sbdb`
* Introduce an `Ephem` object instead

(Why not removing the classmethods directly? Deprecations are a way to communicate with users. Give a warning, offer an alternative)

```python
>>> earth = Ephem.from_body(Earth, start, end)
>>> earth
Ephemerides of Earth (♁) from 2020-03-01 12:00:00.000 (TDB) to 2020-04-01 12:00:00.000 (TDB)
>>> earth.sample(3)
<CartesianRepresentation (x, y, z) in km
    [(-1.41330961e+08,  43928861.76034955,  19049837.38537225),
     ( 1.45134580e+08, -47724774.34827081, -20695625.83205263),
     (-1.41330961e+08,  43928861.76034965,  19049837.38537229)]
 (has differentials w.r.t.: 's')>
>>> earth.get_osculating_orbit(start)
1 x 1 AU x 23.4 deg (ICRS) orbit around Sun (☉) at epoch 2020-03-01 12:00:00.000 (TDB)
```

Questions:

* Should `start` and `end` be optional? Pros: lazily retrieve positions as we go. Cons: We must hold an open connection to some service at all times.
* Should we initialize the `Ephem` with the number of periods as well? If not, it's like the previous case: we need to retrieve the data on the fly.
* Should `sample` accept more parameters, like a custom list of times, as orbits used to do? (Perhaps we should restore that in `Orbit` objects as well!)

Idea:

* `Ephem` objects are not _closed_, therefore `.sample(3)` only makes sense if the start and end are given
* What's the point of `.sample([t0, t1, t2, ...])` and at the same time bounding the `Ephem` to `start` and `end`? Answer: That `.sample` only _interpolates the existing data in the `Ephem` object_
* If we want that `.sample` only interpolates, we must give the user control of the resolution, hence the API should be `Ephem(Earth, time_range(start, end=end))` (`periods=50`)

# Proposal 2

```python
>>> earth = Ephem.from_body(Earth, time_range(start, periods=3, end=end))
>>> earth
Ephemerides of Earth (♁) at 3 epochs from 2020-03-01 12:00:00.000 (TDB) to 2020-04-01 12:00:00.000 (TDB)
>>> earth.epochs
<Time object: scale='tdb' format='iso' value=['2020-03-01 12:00:00.000' '2020-03-17 00:00:00.000'
 '2020-04-01 12:00:00.000']>
>>> earth.sample()  # Returns positions in original epochs
<CartesianRepresentation (x, y, z) in km
    [(-1.40892271e+08,  45067626.83900671,  19543510.68386641),
     (-1.49309920e+08,   9100957.73023546,   3951166.3096962 ),
     (-1.47186857e+08, -27512582.95765697, -11922013.62675255)]
 (has differentials w.r.t.: 's')>
>>> earth.sample(time_range(start, periods=4, end=end))  # Interpolates original data
<CartesianRepresentation (x, y, z) in km
    [(-1.40892271e+08,  45067626.83900671,  19543510.68386641),
     (-1.47666146e+08,  21290316.47606639,   9235567.69558673),
     (-1.49776050e+08,  -3160237.20478846,  -1364422.60960449),
     (-1.47186857e+08, -27512582.95765697, -11922013.62675255)]
 (has differentials w.r.t.: 's')>
>>> earth.get_osculating_orbit(start)  # Notice the frame! Not ICRS
1 x 1 AU x 23.4 deg (HCRS) orbit around Sun (☉) at epoch 2020-03-01 12:00:00.000 (TDB)
```

## Osculating orbits

The `Ephem.get_osculating_orbit` as described above is not feasible!

* `Ephem` objects contain positions, velocities, and times, but the attractor is not present
* In fact there could be more than one attractor, in which case speaking of "osculating orbit" makes no sense

## Inconsistent data - or is it?

~Positions, velocities and times overspecify the problem!~ (Do they? See below) For example:

```python
>>> epochs = Time(["2020-03-28 12:00:00", "2030-03-28 12:00:00"], scale="tdb")  # Ten years have passed
>>> coords = CartesianRepresentation(
...   [(1, 0, 0), (1, 0, 0)] * u.au,  # No motion
...   xyz_axis=1,  # But large velocity! See line below
...   differentials=CartesianDifferential(([100, 0, 0], [100, 0, 0]) * (u.au / u.day), xyz_axis=1)
... )
>>> ephem = Ephem(coords, epochs)
>>> ephem
<poliastro.ephem.Ephem object at 0x7f30f40395e0>
>>> ephem.sample(Time(["2025-03-28 12:00:00"], scale="tdb"))  # ???
```

Therefore, we should not accept them all at the same time. The only valid combinations using the positions are:

* Positions and epochs (velocities can be derived)
* Positions, velocities, and initial epoch (how to derive the rest of the epochs?)

*Exactly*: we can only derive the other quantities under certain assumptions! An ephemerides is only a *sampling*, but what happens in the middle of the sampling points? Going back to our "ten years" example, it is entirely possible that the object turned around _whatever_ and after ten years it came back to the same position and velocity!

Therefore, the data is not inconsistent at all, but we still can't answer what should be the result of `ephem.sample(Time(["2025-03-28 12:00:00"], scale="tdb"))`. And why does this happen? Enter the [Nyquist-Shannon sampling theorem](https://www.wikiwand.com/en/Nyquist%E2%80%93Shannon_sampling_theorem):

> If a function x(t) contains no frequencies higher than B hertz, it is completely determined by giving its ordinates at a series of points spaced 1/(2B) seconds apart.
> A sufficient sample-rate is therefore anything larger than 2B samples per second.
>
> [...] the frequency components above the Nyquist frequency "fold" [...] resulting in distortion

Therefore, if our sample rate is 10 years, theoretically the orbit can be reconstructed if the period of the real orbit is strictly larger than 20 years.

Generally speaking, for any given data (positions, velocities and epochs), **there always exists a theoretical motion that fulfills it**, although **this motion might break the laws of physics**.

## Classmethods

Notice that `Orbit.from_sbdb` is good! SBDB contains *model orbits* of objects, while HORIZONS contains *ephemerides*.