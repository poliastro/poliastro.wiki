This is a list of all the algorithms taken into consideration to achieve a repeating ground track orbit.

## Possible solutions:

### David Eagle (MATLAB Central)

[Here](https://www.mathworks.com/matlabcentral/fileexchange/39086-repeating-ground-track-orbit-design) we have four possible solutions to design a repeating ground track orbit:
1. Time to repeat ground track (nodal period) using Kozai orbit propagation.
2. Time to repeat ground track using numerical integration. This solution uses a Runge-Kutta-Fehlberg 
3. Required mean semi-major axis using [Wagner](https://geodesy.noaa.gov/PUBS_LIB/APrograde_GEOSAT_ExactRepeatMission_TM_NOS_NGS54.pdf)'s algorithm. This one, it's quite similar to what it's explained in Vallado's book, *Fundamentals of Astrodynamics and Applications 4th edition*, pages (869-873). The PR [#984](https://github.com/poliastro/poliastro/pull/984/commits/be603857cbc5459606d1cef8a3c7bb2bdd2a766a) implements the algorithm detailed in Vallado.
4. Required osculating semi-major axis using numerical integration. It's like the one mentioned in ```2.```, but with the variant that the time to each ascending node is also determined by a Runge-Kutta-Fehlberg algorithm.

### Curtis

5. Curtis has a different approach (Pages 227-229), computing `RA` y `Dec` relative to the rotating Earth after a time interval `Dt`. It does not consider any perturbations.

### Noreen 2003

6. [Noreen 2003](https://www.researchgate.net/publication/287869810_Daily_repeat-groundtrack_Mars_orbits) seems that the iterative algorithm taken from Vallado's doesn't seem to work with all the bodies. We can a find a slightly different solution to Mars.

### Vtipil 2012

7. [Vtipil 2012](https://doi.org/10.2514/1.A32038) contains some mathematical background about the assumptions behind some other methods: [Mortari "Flower constellations"](https://mortari.tamu.edu/constellations/) (J2 only, any elliptic eccentricity), [Aorpimai 2007](https://doi.org/10.2514/1.23413) (J2, J4 and J2 ** 2, near-circular orbits) [Vtipil 2010](https://doi.org/10.2514/6.2010-8266) and mentions a "simplified repeat groundtrack" ([Collins 1977](https://dspace.mit.edu/handle/1721.1/52839), J2).

---

All the examples to test the algorithm from PR [#984](https://github.com/poliastro/poliastro/pull/984/commits/be603857cbc5459606d1cef8a3c7bb2bdd2a766a) were obtained from: 
- *Handbook of Satellite Orbits From Kepler to GPS* by Michel Capderou.
- *Space Mission Analysis and Design*, 3rd Edition, page 156. Specifically for the Earth case. 