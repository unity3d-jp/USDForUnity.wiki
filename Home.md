# Todo

## Importer
- [x] direct vertex buffer update (Unity 5.5 or higher)
- [x] recalculatre normals
- [x] recalculatre bounds
- [x] Mesh split
- [x] support USD instance
- [x] support USD variant
- [x] support USD payload
- [ ] mesh tangent
- [ ] import referencing assets (images as textures, fbx as prefabs)
- convert to prefab (just like FBX importer do)
 - [ ] convert Xform animation to animation asset
 - [ ] convert vertex cache to custom intermediate data format
- [ ] support bone + weight for Mesh (when USD's mesh schema support it)
- [ ] support material (when USD support material schema)
- [ ] support subdivision (with OpenSubdiv)
- [ ] support point instancer
- [ ] support shape schema (Cube, Sphere, Cone, etc)

## Exporter
- [ ] mesh tangent
- [ ] instancing mesh data
- [ ] float -> half option for Mesh normals & UVs
- [ ] mesh bone + weight (when USD's mesh schema support it)
- [ ] material (when USD support material schema)
- [ ] light (custom schema?)

## USD
- [x] Alembic plugin for Windows
- [x] SIMDify interpolation (ISPC)
 - [ ] implement in C++ and send PR
- [x] reduce malloc() & free()
- [x] caching
- [ ] remove dependency for Python
- Platform Support
 - [ ] PS4
 - [ ] Android
 - [ ] Mac