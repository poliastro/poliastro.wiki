There should be an easy way to plot orbits, without having to deal with Axes3D or trigonometry, which is actually the most boring part of plotting these kind of things. Here is an idea of the user code:

```
from poliastro.core import Orbit
from poliastro.examples import iss, molniya

orb = Orbit(molniya)
orb.plot()
```

(see [[API Refactor: Maneuver example]] and [[API Refactor: Summary and recap]] for the definition of `Orbit` objects).

* **Each plot should provide an independent figure**. In the first iteration I tried getting `plt.gca()` but then there's the chance to overlap with other plots, making them meaningless.
* Ideally, without any more code this should output a plot with sensible tics and labels, for example inside an IPython notebook. If one wants to tweak the plot a bit more, then usual matplotlib commands could be used.
* The default plot could be `plot3D`, but `plot2D` could also be useful (i.e. plotting in the plane of the orbit). Things would be cleaner probably, specially if we consider that 3D plots in matplotlib are not specially smart. 3D plots are more spectacular but prone to error too, choose the default sensibly.

## Necessary refactors

* Decouple `State` so no more circular imports are needed.
* Move PQW conversion outside of plotting in anticipation of a future framework for reference systems conversion ([#108](https://github.com/poliastro/poliastro/issues/108)).
* Export `State` propagation as a dataframe or another format that is easy to manipulate. Perhaps an intermediate object will be needed?
* Use this intermediate representation for plotting, thus allowing poliastro to plot just orbital segments.