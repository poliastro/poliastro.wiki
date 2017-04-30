## Interactive Orbit Visualization in 3D

*Suggested Mentor(s)*: Juan Luis Cano

*Difficulty*: Intermediate

*Astronomy knowledge needed*: Conic orbits

*Programming skills*: JavaScript/TypeScript, Python

### Description

While, on a first approximation, all orbital motion in the Solar System happens within a plane, this is by no means true for dwarf planets like Pluto, other bodies or spacecraft that perform out-of-plane flybys or orbital maneuvers. Ordinary 2D plots can still convey meaningful information but can lack perspective and interactivity.

![Mars Science Laboratory trajectory](http://i.imgur.com/w6kWJJb.png)

On the other hand, 3D visualization in Python has no clear champion and there are several competing libraries with conflicting requirements and several degrees of activity. [This issue in the OpenDreamKit project](https://github.com/OpenDreamKit/OpenDreamKit/issues/86) is a good summary of the state of the art, and [this poliastro issue](https://github.com/poliastro/poliastro/issues/22) highlights our own research efforts.

### Expected Outcomes

At the end of this project, a custom Jupyter widget would be available which, using ipywidgets and TypeScript (or JavaScript) to leverage some existing client-side graphical libraries, provides a simple API to produce three-dimensional plots of orbits, similar to what is already available for 2D in poliastro.

Some of the tasks that would have to be completed are:

1. Evaluate existing 3D JavaScript libraries and select the most useful one.
2. Create a Jupyter widget using ipywidgets and TypeScript (or JavaScript) that can plot interactive 3D line plots in the notebook interface, with the ability to rotate the perspective and show legends or tooltips.
3. Provide a Python API that takes poliastro `Orbit` objects and plots the corresponding osculating orbits using the previously created widget.

And two extra tasks that might require refactoring and that would be highly appreciated:

* Provide a way to plot only part of the orbit.
* Refactor the plotting code so it is more testable and easier to switch from 2D to 3D.

See [1](https://github.com/poliastro/poliastro/wiki/Simplify-State-objects) and [2](https://github.com/poliastro/poliastro/wiki/Make-propagation-functions-higher-level) for more information.

A successful proposal will demonstrate that the applicant has understood the current state of the plotting code and present tasks and timeline for the its completion.

---

## Interactive Porkchop Plots

*Suggested Mentor(s)*: Juan Luis Cano

*Difficulty*: Beginner

*Astronomy knowledge needed*: Lambert problem

*Programming skills*: Python, JavaScript/TypeScript

### Description

"A porkchop plot is a graphical interplanetary mission planning tool that depicts as a contour plot the required energy as a function of departure date and arrival date." [[Source](https://physics.stackexchange.com/a/123032/7641)]. They are extremely useful to visualize the launch opportunities for an interplanetary mission.

![Porkchop Plot](http://i.imgur.com/SXTVZE3.png)

This functionality is still missing from poliastro, although it should be easy to implement.

### Expected Outcomes

At the end of this project, a simple API to produce porkchop plots using poliastro would be available. The following tasks will have to be completed:

1. Gather enough validation cases to test the output of the implementation against. This can be found in websites or, more appropriately, in academic articles.
2. Implement the algorithm itself, which will make use of planetary ephemerides and the solution of the Lambert problem. If several branches or multiple revolutions are possible, make a decision based on the cases gathered before.
3. Explore parallelism opportunities using multiprocessing, joblib, numba, Dask, GPUs... To accelerate the algorithm. The problem is embarrassingly parallel.

And one extra task that would be highly desirable:

* Create and easily installable app, be it a desktop or web app that can be accessible from the Internet. Native code or web technologies might be needed for this.

A successful proposal will demonstrate that the applicant has done some previous research to understand the pieces involved in the algorithm and present tasks and timeline for the its completion.

---

## Planetary Reference Frames

*Suggested Mentor(s)*: Juan Luis Cano

*Difficulty*: Intermediate

*Astronomy knowledge needed*: Kinematics, Astronomical Time

*Programming skills*: Python

### Description

### Expected Outcomes

---

## Low-thrust Maneuvers

*Suggested Mentor(s)*: Juan Luis Cano

*Difficulty*: Advanced

*Astronomy knowledge needed*: Conic orbits

*Programming skills*: JavaScript/TypeScript, Python

### Description

### Expected Outcomes

