# Primitives
Box
* x, y, z, center ✅

Wedge
* x, y, z, ltx = x
* x, y, z, xmin = 0, xmax= x, zmin = 0, zmax = z

Cylinder
* radius, height ✅
* radius, height, angle = 2*PI

Cone
* radius1, radius2, height, angle = 2*PI

Sphere
* radius ✅
* radius, angle = 2*PI
* radius, angle = 2*PI, latitude1, latitude2

Torus
* radius1, radius2 ✅
* radius1, radius2, angle = 2*PI
* radius1, radius2, angle = 2*PI, latitude1, latitude2

Polyhedron
* points, faces

# Sweeps
Prism
* profile, axis(name), height ✅
* profile, vector

Revolution
* profile, axis(name), angle = 2*PI
* profile, axis, angle = 2*PI

Helix
* profile, axis(name), pitch, height ✅
* profile, vector, pitch

Pipe
* profile, path

# Operations
union ✅

intersection ✅

difference ✅

# Transformations
Rotation
* axis(name), angle✅
* axis, angle
* quaternion

Translation
* x, y, z ✅

Scale
* factor ✅
* x, y, z

Mirror
* origin=[0,0,0], normal=[1,0,0]

# Import
STL
* contents

Step
* contents