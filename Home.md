# Todo

## Importer
- [x] direct vertex buffer update (Unity 5.5 or higher)
- [x] recalculatre normals
- [x] recalculatre bounds
- [x] Mesh split
- [ ] support USD instance
- [ ] support USD variant
- [ ] support USD payload
- [ ] convert to prefab with intermediate data format (just like FBX importer do)
- [ ] import referencing assets
 - [ ] images as textures
 - [ ] fbx as prefabs
- [ ] support OpenSubdiv

## Exporter
- [ ] shared mesh data by USD instance
- [ ] half option for Mesh normals & UVs
- unity specific schema
 - [ ] collision
 - [ ] light
 - [ ] material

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