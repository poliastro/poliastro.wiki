This is a list of all the algorithms taken into consideration to achieve a repeating ground track orbit.

## Possible solutions:

### MathWork

[Here](https://www.mathworks.com/matlabcentral/fileexchange/39086-repeating-ground-track-orbit-design) we have four possible solutions to design a repeating ground track orbit:
1. Time to repeat ground track (nodal period) using Kozai orbit propagation.
2. Time to repeat ground track using numerical integration. This solution uses a Runge-Kutta-Fehlberg 
3. Required mean semi-major axis using [Wagner](https://geodesy.noaa.gov/PUBS_LIB/APrograde_GEOSAT_ExactRepeatMission_TM_NOS_NGS54.pdf)'s algorithm. This one, it's quite similar to what it's explained in Vallado's book, *Fundamentals of Astrodynamics and Applications 4th edition*, pages (869-873). The PR [#984](https://github.com/poliastro/poliastro/pull/984/commits/be603857cbc5459606d1cef8a3c7bb2bdd2a766a) implements the algorithm detailed in Vallado.
4. Required osculating semi-major axis using numerical integration. It's like the one mentioned in ```2.```, but with the variant that the time to each ascending node is also determined by a Runge-Kutta-Fehlberg algorithm.

### Orbital Mechanics for Engineering Students 3rd edition by Howard D. Curtis. (Pages 227-229)

5. It has a different approach, computing `RA` y `Dec` relative to the rotating Earth after a time interval `Dt`. 

### Repeat ground-track Mars orbits

6. It seems that the iterative algorithm taken from Vallado's doesn't seem to work with all the bodies. From this [paper](https://www.researchgate.net/publication/287869810_Daily_repeat-groundtrack_Mars_orbits), we can a find a slightly different solution to Mars

All the examples to test the algorithm from PR [#984](https://github.com/poliastro/poliastro/pull/984/commits/be603857cbc5459606d1cef8a3c7bb2bdd2a766a) were obtained from: 
- *Handbook of Satellite Orbits From Kepler to GPS* by Michel Capderou.
- *Space Mission Analysis and Design*, 3rd Edition, page 156. Specifically for the Earth case. 