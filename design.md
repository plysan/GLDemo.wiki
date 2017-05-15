#### ClassicalMechanics: represent Newton's laws
* void ClassicalMechanics.iterate(obj...): how list of object interact with each other in one time step
#### Object: object that is rigid, or tightly related (e.g, intermolecular force), they don't do expensive collision calculations
* vec center
* vec shape_pos...
* vec uv,normal,element_index: untransfered info OpenGL needs
* float mass
* vec velocity
* vec5 rotate_vec: [vec3 rotate_arc, float rotate_theta, float rotate_speed]
* Object objects...
* void genVertex(int list_map, pos..., [uv..., normal..., element_index..., etc]): generate content for opengl