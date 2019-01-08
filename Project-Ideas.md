<!--TOC-->

# Table of Contents
* [GSoC 2019 Projects](#gsoc-2019-projects)
  * [Make OpenGR able to work directly with CGAL point clouds.](#make-opengr-able-to-work-directly-with-cgal-point-clouds)
  * [Compute a shortest non-contractible cycle on a surface.](#compute-a-shortest-non-contractible-cycle-on-a-surface)
  * [Basic viewers in CGAL](#basic-viewers-in-cgal)
* [Information Candidates Should Supply](#information-candidates-should-supply)
* [Previous Year Project Ideas Pages](#previous-year-project-ideas-pages)

<!--TOC-->

The CGAL Project is an applying mentoring organization of the [Google Summer of Code](https://summerofcode.withgoogle.com) 2019.
On this page we present some project ideas as well the [information](#information-candidates-should-supply) applicants have to provide us.
GSoC applicants are welcome to propose other ideas and check if a mentor is interested in supervising it. For new project
proposals, contact us at [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr).

## GSoC 2019 Projects
### Make OpenGR able to work directly with CGAL point clouds.
**Mentor(s)**: Nicolas Mellado and Sebastien Loriot

**Project description:**
A wrapper to the [OpenGR](https://github.com/STORM-IRIT/OpenGR) for global registration of point clouds was recently added in the CGAL library. In the current version, the memory for storing the point has to be duplicated due to the current API of OpenGR. The goal of this project is to integrate into OpenGR an abstraction layer around the point and normal type so that the CGAL types (among other) can be directly used. If time allows the CGAL wrapper will be extended to better cover the different methods provided by OpenGR.

**Required Skills:** C++, generic programming

**Contact:** sebastien.loriot@cgal.org

### Compute a shortest non-contractible cycle on a surface
**Mentors**: Guillaume Damiand and Francis Lazarus

**Project description:**
A new package about computation of some topological invariants on surfaces is under development in CGAL. The goal of this project is to add a new method in this package in order to compute a shortest non-contractible cycle on a given surface. The goal is to implement the algorithm described in [this paper](http://monge.univ-mlv.fr/~colinde/pub/09edgewidth.pdf) (Algorithms for the edge-width of an embedded graph, Sergio Cabello, Éric Colin de Verdière, Francis Lazarus, Computational Geometry, Volume 45, Issues 5–6, 2012, Pages 215-224).

**Required Skills:** Computational geometry, C++, generic programming

**Contacts:** guillaume.damiand@liris.cnrs.fr and Francis.Lazarus@gipsa-lab.grenoble-inp.fr

### Basic viewers in CGAL
**Mentor**: Guillaume Damiand

**Project description:**
CGAL provides now basic viewers, i.e. global functions allowing to visualize in 3D some CGAL data-structures. These small viewers are very usefull in order to visualize the result of an algorithm, and can help to debug some code. For now, 5 basic viewers exist, for Polyhedron, Surface_mesh, Triangulation_2, Triangulation_3 and Linear_cell_complex. The goal of this project is to develop more basic viewers for other CGAL data-structures. 

**Required Skills:** C++, generic programming

**Contact:** guillaume.damiand@liris.cnrs.fr

### Generalized Global Regularization
**Mentor**: Dmitry Anisimov

**Project description:**
The goal of this project is to create a new CGAL package that combines the global regularization algorithm from Section 3 [in this paper](https://hal.inria.fr/hal-01740958/file/kippi.pdf) and all other regularization techniques already available in CGAL. 

The main task is to create a generic API for the global algorithm above such that it can handle arbitrary input items, connectivity among items, and regularization conditions. When this API is ready, the 2D instance of this algorithm for regularizing 2D lines in a plane should be implemented. If time allows, the student can also work on a 3D version for regularizing planes.

_Input:_ As a starting point for the student, I already have the 2D working and quite well-tested version of the algorithm to use it as a reference when working on the new code.

_Support:_ Concerning me as a mentor, I have some experience with applying different regularization techniques, including the one discussed. I also implemented this algorithm in 2D and have some ideas on how to improve its API. This is my second GSoC as a mentor and so I know the process quite well.

_Impact:_ By implementing this change, the student will make a great impact onto current geometry processing pipelines and, in particular, it will be very useful in the urban reconstruction topic.

**Required Skills:** C++, generic programming, quadratic programming, basic geometry

**Contact:** dmitry.anisimov@inria.fr

## Information Candidates Should Supply
The application process has several steps. Before contacting anybody verify that you are eligible, that is
that you are enrolled as student, don't get a tuition fee, etc. The next step is to contact the mentor
of the project you are interested in. You have to convince him that you are the right person to get the job
done. The next step is to work out more details and to contact the mentoring organization by providing
the following information by email to [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr):

* Project:
  * Select a project in the list and provide your personal and detailed description. If you wish to work on another idea of your own, we are pretty open as long as this serves the goal of consolidating CGAL as a whole.
  * Provide a proposal of a technical solution with your envisioned methodology. The more detailed the better.
  * Explain how the solution will be available to the user, in which form. Do not forget the documentation, unitary tests and cross-platform aspects.
  * Provide a realistic schedule with objectives (one every two weeks for example) and deadlines. Focus on mid-term objectives as well as on the final evaluation.
  * Provide a formal commitment that you will be involved full time on the GSoC. This is absolutely mandatory.


* Personal data:
  * First name, last name, affiliation and geographical location.
  * A brief list of the main studies and programming courses attended, with ranking.
  * List of the most important software projects contributed and success.
  * Which are your best skills in terms of programming and scientific computing?
  * In general what is your taste in terms of programming? language, methodology, team work, etc.
  * Is there anything that prevents you from working full time on the project during the program period?
  * How do you see your involvement after the program ends? Do you see yourself pushing the project further, or do you see yourself contributing to other CGAL projects?
  * Are you more interested in the theory/scientific aspect of CGAL, or do you feel more like a hacker?
  * What are your long-term wishes in terms of job?

## Previous Year Project Ideas Pages
* [2018](GSoC_2018)
* [2017](https://www.cgal.org/gsoc/2017.html)
* [2016](https://www.cgal.org/gsoc/2016.html) (not accepted)
* [2015](https://www.cgal.org/gsoc/2015.html) (not accepted)
* [2014](https://www.cgal.org/gsoc/2014.html)
* [2013](https://www.cgal.org/gsoc/2013.html)
* [2012](https://www.cgal.org/gsoc/2012.html)
* [2011](https://www.cgal.org/gsoc/2011.html)
* [2010](https://www.cgal.org/gsoc/2010.html)