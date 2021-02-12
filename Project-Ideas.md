<!--TOC-->

# Table of Contents
* [GSoC 2021 Projects](#gsoc-2021-projects)
  * [Project Ideas Template Title](#project-ideas-template-title)
* [Previous Year Project Ideas Pages](#previous-year-project-ideas-pages)

<!--TOC-->

The CGAL Project is applying as a mentoring organization of the [Google Summer of Code](https://summerofcode.withgoogle.com) 2021.
On this page we present some project ideas as well the [information](#information-candidates-should-supply) applicants have to provide us.
**GSoC applicants are welcome to propose other ideas and check if a mentor is interested in supervising it**. For new project
proposals, contact us at [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr).

## GSoC 2021 Projects

### Project Ideas Template Title
**Mentor**: Mentor Name

**Project description:**
Project description with link to publications if needed

**Required Skills:** List of keywords (C++11, C++14, Triangulation, Arrangement, OpenGL, ...)

**Contact:** Put here the email address which should be used by applicants

### Moving Least Squares for point set smoothing and differential properties estimation
**Mentor**: MELLADO Nicolas, GIRAUDOT Simon

**Project description:**
The goal of this project is to add Moving Least Squares surface reconstruction algorithms to the point set processing component. This family of algorithms reconstruct an implicit surface from a point set by fitting and projecting each point on a primitive (plane, sphere) fitting its neighborhood. The resulting surface is a smooth approximation of the input point cloud (smoothing degree is controlled by the primitive type and neighborhood size). Depending on the used primitive, several differential properties of the surface can be estimated.
This work will be split in two parts. First, implement a wrapper to the [Ponca library](https://github.com/poncateam/ponca/tree/master), a lightweight library for point-based primitive fitting. Second, add algorithms exploiting this wrapper: e.g., smoothing, and differential estimators.
Related packages: 
 - point set smoothing: https://doc.cgal.org/latest/Point_set_processing_3/index.html#Point_set_processing_3Smoothing
 - differential estimators: https://doc.cgal.org/latest/Jet_fitting_3/index.html

**Required Skills:** C++14, Point Sets, Surface Fitting

**Contact:** nicolas.mellado@irit.fr, simon.giraudot@geometryfactory.com

### 3D Barycentric Coordinates for Convex Polyhedra with Triangular Faces
**Mentor**: Dmitry Anisimov

**Project description:**
The goal of this project is to implement the family of 3D barycentric coordinates for convex polyhedra with triangular faces. This family includes 3D Wachspress, mean value, and discrete harmonic coordinates. The whole family has a simple analytic expression based on local distances and angles and can be extended to higher dimensions. The applicant is required a good knowledge of math and geometry. The work will be based on the paper [A General Geometric Construction of Coordinates in a Convex Simplicial Polytope](https://www.sciencedirect.com/science/article/abs/pii/S0167839606001129) by Tao Ju, Peter Liepa, and Joe Warren, which provides all necessary implementation details. This work extends the current CGAL package "2D Generalized Barycentric Coordinates". The 3D coordinates can then be used in real-life applications such as surface deformation and boundary value interpolation.

**Required Skills:** C++14, generic programming, calculus

**Contact:** dmitry.anisimov@geometryfactory.com

### Enhancing basic viewers in CGAL

**Mentor**: Guillaume Damiand, Monique Teillaud

**Project description:**
CGAL provides several basic viewers, i.e., global functions allowing to visualize some CGAL data structures in 3D. These small viewers are very useful in order to visualize the result of an algorithm, and can help to debug code. 

The goal of this project is to improve the current mechanism in order to allow users:
1. to visualize the color attribute, if any, of a geometric object (vertex, edge, facet), and choose the appearance (e.g., solid or wireframe) of each object independently; 
2. to use a 3D viewer interactively, i.e., to add points, segments and facets directly in the viewer;
3. to mix different viewers in a same application; for example to vizualize simultaneously a point clound and a surface mesh;
4. to use a viewer based on other technology than Qt and QGlViewer; we can for example use SDL or Ogre.

**Required Skills:** C++, generic programming

**Contact:** guillaume.damiand@liris.cnrs.fr
              monique.teillaud@inria.fr

## Previous Year Project Ideas Pages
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
