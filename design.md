#### ClassicalMechanics: represent Newton's laws
* void ClassicalMechanics.iterate(obj...): how list of object interact with each other in one time step
#### Object: object that is rigid, or tightly related (e.g, intermolecular force), for physics
* vec center
* float mass
* vec velocity
* vec5 rotate_vec: [vec3 rotate_arc, float rotate_theta, float rotate_speed]
#### Geometry：info for OpenGL (only rendering)
* {int,(pos,length)} object_pos_map: indices in shape that represent Objects in objects
* vec shape...: define the shape
* Object objects: objects related with this geometry for physics calculation
* vec uv,normal,element_index,etc
* Geometry geometries: geometry that's part of this geometry
* void genVertex(pos,[uv,normal,ele_idx])
