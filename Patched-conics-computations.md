These notes are taken from @AunSiro comments on https://github.com/poliastro/poliastro/issues/150:

Fly-by maneuvers are extremely sensitive to initial conditions. In KSP, I frequently observe that changes of ~0.5 m/s a quarter of an orbit before the encounter can result in dramatic differences, often changing the post-flyby trajectory more than 40º.

Maybe, an interesting approach can be the following:

1. First, use the desired objective of the maneuver, like the vectorial dV obtained or flyby trayectory, to obtain a hyperbolic flyby orbit, and propagate it backwards in time with precision to the limit of the SOI.
2. Using the required speed vector, a collision heliocentric orbit is calculated.
3. Then calculate the correction maneuvers required to get to the entering SOI point with the required speed vector.

Maybe, the first two steps can be executed in the inverse order, getting a cone of the possible post flyby trajectories given a collision trajectory, and then finding the optimum one from this possibility space.

I propose having a minimun flyby altitude for every planet equal to 2% of the planet radius (p.ej, for Earth is ~120 km).

Imagine a generic orbit plane. Assuming a hyperbolic orbit with minimum periapsis, depending on the speed at the periapsis, a speed can be calculated either at both intersections of the orbit with the SOI or at the infinite before and after flyby. Then, a vectorial difference between the entering and leaving velocities can be calculated. Therefore, we can correlate a maximum speed change with every entering speed, that is to say, the maximum delta v obtainable with a flyby without additional propulsion can be calculated depending only on the scalar value of the relative speed between the spacecraft and the planet.

Also, the delta-v vector can be projected on axis parallel to the entering speed, separating it in normal delta-v which can be oriented at will and tangential delta-v that will always go against the entering speed.