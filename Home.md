# Background

YODA's analysis objects are typically stored in ASCII and read
from disk using a YAML parser.

For applications that need to parse a lot of files, in particular in the
presence of many hundreds of multiweight copies of histograms the ASCII
based format quickly becomes disadvantageous.

yodf5 stores the the same information as the ascii file by deconstructing the
AnalysisObject into their basic elements such a sumwx. The sumwx of all bins
of all objects of all multiweight variations is stored as a matrix,
with the columns corresponding to the weight variations and the rows
to individual bins.

Reassembling YODA histograms is made possible through simple lookup tables.

## Compilation of the reader

`g++ -g  -O3 -flto -march=native -mtune=native -ftree-vectorize  -DNDEBUG  -std=c++17  readH5YODA.cxx -o readH5YODA -I/home/hschulz/scidac/HighFive/include -I/usr/include/eigen3 -I/home/hschulz/src/Rivet3/YODA-1.8.1/local/include -lhdf5 -L/home/hschulz/src/Rivet3/YODA-1.8.1/local/lib -lYODA`