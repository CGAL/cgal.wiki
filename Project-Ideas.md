<!--TOC-->

# Table of Contents
* [GSoC 2020 Projects](#gsoc-2020-projects)
  * [Implementing a Fast Distance Computation between Triangle Meshes](#implementing-a-fast-distance-computation-between-triangle-meshes)
  * [Enhancing the 2D Arrangement Demo (1)](#enhancing-the-2d-arrangement-demo-1)
  * [Enhancing the 2D Arrangement Demo (2)](#enhancing-the-2d-arrangement-demo-2)
  * [Enhancing the 2D Regularized Boolean Set Operations Demo](#enhancing-the-2d-regularized-boolean-set-operations-demo)
* [Information Candidates Should Supply](#information-candidates-should-supply)
* [Previous Year Project Ideas Pages](#previous-year-project-ideas-pages)

<!--TOC-->

The CGAL Project is applying as a mentoring organization of the [Google Summer of Code](https://summerofcode.withgoogle.com) 2020.
On this page we present some project ideas as well the [information](#information-candidates-should-supply) applicants have to provide us.
GSoC applicants are welcome to propose other ideas and check if a mentor is interested in supervising it. For new project
proposals, contact us at [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr).

## GSoC 2020 Projects


### Implementing a Fast Distance Computation between Triangle Meshes
**Mentor**: Young J. Kim and Sebastien Loriot

**Project description:**
Based on [`TANG, Min, LEE, Minkyoung, et KIM, Young J. Interactive Hausdorff distance computation for general polygonal models. In : ACM Transactions on Graphics (TOG). ACM, 2009. p. 74.`](http://graphics.ewha.ac.kr/HDIST/HDIST_Sig09.pdf),
this project consists in implement a fast and bounded error of the Hausdorff distance between two triangle meshes.
As an extension, the minimal distance between two triangle meshes will also be implemented using the same method.
Existing CGAL components will be used internally to perform the various operations described in the research article ([AABB-Tree](https://doc.cgal.org/latest/AABB_tree), [BGL](https://doc.cgal.org/latest/BGL), ...). The function will ultimately replace/complement the existing one in the [Polygon Mesh Processing](https://doc.cgal.org/latest/Polygon_mesh_processing/group__PMP__distance__grp.html#ga2b28867dc150931b2f12d17b77d15266) package.

**Required Skills:** Geometry Processing, C++, generic programming

**Contacts:** sebastien.loriot@cgal.org

### Enhancing the 2D Arrangement Demo (1)
**Mentor**: Efi Fogel

**Project description:**
Currently the demo supports (linear) segments, polylines, conic arcs, linear curves, circular arcs, and algebraic curves to some extent. The goal of this project is to enhance the 2D arrangement demo to support additional types of curves, namely, Bezier curves and algebraic curves.

This is a perfect project for GSoC. A developer that commits to pursue the goals of this project will learn to use the "2D Arrangement" package, other components of CGAL, and other libraries, such as QT. The purpose of the CGAL demos is to demonstrate the potential of the various components of CGAL using visual effects. The excitement and satisfaction, a developer of an application experience, are always enhances when visual effects are exploited. Demo programs of CGAL show the capabilities of the library and help the community evaluating it. A potential user can quickly determine whether a specific component of CGAL can be used to solve a problem she or he may have and how to go about it.

**Required Skills:** Computational geometry, C++, generic programming, 3D Graphics.

**Contacts:** efifogel@gmail.com

### Enhancing the 2D Arrangement Demo (2)
**Mentor**: Efi Fogel

**Project description:**
Currently the demo supports only arrangements in the plane. The goal of this project is to enhance the 2D arrangement demo to support 2D arrangements not only embedded in the plane, but also embedded in certain surfaces in space, e.g., arrangements of arcs of great circles embedded in the sphere. This is an upcoming feature of the "2D Arrangements" package.

Like the project above, this is also a perfect project for GSoC. A developer that commits to pursue the goals of this project will learn to use a significant upcoming feature of the "2D Arrangements" package that supports 2D arrangements on 3D surfaces. Similar to the project above, the developer will learn to use other components of CGAL, and other libraries, such as QT. The purpose of the CGAL demos is to demonstrate the potential of the various components of CGAL using visual effects—an enjoyable side effect of developing such applications especially when 3D graphics is involved. Demo programs of CGAL show the capabilities of the library and help the community evaluating it. A potential user can quickly determine whether a specific component of CGAL can be used to solve a problem she or he may have and perhaps how to go about it.

**Required Skills:** Computational geometry, C++, generic programming

**Contacts:** efifogel@gmail.com

### Enhancing the 2D Regularized Boolean Set Operations Demo
**Mentor**: Efi Fogel

**Project description:**
The "2D Regularized Boolean Set Operations" package consists of the implementation of Boolean set-operations on point sets bounded by x-monotone curves in 2-dimensional Euclidean space. In particular, it contains the implementation of regularized Boolean set-operations, intersection predicates, and point containment predicates. The demo program demonstrates all operations of this package and later on of the 2D Minkowski sum package as well.

This project is an excellent project for a brilliant student who wishes to gain experience with developing applications from an early stage using CGAL, Boost, and Qt5 (among the other). The demo was developed as a project of GSoC last year, and it is in its diapers, sort of speaking, so there is plenty of room for forward thinking without to much uprooting.

**Required Skills:** Computational geometry, C++, generic programming

**Contacts:** efifogel@gmail.com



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
* [2019](GSoC_2019)
* [2018](GSoC_2018)
* [2017](https://www.cgal.org/gsoc/2017.html)
* [2016](https://www.cgal.org/gsoc/2016.html) (not accepted)
* [2015](https://www.cgal.org/gsoc/2015.html) (not accepted)
* [2014](https://www.cgal.org/gsoc/2014.html)
* [2013](https://www.cgal.org/gsoc/2013.html)
* [2012](https://www.cgal.org/gsoc/2012.html)
* [2011](https://www.cgal.org/gsoc/2011.html)
* [2010](https://www.cgal.org/gsoc/2010.html)
