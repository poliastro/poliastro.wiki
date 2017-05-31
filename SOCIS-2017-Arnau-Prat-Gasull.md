# About me

- Name: Arnau Prat Gasull
- Age: 21
- Currently studying Aerospace Engineering at Universitat Politècnica de Catalunya
- Github: [aeronau](https://github.com/aeronau)
- LinkedIn: [aeronau](https://es.linkedin.com/in/aeronau)
- Languages: Catalan, Spanish, English and French

I am an Engineering student deeply interested in programming and its uses in problem solving, especially when this problems are related to the field I am willing to build my career in. I am often described as being motivated, responsible and proactive, though I tend to avoid being complimented as such :).

# Proposal

As part of the ESA SOCIS 2017 program, I would like to develop [Interactive Porkchop Plots](https://github.com/poliastro/poliastro/wiki/SOCIS-2017-Ideas-Page#interactive-porkchop-plots) as I feel this would be the best way to get introduced to the project. The following is a brief description on how I expect to develop the idea.

## Brief introduction

The aim of this project is to develop a solid API to produce reliable Porkchop plot taking advantage of interactive capabilities of matplotlib. I believe this library can provide the tools needed to output a figure like one in the [Ideas Page](https://github.com/poliastro/poliastro/wiki/SOCIS-2017-Ideas-Page) easily (or better).

In order to produce a plot, an algorithm has to be developed. At a first glance, this is the most difficult part of the project (not considering parallelization of code) and will require a good knowledge of Orbital Mechanics. Calculus will be fundamental in order to develop the algorithm.

Once the graphics using Python are created I may develop either a richer interactive tool to visualize the data (e.g. using JavaScript's three.js) or the algorithms required to make the code run in parallel (preferably). Obviously, if everything goes smoother than what I expect, why not implement both?

Parallelization of code can be achieved using multiple tools. Joblib and multiprocessing are easy to use and are well documented, but they can be hard to use alongside Numba, which in its turn provides some interesting features which will have to be explored.

### Notes

I am confortable with matplotlib, but the choice for the plotting tool has to be discussed thoroughly. I prefer working with consolidated libraries that work with Python and are greatly documented. I am aware of the advantages of using Plotly, which can also be considered as a viable option, but my experience with it is very limited. Whichever tool is chosen, it necessarily has to be Open Source.

## Main difficulties

- Because of the changes in the ESA SOCIS timeline I have not had enough time to deeply understand the inner workings of poliastro. Even though I have used poliastro on my Ubuntu, read and run some of the code, I find that I will need a few days to get comfortable with the package.
- Though I know a bit of Orbital Mechanics, I will have to fully understand the Lambert's problem. A good read on this subject is absolutely required (e.g. [Lambert's problem](http://ccar.colorado.edu/imd/2015/documents/LambertHandout.pdf), [The Application of Lambert's Theroem to the Solution of Interplanetary Transfer Problems](http://www.gravityassist.com/IAF1/Ref.%201-77.pdf)).
- Understanding the implications of the Porkchop plot and its uses may take its time before starting to program anything.
- I have experience programming in parallel with MPI using C, but none using Python. While the principles may still remain the same, I barely know the ecosystem. I may need help when exploring the parallelization of code.
- Numba and the multiprocessing library may be incompatible.
- I am afraid I will need some help in order to proceed in the developing of the main algorithm.

## Timeline

I will be available from the end (29th) of June to the end of September, but willing to dedicate a good chunk of the day to this project. I expect to work on this project for 12 weeks (approx.) and while I expect not to work on weekends, it will really depend on the work. Here is the distribution of the workload across these weeks:

- Week 0 (29th to 30th June): _Get in touch_ with the project administrators and members and understand the organization of the project. Re-learn _git_.
- Week 1 (3rd to 7th July): Create a _detailed workplan_ after having read all the required bibliography and the code directly related to the idea. _Become familiar_ with poliastro. Study the _implementation in alternative projects_. 
- Week 2 (10th to 14th July): _Gather validation cases_ from reliable websites and documents. _First approach_ at programming and _first lines of code_. _Check and test_ the compatibility with poliastro (first errors?). Understand the Lambert's problem and _think_ how the desired algorithm could be implemented.
- Week 3 (17th to 21st July): Full time coding the _algorithms needed to produce the data for the plot_. I will need supervision from the mentor.
- Week 4 (24th to 28th July): Full time coding the _algorithms_.
- Week 5 (31st July to 4th August): Full time coding the _visualization tool_ (plots). Take advantage of _contour plots_ in matplotlib. _Review of the work done_.
- Week 6 (7th to 11th August): If API is ready: _test, test and test_ (I am faster than I expected). If not: _code, code and code_ (I am slower than I thought).
- Week 7 (14th to 18th August): If everything is on track, explore _code parallelization_ (preferably) or the interactive JavaScript plotting tool. If not, _code API_.
- Week 8 (21st to 25th of August): _Discuss_ code parallelization with mentor and implement first algorithms.
- Week 9 (28th of Augutst to 1st of Semptember): _Code parallelization_.
- Week 10 (4th to 8th September): _Test_ the parallelization.
- Week 11 (11th to 15th September): _Test_ all code and check if _documentation_ is updated. Final tweaks.
- Week 12: End of SOCIS. Check if work has been done and the goals achieved. Discuss with the mentor how I have performed.
- Week 13: To be continued...
- ...

### Notes: 

- As soon as the code grows a little, documentation will be written. Tests will also be documented.
- At the end of the week a meetup with a member of the project would be desirable.
- Week 3, 4 and 5 may not strictly follow the plan, as I cannot precisely estimate the work.
- I may not be available every weekend.
- The timeline will be refined the more implicated I am with the project.
- This is a conservative timeline.

## Complementary work

I should also say that I can also put my two cents in more urgent tasks whenever possible.

# Related skills

Programming has always been a field of great interest to me, and I have explored multiple languages in order to accomplish different goals. I learned my fair share of web programming (HTML, CSS and a bit of JavaScript), but I have since moved on to C, Python, Julia and Matlab. C, Matlab and Python are the languages that I currently use the most and have some experience with them and some of the most popular libraries. I am familiar with Jupyter notebooks and I have used them from time to time for my personal projects. I forgot to say that I am one of those who delivers reports written in LaTeX or Lout with plots created using ggplot2 (R library).

Because I am studying Aerospace Engineering I believe I will be familiar with the vocabulary and algorithms used in the project.

## Weak points

- I have never contributed to middle-to-big projects, which definitely has to be considered a drawback. I want to learn a lot from these project, especially in terms of version control in big projects and contributor-to-contributor interaction.
- Although I am confortable using Python, I am not an expert. I expect not to have many problems using Python, but   I better keep Python and matplotlib's documentation close.

# Methodology

When I am faced with a new problem I break it into smaller problems which, when solved, have to be pieced together. In other words, I identify the links between them and organize them according to the order of dependence. Then I rate every problem according to a preference (importance) order. I use this information to choose which problem to tackle at the start of every session. The puzzle pieces are put in common as soon as I can, and a fast revision of the whole project is done after every session/couple of sessions.

I try to avoid skipping areas of code in order to write them later. I want to output a code that can be interpreted and checked as soon as possible. The code I write is always commented, but I will avoid comments that reference obvious operations. I use these comments to write the documentation, which is updated as soon as a change is made.

I will try to be as consistent as possible with the work done and share as much information as possible.

# Future work

I have always wanted to contribute to an Open Source project, so if everything goes according to plan I would like to continue being a member of this project. I would like to mantain the work done during the summer for some time.