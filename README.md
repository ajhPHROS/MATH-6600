# MATH 6600: Methods of Applied Mathematics

This is the main repository of course materials for MATH 6600 at RPI, Fall 2026. The syllabus is posted in the README below. Lecture notes, homework, exams, and supplementary materials will be posted here or linked through Piazza and Gradescope (RCS access only).

> **Course description (from [RPI Catalog](https://catalog.rpi.edu/preview_course_nopop.php?catoid=11&coid=18982))**
>
> _Linear vector spaces; eigenvalues and eigenvectors in discrete systems; eigenvalues and eigenvectors in continuous systems including Sturm-Liouville theory, orthogonal expansions and Fourier series, Green’s functions; elementary theory of nonlinear ODEs including phase plane, stability and bifurcation; calculus of variations. Applications will be drawn from equilibrium and dynamic phenomena in science and engineering._
>
> Prerequisites: differential equations ([MATH 2400](https://catalog.rpi.edu/preview_course_nopop.php?catoid=10&coid=17197)) and advanced calculus ([MATH 4600](https://catalog.rpi.edu/preview_course_nopop.php?catoid=24&coid=52217)).


## Syllabus

**Lectures**: Tuesday/Friday 10–11:50am in JEC 3207

**Instructor**: Andrew Horning

**Office Hours:** Tuesday 3-4pm and Friday 4-5pm in Amos Eaton 328

**Contact:** hornia3@rpi.edu

**Course Tools:** Communicate (announcements, questions, and discussion) through [Piazza](https://piazza.com/). View and submit homework assignments on [Gradescope](https://www.gradescope.com/). The mid-term will be in-class and the final project will be submitted on Gradescope.

**Grading:** 25% homework (due every 1-2 weeks), 25% mid-term (Oct 30), 25% project (Dec 4), 25% oral exam (Dec 7-11). Problem sets must be submitted to Gradescope before the deadline on the due date. Regrade requests can be made on Gradescope within one week of return.

**Collaboration and Academic Integrity:** To maximize your learning objectives, reserve time to work on each problem independently before discussing it with your classmates. Always write up the solution on your own and acknowledge your collaborators. Copying solutions directly from peers, books, internet sources, or AI tools is strictly prohibited.

**Accomodations and Disability Services:** If you have approved accommodations through the Office of Disability Services for Students ([DSS](https://studenthealth.rpi.edu/list-services/disability-student-services)), please reach out to me early in the semester. We are committed to equal access for all students and will be happy to facilitate the use of approved accommodations. 

## Project

Write a 10-12 page report that reviews either a "method" (e.g., matched perturbation expansions) or a "problem" (e.g., elliptic partial differential equations on the disk) in applied mathematics. Your report should include:
>
> *Review*: Why is this method or problem important, what is its history, and what are
the important publications and references? (A comprehensive bibliography is
expected: not just the sources you happened to consult, but a complete set of
sources you would recommend that a reader consult to learn a fuller picture.)
>
> *Description*: A concise mathematical description of the problem or method you are studying. If you are focusing on a *method*, you should clearly describe its scope: what problems can it be applied to? What are its strengths and limitations? If you are studying a *problem*, you should discuss key properties: what is the key structure/behavior in the problem and its solution? What are the primary methods used to make progress solving or analyzing this problem?
> 
> *Application*: Illustrate the key strengths, limitations, and characteristics of your *method* by working through a concrete instance of a problem OR study your *problem* by applying one or more methods to analyze and (if possible) construct solutions or approximate solutions.
>
The report should be written in clear and concise language at a level that is accessible to your fellow classmates. Graphical illustrations of key concepts are highly encouraged when possible. Numerical experiments are encouraged but not required. 

A list of possible candidates for project topics will be assembled below as the semester progresses, with references to get you started.
* Randomized NLA: Fast methods for solving problems in linear algebra using randomized algorithms.
    - [Classic randomized SVD](https://arxiv.org/abs/0909.4061)
    - [Randomized trace estimation](https://arxiv.org/abs/2010.09649)
    - [Hierarchical low-rank matrices](https://arxiv.org/abs/1001.0149)
* Operator learning: Learn the Green's function of a partial differential equation from input-output data using, e.g., SVD of Green's function.
    - [Elliptic PDEs](https://arxiv.org/abs/2102.00491)
    - [Parabolic PDEs](https://arxiv.org/abs/2204.12789)
    - [Neural network approach](https://arxiv.org/abs/2210.16016)
    - [Random Features Model](https://arxiv.org/abs/2005.10224)
* Principle Component Analysis (PCA): extensions of PCA and Kernel PCA that are robust to noise, promote sparsity, etc.
    - [Kernel PCA](https://ieeexplore.ieee.org/abstract/document/6790375)
    - [Robust PCA](https://arxiv.org/abs/0912.3599)
* Dynamic Mode Decomposition (DMD): A PCA-like algorithm for data with a time component (many variants like piDMD, eDMD, mpDMD).
    - [The DMD Textbook](https://epubs.siam.org/doi/book/10.1137/1.9781611974508)
    - [Physics-informed DMD](https://arxiv.org/abs/2112.04307)
* Applied Koopman Theory: Operator framework for analyzing dynamical systems from data. Often applied in tandem with DMD algorithms for data-driven tasks.
    - [Modern Koopman theory](https://arxiv.org/abs/2102.12086)
    - [Applied Koopmanism](https://arxiv.org/abs/1206.3164)
* Kernel machines and reproducing kernel Hilbert spaces in machine learning.
    - [Kernel Methods in ML](https://arxiv.org/abs/math/0701907)



## Assignments

- [Homework 1](hw/hw01.pdf) is due by 6pm on Wednesday, September 9. See solutions [here](https://piazza.com/class/mtbqhy9rr432i1/post/17).
- [Homework 2](hw/hw02.pdf) is due by 6pm on Friday, September 25. See solutions [here](https://piazza.com/class/mtbqhy9rr432i1/post/27)
- [Homework 3](hw/hw03.pdf) is due by ~~6pm on Wednesday, October 7~~ 6pm on Monday, October 12. See solutions [here](https://piazza.com/class/mtbqhy9rr432i1/post/29)
- [Homework 4](hw/hw04.pdf) is due by 6pm on Monday, October 26. See solutions [here](https://piazza.com/class/mtbqhy9rr432i1/post/34)
- [Homework 5](hw/hw05.pdf) (Project Proposal) is due by 6pm on Wednesday, November 11.
- [Homework 6](hw/hw06.pdf) is due by 6pm on Friday, November 20. See solutions [here](https://piazza.com/class/mtbqhy9rr432i1/post/60)
  
## Lecture summaries

### Lecture 1

- Course logistics and introduction
- "Slicing" complex problems into simple pieces
- 2 familiar ways to slice: Taylor and Fourier

[Notes](notes/lecture01.pdf)

### Lecture 2

- Taylor polynomials and their remainders
- Convergence of Taylor series
- Fourier series, coefficients, and convergence

[Notes](notes/lecture02.pdf)

### Lecture 3

- Linear algebra for functions
- Abstract vector spaces and subspaces
- Span, dependence, dimension, basis

[Notes](notes/lecture03.pdf)

### Lecture 4

- Measuring "size" in a function space
- Inner products and orthogonality
- Completeness and Hilbert spaces

[Notes](notes/lecture04.pdf)

### Lecture 5

- Best approximation in a Hilbert space
- The orthogonal residual picture
- Orthogonal projection (finite-dimensional)

[Notes](notes/lecture05.pdf)

### Lecture 6

- Orthonormal sets in infinite dimensions
- What makes an orthonormal set a basis?
- Expansion in an orthonormal basis

[Notes](notes/lecture06.pdf)

### Lecture 7 

- Fourier series as an ONB
- Bessel's inequality and Parseval's identity
- Gram-Schmidt orthogonalization

[Notes](notes/lecture07.pdf)

### Lecture 8

- Legendre polynomials
- Quasimatrices
- The QR decomposition of a quasimatrix

[Notes](notes/lecture08.pdf)

### Lecture 9

- Best approximation via QR
- What makes a good basis?
- Example: Legendre vs Monomials

[Notes](notes/lecture09.pdf) | [Demo](demos/demo01.m)

### Lecture 10

- Intro to linear transformations
- Differentiation, integration, and projection
- Polynomial interpolation as oblique projection

[Notes](notes/lecture10.pdf)

### Lecture 11

- Interpolation vs best approximation
- The matrix of a linear transformation
- The linear algebra of series solutions to ODEs

[Notes](notes/lecture11.pdf) | [Demo](demos/demo02.m)

### Lecture 12

- The nullspace of a linear transformation
- Boundary conditions via boundary bordering
- Singular points and modified series solutions

[Notes](notes/lecture12.pdf)

### Lecture 13

- More on modified power series solutions
- Criterion for a regular singular point
- Fuch's theorem for regular singular points

[Notes](notes/lecture13.pdf)

### Lecture 14

- What makes a linear equation well-posed?
- Bounded inverses and Neumann series
- An infinite-dimensional example

[Notes](notes/lecture14.pdf)

### Lecture 15

- Nullspace, range, and well-posedness
- The adoint of a linear operator
- The four fundamental subspaces

[Notes](notes/lecture15.pdf)

### Lecture 16

- Differentiation in the Fourier basis
- Diagonalization and the characteristic polynomial
- Bases for the four fundamental subspaces 

[Notes](notes/lecture16.pdf)

### Lecture 17

- Revisiting well-posedness and four fundamental subspaces
- The inverse of a differential operator
- Example: the inverse of the harmonic oscillator

[Notes](notes/lecture17.pdf)

### Lecture 18

- Green's functions and integral kernels
- Two approaches to construct a Green's function
- Introducing the Dirac delta distribution

[Notes](notes/lecture18.pdf)

### Lecture 19

- Constructing Green's functions with the Dirac delta
- Example: Green's function of the 1D Poisson equation
- Green's functions and integral reformulation

[Notes](notes/lecture19.pdf)

### Lecture 20

- Intro to Hilbert-Schmidt operators
- Three properties of H-S operators
- The singular value decomposition (SVD)

[Notes](notes/lecture20.pdf)

### Lecture 21

- The SVD of a H-S operator
- The SVD and the four fundamental subspaces
- Low-rank approximation of H-S operators

[Notes](notes/lecture21.pdf)



