## Problem

**Target**: poliastro 0.6

The propagation functions (especially `cowell`) are too low level, some unexpected use cases have appeared and their limitations are blocking the development of low-thrust studies.

### Explanation

In our implementation of the Cowell method, the raw position and velocity vectors are available in each integration step:

https://github.com/poliastro/poliastro/blob/93d58d/src/poliastro/twobody/propagation.py#L15-L100

However, there are some cases where we need to access other orbital parameters, say inside the acceleration function. For instance, this is an attempt to change the sign of the velocity when the argument of latitude reaches a certain value:

https://github.com/Juanlu001/pfc-uc3m/blob/82f9846/edelbaum.py#L54-L75

Notice how the commented-out debugging code builds the corresponding `State` object to access more interesting properties.

## Solution

We should evaluate the impact on code and performance of having a higher level object available at each time step, and also provide a way to properly retrieve the state of an object in a sequence of times.