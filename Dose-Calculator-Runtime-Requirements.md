In order to make the `CheckTomoDose` dose calculation function compatible with existing tools, the function must be capable of loading image and plan information from MATLAB variables passed to the function. Similarly, `CheckTomoDose` must return the calculated dose volume in a format expected by the parent function with no user interaction. Finally, all optional calculation settings must be set through the input variables.

Since all existing UW tools use a standard plan and image format, the `CheckTomoDose` function was modified to accept that format as its first two input arguments. The `image` variable, is defined as a MATLAB structure with minimum required structure fields listed in Table 3. The `plan` variable is also a MATLAB structure with fields listed in Table 4. The `image` structure is stored persistently, such that after the first execution of `CheckTomoDose`, the function may be called with only the plan input argument:

```matlab
doseA = CheckTomoDose(image, planA);
doseB = CheckTomoDose(planB);
```


Upon successful completion, the `CheckTomoDose` function will return a dose structure, containing the fields `dose.data`, `dose.start`, `dose.width`, and `dose.dimensions`, using the same format as the image input structure. The size of `data`, and the `start`, `width`, and `dimensions` fields will all be identical to the provided CT image. Although such resampling not required, this makes this tool function equivalently to [other dose calculation engines](https://github.com/mwgeurts/tomo_extract), and the TomoTherapy TPS, which always computes dose across the entire image. This can be a problem, since the results in the original report are based on a 15 × 15 × 15 dose grid and default voxel size of 12 mm. While this may be sufficient for some plans (such as prostate plans), large pelvic or Cranio-Spinal Irradiation (CSI) plans are too large. 

Furthermore, the algorithm computes dose using matrix multiplication with large matrices. For example, the effective radiological path length matrix has dimensions of the number of dose voxels by the number of sub-projections. Even if only one sub-projection per projection (51 total points), for a 256 × 256 × 200 voxel CT, this one matrix would contain 6.7 × 10<sup>8</sup> points, or 5.0 GiB of memory at double precision. 

Since users are generally only interested in comparing the dose inside the patient, or in the high dose region, the memory requirements can be significantly reduced by reducing the dose volume. To keep this process automated, a feature was added to the `CheckTomoDose` function allowing users to pass a logical mask array (of the same size as the image), where ones indicate where dose should be calculated and zeros do not. The function then defines the dose volume to be the minimum rectangular cuboid that encompasses all ones in the mask. It should be noted that the `sub2ind` function used in `radpath` requires the size of the matrix to be identical in the IEC X and Z dimensions. This algorithm maintains that requirement, therefore, by defining the smallest square in these dimensions.

To further reduce the dose volume size, a `downsample` factor was added to set the dose calculation voxel size in the IEC X and Z dimensions to be a scalar multiple of the image voxel sizes. A default value of 4 was used, equivalent to a <i>Coarse</i> dose calculation setting in the TomoTherapy TPS. Also similar to the TomoTherapy TPS, this factor was only applied in the axial dimensions. Although any scalar value can technically be used for `downsample`, using integers keeps the up-sampling process straightforward (nearest neighbor is used).

In addition, the `dose_from_sin` code was modified to cast all large ray tracing and dose calculation arrays as single precision. During the patient archive evaluation (discussed later), memory allocation was monitored to make sure that for all plans, the total MATLAB application memory would stay less than 3 GiB on a single thread and less than 7 GiB across four parallel threads.

***

Table 3. Image input argument required structure fields.

| Field name | Format | Description |
|------------|--------|-------------|
| `image.data` | 3D matrix | A matrix of CT image numbers, where each value is the Hounsfield Units plus 1024. The value range should correspond to the IVDT field. The first dimension should correspond to the IEC X, the second to IEC Z, and the third to IEC Y 9 |
| `image.dimensions` | 3 element vector | Integer number of elements in each dimension of `image.data`, equivalent to `size(image.data)` |
| `image.start` | 3 element vector | The position, in centimeters, of the center of the voxel furthest in the IEC -X, -Z, and -Y direction (i.e. lower left) in `image.data`, relative to the frame of reference center. Note that isocenter does not need to be at the frame of reference center (it is defined in the plan structure, discussed below) |
| `image.width` | 3 element vector | The size, in centimeters, of one voxel in each dimension along IEC X, Z, and Y, respectively. Note that this assumes all voxels have equal size. |
| `image.ivdt` | n by 2 matrix | A 2D array of image values, `image.ivdt(:,1)`, and the corresponding electron density, `image.ivdt(:,2)` in g/cm<sup>3</sup>. The function will linearly interpolate values to determine the density of each voxel. |

***

Table 4. Plan input argument required structure fields.

| Field name | Format | Description |
|------------|--------|-------------|
| `plan.fractions` | scalar | Number of fractions in the plan. The tool computes the dose per fraction, then multiplies by this value to return the dose for the entire treatment. |
| `plan.planType` | string | Optional value, but if included and the value is not equal to `Helical`, the function will error, since only helical plans can be computed by this function. |
| `plan.registration` | 6 element vector | Optional value of registration adjustments in centimeters or radians, following IEC convention: [pitch yaw roll X Y Z]. The position and roll values will be applied to the isocenter and gantry start angle, respectively. Pitch and yaw are not used. |
| `plan.events` | n x 3 cell array | Three element cell array of plan events, consisting of the projection number, `plan.events{i,1}`, event type string, `plan.events{i,2}`, and value `plan.events{i,3}`. This function only uses the following event types: `isoX`, `isoY`, `isoZ`, and `gantry_angle`. The projection numbers are not used by this function, so can be empty. The isocenter positions are in centimeters and correspond to the position of isocenter, relative to the same frame of reference center as the image, of the start of the first projection. Here, `isoY` refers to the IEC Z direction, and The gantry angle is the gantry angle of the first projection. Note that this can include unused (zero) projections at the start of the sinogram.  |
| `plan.startTrim` | scalar or vector | The index (starting at 1) of the first active sinogram projection in the plan. If a vector, only the first value is used. |
| `plan.scale` | scalar | The plan scale, or number of seconds per projection. |
| `plan.frontField` | scalar | The effective front jaw position, in centimeters, at isocenter. The total field with is the absolute sum of frontField and backField. |
| `plan.backField` | scalar | The effective back jaw position, in centimeters, at isocenter. The total field with is the absolute sum of frontField and backField. |
| `plan.sinogram` | 64 by n matrix | Array of normalized planned fluence at each leaf and projection. The sinogram may be trimmed such that leading and trailing closed projections are not included, in which case startTrim should be greater than 1. |
| `plan.pitch` | scalar | Plan pitch (unit-less), defined as the distance of couch travel divided by the field width (or absolute sum of `frontField` and `backField`) |

The third input argument may optionally include a MATLAB parallel pool object. See the following section for more information on this value. To not use parallel execution, the third input argument can be an empty matrix. It was decided to make this an input argument, rather than to create a parallel pool each time, to allow the parent to use the same parallel pool when executing multiple calculations (there is considerable overhead in creating and destroying parallel pools).

All remaining optional input arguments are name/value pairs, where the even argument is a string name and the corresponding odd argument is the value. Each available setting, default value, and the value format is listed in Table 5. If not provided, the default values will be used.

***

Table 5. Optional input argument name/values.

| Name | Default | Value |
|------|---------|-------|
| downsample | 4 | Scalar indicating the axial down-sampling factor. The dose resolution in the IEC X and Z dimensions will equal the image voxel width multiplied by this factor. The resolution in the IEC Y direction is always equal to the image (similar to the TomoTherapy TPS). |
| reference_doserate | 8.5 | Scalar specifying the treatment system reference dose rate, in Gy per minute, at 1.5 cm depth along the beam central axis, 85 cm Source to Surface Distance (SSD) |
| outside_body | 0 | Logical indicating whether to display dose calculated outside the body (1) or to truncate it to zero (0) |
| density_threshold | 0.01 | Scalar specifying the density (in g/cm<sup>3</sup>) that the algorithm will use to determine the patient surface |
| num_of_subprojections | 1 | Odd integers between 1 and 11 indicating how many points across each projection to compute dose. If left to 1, then the dose is computed from only the center of each projection.  |
| mask | empty matrix | If not empty, a 3D logical array of the same size as the CT image. The algorithm will define the dose volume to encompass this region. |
