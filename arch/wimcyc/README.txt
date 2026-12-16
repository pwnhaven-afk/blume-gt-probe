WIM cyclic directory chain test set (7-Zip 16.02-26.03 CDatabase::ParseDirItem recursion; fixed 26.04 _useMap)
- wim_valid.zip: 7zz-generated valid WIM (1 file somefile.txt)
- wimcyc_nc120.zip: minimal WIM v1.13, DirSize=120, one dir record at 8 (SubdirOffset=0) -> local 7zz rc=0 (0 files)
- wimcyc_c1m.zip: same but SubdirOffset=8 self-loop, DirSize=1MiB -> ~10k recursion depth -> local rc=2 graceful
- wimcyc_c8m.zip: DirSize=8MiB -> ~80.6k depth -> local 7zz 23.01 SIGSEGV rc=139 (arm64 + x86_64)
- wimcyc_c16m.zip: DirSize=16MiB -> ~161k depth -> local SIGSEGV rc=139
All WIM content served at .zip URL (content-sniffed).
- wimcyc_c4m.zip: self-loop, DirSize=4MiB -> ~40k depth -> local 7zz rc=139? (measured below)
- wimcyc_nc8m.zip: SAME DirSize=8MiB but SubdirOffset=0 (no cycle) -> same-size non-cyclic control
