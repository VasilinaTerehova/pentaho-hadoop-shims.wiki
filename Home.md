Refactoring of modules has been not made. Only restructuring from source folders to source artifacts and deleting not actual sources. 
\\
For the current time 2 sobfolders are included according to version of used services. Hbase-shim-1.0 – used for hbase 1.0 version, hbase-shim-1.1 – used for hbase starting with 1.1. 
Actually this separation for now is needed only for hitachi shim. (plan to ask David, whether convert it or no and how we build it).
Pig-shim-1.0, Pig-shim-1.1 – for pig before version 1.1 and starting with 1.1. That changes are only in call to one method 
So for now difference is actual  for pig-shim, and for one method – which can come to no condition what source artifact should be included.
For now every source artifact packs source artifact jar with sources, and test source artifact with test sources. If shim needs it, the source artifact is unpacked to target/src folder and come to compile path.

![](https://drive.google.com/open?id=0B_MTzB0cWFxAYmV1bFExSS1rOUE)