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

## 2D vs 3D

As a result of projection, 2D plots are more complicated to produce than 3D plots, however they are an invaluable tool because of its simplicity. At this moment, there is an essential difference between 2D and 3D plots: in 3D we set the **view**, which is an orbit-agnostic property, and in 2D we set the **frame**, which is an orbit-related property.

When we set the **frame** in 2D plots, the `(1, 0, 0)` vector is used as X and `(0, 1, 0)` is used as Y. This is an implicit decision that cannot be overriden. The reason it is a good decision is because it is consistent with 3D plots, that use `(1, 0, 0)` as X, `(0, 1, 0)` as Y, and `(0, 0, 1)` as Z, with the addition of a default **view**.

# About "backends"

TL;DR: Say "no" to backends.

The word "backend" seems to imply that there is a unified API, and we already know that it is not that easy or even desirable. From https://github.com/poliastro/poliastro/issues/338#issuecomment-449955855:

* matplotlib is special-cased everywhere in Jupyter/IPython, and the logic that shows the figure is very difficult to replicate elsewhere.
* Alternative matplotlib backends, such as ipympl, still have some issues to retain PNG output, because of how the ecosystem works (see https://github.com/matplotlib/jupyter-matplotlib/issues/16).
* matplotlib is literally everywhere and there will always be users that prefer its simplicity and publication-quality output, despite its inability to do 3D right.
* Focusing on Plotly for "the notebook experience" will allow us to leverage its awesome interactive features.

# Proposal A

1. Keep the `OrbitPlotter` class as the only method for matplotlib-based, 2D static plot generation (at most, rename it to `StaticOrbitPlotter`, but it's a bit long)
2. Rework the notebook plotting API and remove the `OrbitPlotter2D` and `OrbitPlotter3D` classes from the public API

## Use cases

Following this, we discuss interactive plotting workflows. All the static part stays the same.

### Plotting a single orbit

```python
from poliastro.examples import iss

iss.plot()
```

**The default representation should be 3D**, which gives more insight about the orbit.

Notice that `plot` returns a new Plotly `FigureWidget` so it gets shown in the notebook directly. _This is the same behavior_ as pandas:

```python
>>> df.plot(ax=ax) is ax
True
```

If it returns a `Figure`, then we need more boilerplate:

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

### Plotting two orbits in the same cell

```python
iss.plot()
churi.plot()
```

There can only be one output per cell, and globally tracking the figure would be difficult (and probably confusing). Therefore, we don't do anything special and just output the last plot.

### Plotting one orbit in a user-created figure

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

#### Layouts

The layout of the `Figure*` would be overwritten after calling `.plot(fig=fig)`. _This is the same behavior_ as pandas:

![pandas plotting](https://i.imgur.com/sfrJBHg.png)

poliastro would need to update the layout to name the axis, add shapes and other things. Therefore, the user is expected to modify the layout *after* the `plot`, unless they know what they are doing.

### Plotting two orbits in the same figure

This should be as easy as the previous case... But we do not have a way to track whether the two orbits have the same attractor or not. This is a limitation.

## Plotting one orbit in 2D

```python
from poliastro.examples import iss

iss.plot2d()
```

The implicit decision here is to use the perifocal frame. This should still return a `FigureWidget`.

Alternatives:

* Have something like `iss.plot(kind="2d")` (with a default of `kind="3d"`). However, as explained earlier, 2D and 3D plots are slightly different in nature, and if we ever add a "view" parameter to `plot()`, it would not make sense in `plot(kind="2d")`, forcing us to write preliminary checks.

## Problems

As we don't have an `OrbitPlotter*` object anymore, we lose methods like `set_frame`, `set_view` or `set_attractor`. We should think carefully how this affects:

* Plotting orbits from two attractors
* Plotting only one attractor
* Changing the frame
* Changing the view

Helper methods, maybe?