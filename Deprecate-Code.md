Although we try hard to stay backward compatible, sometimes changes are necessary. We do not just remove code, but we declare it as deprecated so that developers still using such a functionality get a warning at compilation which pushes them to change their code.   Ideally, deprecated code gets removed in later releases.

On this page we explain what you have to do when you want to deprecate some functionality. Note that the deprecation must go though the submission of a _Small Feature_.

### Deprecate a Complete Header File

Sometimes a complete header gets deprecated, for example when we realize too late that it does not respect our naming conventions, or because it changed a directory, or because it is part of a CGAL package we retire.  The following boiler plate code is self explaining.

```
#define CGAL_DEPRECATED_HEADER "<CGAL/AABB_polyhedral_oracle.h>"
#define CGAL_DEPRECATED_MESSAGE_DETAILS \
  "The 3D Mesh Generation package (see https://doc.cgal.org/latest/Mesh_3/) should be used instead."
#include <CGAL/Installation/internal/deprecation_warning.h>
```

### Deprecate a Single Function

Deprecated code is protected with a macro, as we have one testsuite where we disable all deprecated code to see if we accidentally use it internally. 
The doxygen comment uses the command `\deprecated`, tells in which release that happened, and gives alternatives.
The function itself is prefixed with the macro `CGAL_DEPRECATED`  as not all compilers can deal with `[[deprecated]]`

```
#ifndef CGAL_NO_DEPRECATED_CODE

/*!
  \ingroup PkgSurfaceMeshIOFuncDeprecated
  \deprecated This function is deprecated since \cgal 5.3, `CGAL::IO::read_polygon_mesh()` should be used instead.
*/
template <typename K>
CGAL_DEPRECATED bool read_mesh(Surface_mesh<K>& sm, const std::string& filename);
#endif // CGAL_NO_DEPRECATED_CODE
```
Besides `CGAL_DEPRECATED` there is another macro to issue a message during compilation.

```
template <class PolygonMesh>
CGAL_DEPRECATED_MSG("you are using the deprecated API of CatmullClark_subdivision(), please update your code")
void CatmullClark_subdivision(PolygonMesh& pmesh, int step);
```

### Testing Deprecated Code

Deprecated code must still be tested.  To avoid the deprecation warning in the testsuite the test file must include a specific header file. 

```
#include <CGAL/Installation/internal/disable_deprecation_warnings_and_errors.h>
```