# Todo

## Importer
- [x] vertex buffer 直接更新 (Unity 5.5 or higher)
- [ ] Mesh の split
- [ ] reference 対応
- [ ] variant 対応
- [ ] OpenSubdiv

## Exporter
- [ ] Stage にstartFrame とendFrame
- [ ] half option for normal & UV
- [ ] Mesh の reference 化

## USD
- [x] Alembic plugin 動くようにする
 - [ ] PR 送る
- [x] interpolation の SIMD 化 (ispc)
 - [ ] C++ 化 & PR 送る
- [ ] malloc(), memcpy() 多すぎ問題対処
- [ ] Python 依存除去
- [ ] TBB 依存対処
 - fake TBB を用意するのがたぶん今取れる現実的な対策
- Platform Support
 - [ ] PS4
 - [ ] Android
 - [ ] Mac