The core of poliastro are `State` objects. They define the position of a body wrt another (e.g. a satellite wrt the Earth), assumed a particular reference frame.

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