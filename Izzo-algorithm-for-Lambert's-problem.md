### Iteration schemes

There are some subtle naming convention details that I need to clarify.

> **Gooding algorithm employs Halley iterations, while we make use of Householder iterative scheme.** While Halley’s
method has a slighlty lower complexity and does not need to compute also the third derivative from Eq.(22), our iterative scheme reaches, in the case M = 0, a comparable accuracy in only 2 iterations on average compared to the 3 iterations needed for the Gooding case.

* Halley's method https://en.wikipedia.org/wiki/Halley%27s_method
* Higher order http://numbers.computation.free.fr/Constants/Algorithms/newton.html
* Source paper http://www.sztaki.hu/~bozoki/oktatas/nemlinearis/SebahGourdon-Newton.pdf
* A more mathematical approach http://math.sfsu.edu/fpsac/pdfpapers/dmAN0162.pdf