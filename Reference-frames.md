## Conclusions

### Material

* The documents that define the standards (IAU resolutions, IERS conventions) are too technical for the casual user.
* There is not much introductory material on reference frames freely available on the Internet.
* The best explanatory resource is the USNO Circular 179 (see links). Technical, but manageable.

### Small bodies coordinates

* The Small-Body Database Browser ("the Browser") gives this hint for the reference frames: "Orbital Elements at Epoch 2458000.5 (2017-Sep-04.0) TDB -- Reference: JPL 611 (heliocentric ecliptic J2000)" (example for Eros, SPK ID 2000433)
* There are no references whatsoever on what does "JPL 611" mean, and each body has a different number (but same note: "heliocentric ecliptic J2000")
* The results given by the NeoWS REST API ("the API") match exactly the ones obtained in the Browser.
* The results given by Horizons for the same body, centered in the Sun (500@10), computed in ICRF/J2000.0 and "ecliptic and mean equinox of reference epoch" resemble, but do not match exactly, the ones given by the Browser, even for the same epoch.
* There is therefore an ambiguity on which reference frame does the Browser use. Although it could be a difference between *mean* and *true* equinox, there is no way to know since Horizons does not allow true equinox computations. It can also be that the data sources are simply different, and that Horizons and the Browser use different orbit determination methods.
* As a result, it is not clear whether the `HeliocentricTrueEcliptic` reference frame available in `astropy.coordinates` can be used for coordinates obtained by the Browser or the API.
* However, the discussion regarding the implementation of ecliptic coordinates in Astropy (see https://github.com/astropy/astropy/pull/3749) already admits that there is a lack of authoritative definitions and good test cases.
* **In conclusion**, it might be safe to use it, until someone with more knowledge says otherwise.

### Planetary reference frames

* The planetary reference frames are useful since we can study spacecraft orbiting other bodies of the Solar System.
* The definitions are given in the "Report of the IAU Working Group on Cartographic Coordinates and Rotational Elements" with respect to ICRS.

## Links

* USNO Circular 179 http://aa.usno.navy.mil/publications/docs/Circular_179.pdf
* ICATT 2010 Workshop http://trajectory.estec.esa.int/Astro/4rth-astro-workshop-presentations/ICATT-2010-Tutorial-ASTRODYNAMICS.pdf
* SOFA Tools for Earth Attitude http://www.iausofa.org/sofa_pn_c.pdf
* IERS Conventions 2010 https://www.iers.org/IERS/EN/Publications/TechnicalNotes/tn36.html?nn=94912
* JPL HORIZONS https://ssd.jpl.nasa.gov/horizons.cgi
* JPL Small-Body Database Broswer https://ssd.jpl.nasa.gov/sbdb.cgi
