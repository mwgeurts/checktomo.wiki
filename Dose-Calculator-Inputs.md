In order to make the `CheckTomoDose` dose calculation function compatible with existing tools, the function must be capable of loading image and plan information from MATLAB variables passed to the function. Similarly, `CheckTomoDose` must return the calculated dose volume in a format expected by the parent function with no user interaction. Finally, all optional calculation settings must be set through the input variables.

Since all existing UW tools use a standard plan and image format, the `CheckTomoDose` function was modified to accept that format as its first two input arguments. The `image` variable, is defined as a MATLAB structure with minimum required structure fields listed in Table 1. The `plan` variable is also a MATLAB structure with fields listed in Table 2. The `image` structure is stored persistently, such that after the first execution of `CheckTomoDose`, the function may be called with only the plan input argument:

```matlab
doseA = CheckTomoDose(image, planA);
doseB = CheckTomoDose(planB);
```

Upon successful completion, the `CheckTomoDose` function will return a dose structure, containing the fields `dose.data`, `dose.start`, `dose.width`, and `dose.dimensions`, using the same format as the image input structure. The size of `data`, and the `start`, `width`, and `dimensions` fields will all be identical to the provided CT image. Although such resampling not required, this makes this tool function equivalently to [other dose calculation engines](https://github.com/mwgeurts/tomo_extract), and the TomoTherapy TPS, which always computes dose across the entire image. This can be a problem, since the results in the original report are based on a 15 × 15 × 15 dose grid and default voxel size of 12 mm. While this may be sufficient for some plans (such as prostate plans), large pelvic or Cranio-Spinal Irradiation (CSI) plans are too large. 

Furthermore, the algorithm computes dose using matrix multiplication with large matrices. For example, the effective radiological path length matrix has dimensions of the number of dose voxels by the number of sub-projections. Even if only one sub-projection per projection (51 total points), for a 256 × 256 × 200 voxel CT, this one matrix would contain 6.7 × 10<sup>8</sup> points, or 5.0 GiB of memory at double precision. 

The third input argument may optionally include a MATLAB parallel pool object. See the following section for more information on this value. To not use parallel execution, the third input argument can be an empty matrix. It was decided to make this an input argument, rather than to create a parallel pool each time, to allow the parent to use the same parallel pool when executing multiple calculations (there is considerable overhead in creating and destroying parallel pools).


