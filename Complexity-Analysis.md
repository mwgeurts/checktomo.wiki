To compare code complexity between the original and new dose calculation, the cumulative McCabe cyclomatic complexity <sup>[2,3](References)</sup> was computed for all dose calculation-related subroutines. This complexity metric defines the number of linearly independent paths through the code.

The following table compares the McCabe cyclomatic complexity for each function contributing to dose calculation. The original `dose_from_sin` function had a complexity of 71; however, several of the paths were related to MVCT or 4D calculations and were removed to be more consistent with the comparison. The `electron_density` function is not present in the new code, as it was replaced with an `interp1` call prior to ray tracing. The cumulative cyclomatic complexity for the modified `CheckTomoDose` code was 48 paths, or a reduction of 31%. Of this, 6 paths are due to the addition of the parallel processing feature.

***
Table 6. McCabe cyclomatic complexity comparison

| Function | Original Code | Modified Code |
|----------|---------------|---------------|
| `dose_from_projection` | 4 | 3 |
| `dose_from_sin` | 35 | 24 |
| `electron_density` | 2 | 0 |
| `radpath` | 4 | 4 |
| `readTomodata` | 16 | 8 |
| `segmentprojection` | 3 | 3 |
| `segmentsubproj` | 2 | 2 |
| `split_projection` | 4 | 4 |
| **Total Complexity** | **70** | **48** |