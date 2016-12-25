# Todo

## Importer
- [x] direct vertex buffer update (Unity 5.5 or higher)
- [x] recalculatre normals
- [x] recalculatre bounds
- [x] Mesh split
- [x] support USD instance
- [x] support USD variant
- [x] support USD payload
- [x] mesh tangent
- [x] pre-compute normals & tangents
- [ ] import referencing assets (images as textures, fbx as prefabs)
- convert instead of direct USD file stream (just like built-in FBX importer do)
 - [ ] convert Xform animation to animation asset
 - [ ] convert vertex cache to custom container
- [x] support bone + weight for Mesh (with custom attributes)
  - [ ] adapt to built-in attributes when USD support it
- [ ] support material (when USD support material schema)
- [ ] support subdivision (with OpenSubdiv)
- [ ] support point instancer
- [ ] support shape schema (Cube, Sphere, Cone, etc)

## Exporter
- [x] mesh tangent
- [ ] instancing mesh data
- [ ] float -> half option for Mesh normals & UVs
- [x] mesh bone + weight (with custom attributes)
  - [ ] adapt to built-in attributes when USD support it
- [ ] material (when USD support material schema)
- [ ] light (custom schema?)

## USD
- [x] Alembic plugin for Windows
- [x] SIMDify interpolation (ISPC)
 - [ ] implement in C++ and send PR
- [x] reduce malloc() & free()
- [x] caching
- [ ] remove dependency for Python