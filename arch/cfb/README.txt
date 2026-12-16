CFB v4 cyclic directory test set (7-Zip 16.02 ComHandler CDatabase::AddNode recursion)
- cfb_c_1000.zip: cyclic (item1.LeftDid=1), N=1000 dir sectors (32k items) -> local 7zz 23.01 rc=2 graceful
- cfb_nocycle_1000.zip: same but item1.LeftDid=END -> local 7zz rc=0, lists "a"
- cfb_c_5000.zip: cyclic N=5000 (160k items) -> local 7zz 23.01 arm64 + x86_64 SIGSEGV rc=139
- cfb_nocycle_5000.zip: same-size non-cyclic control -> local 7zz rc=0, lists "a"
- cfb_c_4000.zip: cyclic N=4000 (128k items) -> local 7zz rc=2 graceful (below x86_64/arm64 stack-overflow threshold)
