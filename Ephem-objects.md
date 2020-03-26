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