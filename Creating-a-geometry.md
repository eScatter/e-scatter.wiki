*this page is a work in progress*

The geometry used by the simulator consists of triangles with an inner and outer material.

# Geometry file

Geometries are defined in text files consisting of lines with 9 columns:
````
mat_in mat_out Ax Ay Az Bx By Bz Cx Cy Cz
````

Each line describes a single triangle.
`mat_in` and `mat_out` are integers material indices defining which material is *inside* (in the direction against the normal) and *outside* (in the direction with the normal) of the triangle.
`Ax` through `Cz` are the x, y and z components of the vertices A, B and C of the triangle.
The normal is defined as `n = (B-A)⋅(C-A)`.

# Create a geometry

Run `bin/line-gen > geometry.tri` to generate a sample geometry consisting of lines and spaced. Use the `--help` flag to see what options are available.