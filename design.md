#### ClassicalMechanics: represent Newton's laws
* void ClassicalMechanics.iterate(obj...): how list of object interact with each other in one time step
#### Object: object that is rigid, or tightly related (e.g, intermolecular force), they don't do expensive collision calculations
* vec position
* vec shape_pos...
* float mass
* vec velocity
* vec5 rotate_vec: [vec3 rotate_arc, float rotate_theta, float rotate_speed]
#### Geometry: represent any geometry you imagine, also stores opengl related info
* Object list...: ordered list
* void genVertexArray(int list_map, pos..., [uv..., normal..., element_index..., etc]): generate content for one drawcall
