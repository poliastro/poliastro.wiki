```
class TLE:
    ...

iss = TLE.from_norad("4524")

# iss.propagate(Time.now() + 10 * u.h)  # ???
# Cannot give a TLE

osc0 = iss.get_osculating(Time.now() + 10 * u.h)  # SGP4 -> Orbit
osc0.propagate()  # You're on your own!

# iss.sample(...)  # ????
# Instead:

iss.to_ephem(time_range(...))  # Ephem(erides)
```

---

```
osc0.a  # *Osculating* semi-major axis

iss.a  # *Mean* (Brouwer/Kozai/whatever) semi-major axis

Orbit.from_classical(  # Expects oscultating
    iss.a,  # Mean elements
    iss.ecc,
    ...
)  # VERY WRONG

iss.a  # Raise an error

iss.mean_a
iss.get_osculating(...).a
```

---

```
Orbit = State + Epoch

osc0.state.a
osc0.a  # Syntactic sugar
```

---

- What is the difference between osculating vs mean orbits?
- What typical problems happen?

