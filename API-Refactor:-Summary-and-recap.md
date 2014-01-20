* ~~`Maneuver` objects are gone.~~
* `State` objects store coordinates and are responsible of conversion between them.
* `Impulse` objects describe maneuvers: changes in the orbit at a point in time (not described yet).
* `Orbit` objects depart from a `State` and are responsible of propagation, with possible intermediate `Impulses`: they are kind of a description of the mission, and are subject to plotting.

Crazy idea while I was thinking of SimPy and generators:

```
orbit = Orbit(parking).hohmann(a=7000 * u.km)
                      .inclination(inc=80 * u.deg)
                      .circularize()

for event in orbit.events():
    print(event)
    orbit.propagate(until=event)  # Orbit is stateful!

```