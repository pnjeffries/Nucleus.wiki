Within Nucleus, the geometry library can be divided into two basic types; geometric primitives and VertexGeometry.

# Geometric Primitives

These are basic 'building block' geometry types which are used to define more complex types.  Examples are:

* Vector
* Angle
* Circle
* Plane

# VertexGeometry

Vertex Geometry types describe more complex shapes, however they are all defined in exactly the same way - via a collection of vertices.  How these vertices are interpreted to derive the full shape depends on the type of shape.  The currently supported geometry types are:

### Points:
* Point - A point object defined by a single vertex
* Cloud - A point cloud consisting of a collection of vertices with no connecting geometry.
* Label - A point with attached text

### Curves:
* Line - A straight line between two vertices.
* PolyLine - A contiguous set of straight line segments between two or more vertices.  May be open or closed, in the latter case of which an additional line segment will join the last vertex back to the start.
* Arc - An arc of constant radius, defined by a start vertex, end vertex and a third vertex somewhere on the arc.  May be closed, in which case the arc describes a full circle.
* PolyCurve - A curve comprised of a collection of contiguous sub-curves, which may be of any curve type (including other PolyCurves).

### Surfaces:
* PlanarRegion - A surface defined as the area enclosed by a closed planar curve.  May optionally have interior voids defined by other closed curves.
* Mesh - A 3D surface defined by a set of triangular or quadrangular faces between vertices.
* PathSurface - A planar surface defined by a spine curve and a left and right offset distance to the surface edges.  May form part of a network of PathSurfaces.

### Solids:
* Extrusion - A solid defined by a PlanarRegion extruded along a vector.