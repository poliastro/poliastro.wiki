Regardless of the internal implementation, the user should be able to do this in any case:

```python

for va, vb in lambert(k, r0, r, tof):
    ...

```

### Single solution

When there is only one solution, there are two options:

* Be simple, and return a single pair.

```python
# Single solution
va, vb = lambert(k, r0, r, tof)

# Multiple solutions
(va, vb), _* = lambert(k, r0, r, tof)
va, vb = lambert(k, r0, r, tof)[0]

```

* Be consistent, always.

```python
# Single solution
(va, vb), *_ = lambert(k, r0, r, tof)
va, vb = lambert(k, r0, r, tof)[0]

# Multiple solutions
(va, vb), *_ = lambert(k, r0, r, tof)
va, vb = lambert(k, r0, r, tof)[0]

```

### Generators

Pros of generators:

* Efficient
* Lazy

Con: If I want all solutions, I have to do `list(sols)` first. As a result, direct printing does not work as expected (see for instance `print(range(4))`). 

---

Actually, this is related to the fact that Lambert transfers should be `Maneuver` objects (see https://github.com/poliastro/poliastro/issues/114). Instead of returning a sequence of `(va, vb)` pairs I should actually return a sequence of possible `Maneuver`. Anyway, the underlying ideas are the same and I can think about this later.