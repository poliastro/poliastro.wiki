The core of poliastro are `State` objects. They define the position of a body wrt another (e.g. a satellite wrt the Earth), assumed a particular reference frame.

## Time info and Hohmann transfers

I hesitated to include time information in them. At first, it seems reasonable because for complete information I need both position and time. I can leave it as optional, and set a default time in case it's missing (for example 2000-01-01 12:00:00). Here are some concerns:

1. While writing [[API Refactor: Hohmann]] I thought `Maneuver.compute` would receive three arguments: the initial and final `State` and the method (`"hohmann"` in this case). The function would return a `Maneuver([(ss_i, dv_i)])` (see more below). However, I would have to discard the final state time information because the time of flight is an unknown, which comes after solving the maneuver.
2. Discarding this information about an object felt uncomfortable. As both states have a default time (J2000 from now) the resulting `Maneuver` would start at `state_1`, J2000 and end at `state_2` at a later time. Therefore the final state *changed*. Some solutions to this:
    1. Instead of setting a default time, leave it `None`. I dislike the idea of having "timed" and "timeless" `State`s even more.
    2. Have two kinds of objects. I don't even know how would I call each one, but apart from that I would enter, say, a `TimelessState` and return a `Maneuver` with `State`s because I would like to know the time difference between them. I could also store it as a variable of the `Maneuver` itself but what if I have a three-impulse maneuver and I want to know the time between a-b and b-c? I only see uglyness here. Plus, it would be less intuitive.
    3. Enter `State.position` as inputs. This way I leave out time information. This has the downside that I lose the initial time and therefore is hard to rebuild a meaningful `Maneuver` in the way I thought. And also, for maneuvers where I have to specify the time of flight (Lambert) if I have to timed `State`s I would have to make the difference of the times and give it as an additional argument (which I would have to do anyway in case both `State`s are timeless).
        1. I can define a different `Maneuver`, say, one composed of burns and time lapses. The good thing about this is that it's always consistent - i.e. for `Maneuver([(ss1, dv1), (ss2, dv2)])` there's a chance it's impossible to perform, if I cannot reach `ss2` after applying `dv1` at `ss1`. Plus, computing time lapses is even more straightforward.
    4. Entering timed initial `State`, but only final `State.position`. Looks ugly.
        1. And anyway, with the revamped `Maneuver` I don't need the initial time, because I don't have to return the full initial state.
    5. Accept it.

(i) and (ii) smell very bad, but (iii) has a couple of advantages. I don't like (iv) either.

****

After considering the new `Maneuver` design (see [[API Refactor: Maneuver objects]]) I think the new design would be much better, therefore setting one less downside to option (iii).

**PS**: Actually, if I'm not returning any `State` as part of the `Maneuver`, this whole problem doesn't exist anymore. I would just have to decide whether to pass the full `State` to `Maneuver.compute`, and it's probably safer and shorter to just do it - option (v).

Plus, the idea of holding several states in a `State` object, similar to `Time` objects in Astropy, came up. This would be ideal for plotting for example, apart from the intermediate positions when performing maneuvers.

## Building `State`s

These combinations of orbital elements are accepted as input:

* a, e, i, Ω, ω, ν
* a, e, i, Ω, ω, M

In particular:

* I'm not accepting eccentric (Æ), parabolic (B) or hyperbolic (H) anomaly as input, for one reason: the rest of the elements might not be consistent.
* I'm not accepting longitude of periapsis, argument of latitude or mean longitude: for singular orbits, either I will provide helper functions (like `State.circular`, see [[API Refactor: Hohmann]]) or I will ask the user to convert on input.

Regarding which info will I store and return, `ss.coe()` stands for classical and `ss.eqe()` for equinoctial elements. If I want to forget about equinoctial, I can use `ss.elements()` for now. I have these options:

1. Always return what was stored. Predictable, but beware of operations between states.
2. Always store ν. Return ν, unless requested (for example, as a parameter of the function).
3. Always store M. Return M, unless requested (for example, as a parameter of the function).

I would prefer **not** to store redundant information in the object, i.e. if COE are given, don't store also time of periapsis, mean longitude or r and v vectors. Inspired by Astropy `Time` objects, `State` can have a value (the one given by input) and then convert to other representations on the fly.

The implementation is quite smart:

https://github.com/astropy/astropy/blob/v0.3.x/astropy/time/core.py#L546

There are several subclasses of `Time`, each one holding a representation of the object, and overriding `__getattr__` they manage to return the right one. Overall things are more complex but you get the idea. It uses black magic though, iterating over the module `locals()`:

https://github.com/astropy/astropy/blob/v0.3.x/astropy/time/core.py#L1652

****

I believe I should try to create an API that:

1. is easy and direct for the regular cases, and
2. is not too obstrusive for the non-obvious cases.

**Current:**

```
a = 1.523679 * u.AU
ecc = 0.093315
inc = 1.85 * u.deg
raan = 49.562 * u.deg
argp = 286.537 * u.deg
nu = 23.33 * u.deg
ss = twobody.State(Sun, a=a, ecc=ecc, inc=inc, raan=raan, argp=argp, nu=nu)
```

I need keyword arguments to detect the case. Verbose.

**New:**

```
a = 1.523679 * u.AU
ecc = 0.093315
inc = 1.85 * u.deg
raan = 49.562 * u.deg
argp = 286.537 * u.deg
nu = 23.33 * u.deg
ss = twobody.State(Sun, (a, ecc, inc, raan, argp, nu))
#ss = twobody.State(Sun, (r, v), time=Time.now())
#ss = twobody.State(Sun, (a, ecc, inc, raan, argp, nu), time=Time.now())
```

1. If I receive a six-tuple assume it's (a, e, i, Ω, ω, ν). Also:
    1. a 2D array with last dimension = 6,
    2. a tuple with six consistent vectors.
2. If I receive a tuple with two vectors assume they are (r, v). Also:
    1. a tuple with two three-tuples,
    2. a tuple with two consistent 2D arrays with last dimension = 3.
3. For other cases, either provide some kind of input format parameter or _?_.

In Python 3 I could get rid of the extra parentheses with this syntax:

`def __init__(self, body, *values, time=DEFAULT_TIME)`

In Python 2 I would have to use `**kwargs`.

## Singular cases

While writing the implementation, accounting for all possible failures proved to be more difficult than expected (talking about singularities when using classical orbital elements).

Always asking for non-singular elements and handle only those is not acceptable, because they are far less intuitive and Keplerian elements work for most of the cases anyway.

Suppose r and v are introduced for a singular orbit: equatorial (no line of nodes) and/or circular (no periapsis). Then elements must be returned.

1. Return Keplerian elements, with corresponding undefined ones (RAAN or argument of periapsis) set to zero and using the true anomaly to "fill" the angle. Always consistent.
2. Return Keplerian elements, changing RAAN or argument of periapsis by longitude of periapsis, argument of latitude or mean longitude when needed.
3. Return another set of elements, e.g. equinoctial elements.

I prefer option (1). This way something like `ss.elements` or `ss.coe` always means `(a, ecc, inc, raan, argp, nu)`.

## Further improvements

I think a main goal could be: never ever have to remember the order of the returned elements. That means two things:

* If there is a case where I have to do `a, ecc, inc, raan, argp, nu = ss.coe` there is something wrong.
* I should always be able to retrieve individual elements: `ss.a`, `ss.lonper`.