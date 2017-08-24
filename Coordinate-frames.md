# Proposal

The idea is to first provide "low level functions" that operate directly on position and velocity vectors, without using any high-level representation (see alternatives below).

```python
def icrs_to_body_centered(r, v, target_body, epoch=None, rotate_meridian=False):
    """Converts position and velocity in ICRS to body-centered frame.

    Parameters
    ----------
    r : ~astropy.units.Quantity
        Position vector in ICRS.
    v : ~astropy.units.Quantity
        Velocity vector in ICRS.
    target_body : Body
        Target body.
    epoch : ~astropy.time.Time, optional
        Epoch, default to J2000.
    rotate_meridian : bool, optional
        Whether to apply the rotation of the meridian too, default to False.

    Returns
    -------
    r : ~astropy.units.Quantity
        Position vector in a body-centered reference frame.
    v : ~astropy.units.Quantity
        Velocity vector in a body-centered reference frame.

    """
    pass

def body_centered_to_icrs(r, v, source_body, rotate_meridian=False):
    """Converts position and velocity body-centered frame to ICRS.

    Parameters
    ----------
    r : ~astropy.units.Quantity
        Position vector in a body-centered reference frame.
    v : ~astropy.units.Quantity
        Velocity vector in a body-centered reference frame.
    source_body : Body
        Source body.
    epoch : ~astropy.time.Time, optional
        Epoch, default to J2000.
    rotate_meridian : bool, optional
        Whether to apply the rotation of the meridian too, default to False.

    Returns
    -------
    r : ~astropy.units.Quantity
        Position vector in ICRS.
    v : ~astropy.units.Quantity
        Velocity vector in ICRS.

    """
    pass
```

## Missing

Lots of notes and documentation will be needed here. In particular:

* Links to the corresponding IAU Working Group documents, see 

## Alternatives

### Why not using `Orbit` objects as input/output to consolidate body, position, velocity and epoch?

It would be nice to do it that way, but it is not clear what to return when using a non-inertial frame since the conversion to orbital elements loses its meaning.

### Why not using `BaseRepresentation` objects from Astropy?

The differentials implementation is still considered experimental and subject to change.

### Why not using `BaseCoordinateFrame` objects from Astropy?

Same reason as above, plus some concerns regarding underlying inner workings [TODO: Expand]