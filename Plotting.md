# Goals

Orbit visualization or plotting is **essential** to any Astrodynamics analysis. poliastro should make it trivial.

* Plotting a single orbit with all the necessary information should be _one line of code_, ideally _not requiring an extra import_
* Plotting should work in 3D as well as 2D
* Plotting in the notebook should be _interactive_ and allow zoom, pan, show/hide of individual elements... While plot outside the notebook should remain straightforward
* Plots containing several orbits should be informative and prevent common mistakes (see [[Plotting multiple orbits: use cases]])
* Plotting should be flexible enough so power users can customize the results as much as they can
* Plotting should follow common patterns already found in other Python projects, for example pandas

# Current status

```python
from poliastro.examples import iss
from poliastro.plotting import plot

plot(iss)
```

# About "backends"

TL;DR: Say "no" to backends.

The word "backend" seems to imply that there is a unified API, and we already know that it is not that easy or even desirable. From https://github.com/poliastro/poliastro/issues/338#issuecomment-449955855:

* matplotlib is special-cased everywhere in Jupyter/IPython, and the logic that shows the figure is very difficult to replicate elsewhere.
* Alternative matplotlib backends, such as ipympl, still have some issues to retain PNG output, because of how the ecosystem works (see https://github.com/matplotlib/jupyter-matplotlib/issues/16).
* matplotlib is literally everywhere and there will always be users that prefer its simplicity and publication-quality output, despite its inability to do 3D right.
* Focusing on Plotly for "the notebook experience" will allow us to leverage its awesome interactive features.

# Proposal

1. Keep the `OrbitPlotter` class as the only method for matplotlib-based, 2D static plot generation (at most, rename it to `StaticOrbitPlotter`, but it's a bit long)
2. Rework the notebook plotting API and remove the `OrbitPlotter2D` and `OrbitPlotter3D` classes from the public API

# Ideas

Following the previous proposal, we discuss interactive plotting workflows. All the static part stays the same.

## Plotting a single orbit

```python
from poliastro.examples import iss

iss.plot()
```

**The default representation should be 3D**, which gives more insight about the orbit.

Notice that `plot` returns a new Plotly `FigureWidget` so it gets shown in the notebook directly. If it returns a `Figure`, then we need more boilerplate:

```python
from poliastro.example import iss
from plotly.offline import iplot
from plotly.offline import init_notebook_mode
init_notebook_mode()

iplot(iss.plot())
```

This has the disadvantage that the figure won't be saved as output by default, as discussed in https://github.com/jupyter-widgets/ipywidgets/issues/1632#issuecomment-407648729.

* If possible, we should avoid circular dependencies between `poliastro.plotting` and `poliastro.twobody.Orbit` (or ugly imports will be needed)
* ~~To separate interactive vs batch workflows, should we do automatic backend selection? Add an extra parameter to `Orbit.plot`? Offer a totally different API instead?~~ _(No need to worry, as there are no backends)_

## Plotting two orbits in the same cell

```python
iss.plot()
churi.plot()
```

There can only be one output per cell, and globally tracking the figure would be difficult (and probably confusing). Therefore, we don't do anything special and just output the last plot.

## Plotting one orbit in a user-created figure

Both `Figure` and `FigureWidget` are initialized in the same way (they both inherit from `plotly.basedatatypes.BaseFigure`): `data` (optional, to create an empty figure), `layout` (optional) and `frames` (for animations).

```python
from plotly.graph_objs import Figure, FigureWidget

fig = FigureWidget()
iss.plot(fig=fig)
```

Notice that *this should return the figure being plotted*, for consistency with the "no figure" case. This means that, if the user decides to create a `Figure` instead, the code would look like this:

```python
from poliastro.example import iss
from plotly.offline import iplot
from plotly.offline import init_notebook_mode
init_notebook_mode()

fig = Figure()
iss.plot(fig=fig)
iplot(fig)

# Or, alternatively
fig = Figure()
iplot(iss.plot(fig=fig))

# And, although pointless
iplot(iss.plot(fig=Figure()))
```

## Plotting two orbits in the same figure

This should be as easy as the previous case.