<!--TOC-->

# Table of Contents
* [GSoC 2025 Projects](#gsoc-2025-projects)
  * [Enhancing the 2D Regularized Boolean Operation Demo](#enhancing-the-2d-regularized-boolean-operation-demo)
  * [Manifold Meshing with Guaranteed Smallest Edge Length](#manifold-meshing-with-guaranteed-smallest-edge-length)
  * [Hexahedral mesh generation](#hexahedral-mesh-generation)
  * [Tetrahedral Isotropic Remeshing Parallelization](#tetrahedral-isotropic-remeshing-parallelization)
  * [Vector graphics on surfaces](#vector-graphics-on-surfaces)
  * [Homotopy and homology loops on surfaces](#homotopy-and-homology-loops-on-surfaces)
  * [Robust surface networks discretization](#robust-surface-networks-discretization)
  * [Enhanced Dual Contouring](#enhanced-dual-contouring)
* [Information Candidates Should Supply](#information-candidates-should-supply)
* [Previous Project Ideas and Successful Projects](#previous-project-ideas-and-successful-projects)

<!--TOC-->

The CGAL Project is applying as a mentoring organization of the [Google Summer of Code](https://summerofcode.withgoogle.com) 2025.
On this page we present some project ideas as well the [information](#information-candidates-should-supply) applicants have to provide us.
**GSoC applicants are welcome to propose other ideas and check if a mentor is interested in supervising it**. For new project
proposals, contact us at [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr).

## GSoC 2025 Projects

### Enhancing the 2D Regularized Boolean Operation Demo
**Mentor**: Efi Fogel

**Project description:**
The new demonstration program of the "2D Regularized Boolean Operations" package demonstrates various operations on polygons, such as, union, intersection, and Minkowski sum. It also demonstrates the application of several operations in a pipeline fashion. The demo has not been published yet; it requires a few enhancements, such as the support of Boolean operations on general polygons bounded by non-linear curves and a port to Qt6 (from Qt5).

**Required Skills:** Qt6, geometry, code development tools (e.g., git), and C++14 proficiency

**Contact:** efifogel@gmail.com

**Duration:** 350h

### Manifold Meshing with Guaranteed Smallest Edge Length
**Mentor**: Martin Skrodzki, Sven Oesau

**Project description:**
Point cloud meshing is an important topic present in different fields of research and various applications such as reverse engineering, rapid prototyping, or architecture.
While CGAL currently provides different meshing options via a Poisson approach, an Advancing Front algorithm, or a scale-space technique, the implemented solutions do not come with a guarantee on the output.
Therefore, we propose the implementation of an algorithm that provides a guarantee for the output mesh to be both manifold and adhere to a minimum edge length.
The latter contributes to triangle quality as it prevents slivers and other malformed triangles.

We propose to implement the algorithm as an additional option for meshing point sets with CGAL.
The project can be extended to use the algorithm also for remeshing of existing meshes to improve their quality.
Further, a preliminary feature detection step can be implemented to make the algorithm feature-preserving.
These additional steps would make the algorithm a 350h project.

Resources:
* The paper to be implemented: ["Isotropic Point Cloud Meshing using unit Spheres (IPCMS)"](https://arxiv.org/abs/2305.07570) (ArXiv Version, will be presented at the International Meshing Round Table 2024)
* [Supplementary Material to the paper](https://graphics.tudelft.nl/guaranteed-smallest-edge-length-manifold-meshing)
* Already existing [CGAL Reconstruction from Point Clouds](https://doc.cgal.org/latest/Manual/tuto_reconstruction.html) using Poisson, Advancing Front, and Scale Space and the [CGAL Polygonal Surface Reconstruction](https://doc.cgal.org/latest/Polygonal_surface_reconstruction/index.html#Chapter_PolygonalSurfaceReconstruction)

**Required Skills:** C++17, Geometry Processing, Mesh Processing, Point Cloud Processing

**Contact:** m.skrodzki@tudelft.nl, sven.oesau@geometryfactory.com

**Duration:** 175h (or 350h when also doing remeshing)

### Tetrahedral Isotropic Remeshing Parallelization
**Mentor**: Jane Tournois

**Project description:**

The goal of this project is to parallelize the code of the [Tetrahedral Remeshing](https://doc.cgal.org/latest/Tetrahedral_remeshing/index.html) algorithm available in CGAL. This multi-material tetrahedral remeshing algorithm [2] is based on local and atomic operations such as edge collapse, edge split and edge flip, that could be performed in parallel to improve the performances of the code. The 3D Triangulations [3] and Tetrahedral Mesh Generation package [4] provide a framework to implement mesh operations concurrently. The same framework will be used to parallelize the remeshing algorithm, with the Intel TBB library [5].

Resources:
* [1] CGAL [Tetrahedral Remeshing package](https://doc.cgal.org/latest/Tetrahedral_remeshing/index.html)
* [2] The original publication [Multi-Material Adaptive Volume Remesher](https://perso.telecom-paristech.fr/boubek/papers/MADVolumeRemesher)
* [3] CGAL [3D Triangulations](https://doc.cgal.org/latest/Triangulation_3/index.html)
* [4] CGAL [Tetrahedral Mesh Generation package](https://doc.cgal.org/latest/Mesh_3/index.html)
* [5] Intel [Threading Building Blocks](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onetbb.html)

**Required Skills:** C++17, Mesh Processing, Computational Geometry, Parallelism with TBB

**Contact:** jane.tournois@geometryfactory.com

**Duration:** 350h

### Vector graphics on surfaces
**Mentor**: Claudio Mancinelli, Sébastien Loriot

**Project description:**

The project consists in creating a Graphical User Interface (GUI) in CGAL supporting the algorithms proposed in
[1],[2],and [3]. These algorithms allow the user to trace basic geometric primitives such as geodesics, Bézier and B-Spline
curves (including rational ones) and geodesic polygons. Some of these algorithms are already implemented
in CGAL (i.e, [1] and few constructions of [2]), the first goal of this project is to design a framework in which all these
operations are supported and that they can be combined to decorate a surface.
The GUI should mimic the behavior of classical drawing systems in 2D (e.g., Inkscape or Adobe Illustrator), i.e.,
it should allow editing operations on the geometric primitives via an intuitive click-and-drag procedure.
The second goal consists in allow the user to extrude/carve the mesh using these geometric primitives as strokes.
For example, it should be possible to carve the mesh along a given Bézier spline.


Resources:
* [1] [b/Surf: interactive Bézier splines on surfaces](https://cmancinelli.com/wp-content/uploads/2022/05/bezier_tvcg.pdf)
* [2] [Computing the Riemannian center of mass on meshes](https://cmancinelli.com/wp-content/uploads/2023/06/GMP2023.pdf)
* [3] [Vector graphics on surfaces using straightedge and compass constructions](https://cmancinelli.com/wp-content/uploads/2022/04/PrimitivesOnSurfaces.pdf)

**Required Skills:** C++17, Geometry Processing, Discrete Differential Geometry

**Contact:** claudio.mancinelli@unige.it, sebastien.loriot@cgal.org

**Duration:** 175h

### Homotopy and homology loops on surfaces
**Mentor**: Enrico Puppo, Sébastien Loriot

**Project description:**

The project consists in implementing in CGAL algorithms for extracting homotopy and homology loops from triangle meshes representing surfaces of genus higher than zero. The implementation is based on known algorithms (see references); some (non-CGAL) code is available for these algorithms. A first algorithm extracts a minimal system of independent homotopy loops, each consisting of a polyline crossing the mesh, and all passing through a common vertex, called the source: this provides a basis for the homotopy. A second algorithm takes in input the system of loops and relaxes each loop independently, by freeing it from the source and contracting to a homotopic locally shortest loop; this provides a basis for the homology. The final API shall consist of a function in the CGAL library, which takes in input a mesh and provides either a system of either homotopy or homology loops in the form of polylines on the mesh.


Resources:
* [1] [J. Erickson and K. Whittlesey. 2005. Greedy optimal homotopy and homology generators.
In Proc. 16th ACM-SIAM Symp. Disc. Alg., Vol. 5. 1038–1046] (https://jeffe.cs.illinois.edu/pubs/pdf/gohog.pdf)
* [2] [S.-Q. Xin, Y. He, and C.-W. Fu. 2012. Efficiently Computing Exact Geodesic Loops
within Finite Steps. IEEE Trans. Vis. Comp. Graphi. 18, 6 (2012), 879–889.](https://ieeexplore.ieee.org/document/5928345/)
* [3] [C. Mancinelli, G. Nazzaro, F. Pellacini, and E. Puppo. 2022. b/Surf: Interactive Bézier
Splines on Surfaces.IEEETrans.VIs.Comp.Graph(2022).](http://cmancinelli.com/wp-content/uploads/2022/05/bezier_tvcg.pdf) (only Sec.5.1)
* [4] [BoolSurf: Boolean Operations on Surfaces
M Riso, G Nazzaro, E Puppo, A Jacobson, Q Zhou, F Pellacini
ACM Transactions on Graphics (TOG) 41 (6), 1-13](https://ggg.dibris.unige.it/pdf/boolsurf.pdf) (only Sec.4.4 - Fig.16)

**Required Skills:** C++17, Geometry Processing, notions of Algebraic Topology

**Contact:** enrico.puppo@unige.it, sebastien.loriot@cgal.org

**Duration:** 175h

### Robust surface networks discretization
**Mentor**: Simon Lopez, Sébastien Loriot

**Project description:**

The efficient discretization of implicit surface networks is of importance for many applications ranging from traditional CAD to medical imagery or geological modeling. Though CGAL provide the `Mesh_3` package to approximate generic implicit surfaces, the algorithm requires the detection of all surfaces intersections beforehand to provide good quality results. Nevertheless, in many practical situations, it is perfectly acceptable to approximate implicit functors by piecewise linear functions on a given mesh. Consequently, the first goal of the project will be to implement the algorithm of the paper "Robust computation of implicit surface networks for piecewise linear functions" by Du *et al.* [1] to discretize implicit surface networks. The implementation will rely on the CGAL 3D linear cell complex structure [2] to keep track of discretization and of the splitting of some simplicial cells into smaller parts. The existing algorithm will be adapted to take into account boolean relations between surfaces and otpimizing out the evaluation of some functors. The second part of the project will be devoted to taking into account the discontinuities of a subset of implicit functors along specific network surfaces.

Resources:
* [1] [Robust computation of implicit surface networks for piecewise linear functions, by *Du* et al.](https://dl.acm.org/doi/10.1145/3528223.3530176) and its [C++ implementation available on github](https://github.com/duxingyi-charles/Robust-Implicit-Surface-Networks)
* [2] CGAL [Linear cell complex package](https://doc.cgal.org/latest/Linear_cell_complex/index.html)

**Required Skills:** C++17, Geometry Processing, Mesh Processing

**Contact:** sebastien.loriot@cgal.org, s.lopez@brgm.fr

**Duration:** 350h

### Enhanced Dual Contouring
**Mentor**: Mael Rouxel-Labbé, Pierre Alliez

**Project description:**

A previous GSoC launched the process of adding classic contouring methods to CGAL: Marching Cubes and Dual Contouring. This packaged is about to be finalized and will be integrated soon into CGAL (https://github.com/CGAL/cgal/pull/6849). Many enhancements exist for the Dual Contouring method to improve its robustness: placement of the dual point, improved conditioning of the SVD matrices, or on-the-fly refinement of the underlying grid [1]. Another aspect is speed, as a grid structure is well adapted to GPU computation.

The project will first focus on manifold contouring methods and robustness in standard C++. If there is time and the candidate has the required skills, we can also explore runtime aspects and the conversion to a GPU implementation. If there is time and the candidate does not have the required skills, we shall explore the implementation of other contouring methods such as Dual Marching Cubes [2].

Resources:
* [1] [Manifold Dual Contouring](https://ieeexplore.ieee.org/document/4297690)
* [2] [Dual Marching Cubes](https://www.cs.rice.edu/~jwarren/papers/dmc.pdf)
* [Feature-Sensitive Subdivision and Isosurface Reconstruction](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=b2209e3f6c05091f65d6abf91580a985adb2c37f)

**Required Skills:** C++17, Dual Contouring, linear algebra / quadric error metrics, possibly GPU algorithms

**Contact:** mael.rouxel.labbe@geometryfactory.com

**Duration:** 350h

## Information Candidates Should Supply
The application process has several steps. Before contacting anybody verify that you are eligible (Check section 7.1 of the official [rules](https://summerofcode.withgoogle.com/rules)). The next step is to contact the mentor
of the project you are interested in. You have to convince him that you are the right person to get the job
done. The next step is to work out more details and to contact the mentoring organization by providing
the following information by email to [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr):

* Project:
  * Select a project in the list and provide your personal and detailed description. If you wish to work on another idea of your own, we are pretty open as long as this serves the goal of consolidating CGAL as a whole.
  * Provide a proposal of a technical solution with your envisioned methodology. The more detailed the better.
  * Explain how the solution will be available to the user, in which form. Do not forget the documentation, unitary tests and cross-platform aspects.
  * Provide a realistic schedule with objectives (one every two weeks for example) and deadlines. Focus on mid-term objectives as well as on the final evaluation.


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

## Previous Project Ideas and Successful Projects
* [2024](GSoC_2024)
* [2023](GSoC_2023)
* [2022](GSoC_2022)
* [2021](GSoC_2021)
* [2020](GSoC_2020)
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
