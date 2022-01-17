<!--TOC-->

# Table of Contents
* [GSoC 2022 Projects](#gsoc-2022-projects)
  * [Project Ideas Template Title](#project-ideas-template-title)
* [Information Candidates Should Supply](#information-candidates-should-supply)
* [Previous Year Project Ideas Pages](#previous-year-project-ideas-pages)

<!--TOC-->

The CGAL Project is applying to be a mentoring organization of the [Google Summer of Code](https://summerofcode.withgoogle.com) 2022.
On this page we present some project ideas as well the [information](#information-candidates-should-supply) applicants have to provide us.
**GSoC applicants are welcome to propose other ideas and check if a mentor is interested in supervising it**. For new project
proposals, contact us at [gsoc-cgal@inria.fr](mailto:gsoc-cgal@inria.fr).

## GSoC 2022 Projects

### Project Ideas Template Title
**Mentor**: Mentor Name

**Project description:**
Project description with link to publications if needed

**Required Skills:** List of keywords (C++11, C++14, Triangulation, Arrangement, OpenGL, ...)

**Contact:** Put here the email address which should be used by applicants

**Duration:** 175h/350h

### AABB tree: Improving performances

**Mentor:** Pierre Alliez

**Project description:** CGAL provides a pliant AABB tree component for efficient computation of intersections and distances in 3D. The goal of this project is to accelerate the computations along two lines of ideas: (1) rasterizing queries and primitives, and (2) prediction using machine learning. For (1) the idea is to cover each query with an AABB tree, so as to perform only bbox-bbox intersections when descending the two trees (for query and input primitives). The input primitives can also been discretized further than their leaf boxes, so that costly intersections computations (query against primitives) are postponed as later as possible, and avoided if possible. For (2) the idea is to identify the optimal meta-parameters of the AABB tree (N-tree vs binary tree, precision of the above rasterization, order of tree traversal, etc.) and learn to predict the optimal parameters, on training data generated using procedural approaches. 

Publications: 
* A surface-to-surface contact search method enhanced by deep learning. Computational Mechanics 2020. 65(2):1-23.

**Required Skills:** Computational Geometry, Geometry Processing, C++14

**Contact:** pierre.alliez@inria.fr

**Duration:** 350h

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
