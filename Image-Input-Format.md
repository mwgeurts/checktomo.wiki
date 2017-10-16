The `image` input to `CheckTomoDose` is a MATLAB structure with the following required fields.

| Field name | Format | Description |
|------------|--------|-------------|
| `image.data` | 3D matrix | A matrix of CT image numbers, where each value is the Hounsfield Units plus 1024. The value range should correspond to the IVDT field. The first dimension should correspond to the IEC X, the second to IEC Z, and the third to IEC Y 9 |
| `image.dimensions` | 3 element vector | Integer number of elements in each dimension of `image.data`, equivalent to `size(image.data)` |
| `image.start` | 3 element vector | The position, in centimeters, of the center of the voxel furthest in the IEC -X, -Z, and -Y direction (i.e. lower left) in `image.data`, relative to the frame of reference center. Note that isocenter does not need to be at the frame of reference center (it is defined in the plan structure, discussed below) |
| `image.width` | 3 element vector | The size, in centimeters, of one voxel in each dimension along IEC X, Z, and Y, respectively. Note that this assumes all voxels have equal size. |
| `image.ivdt` | n by 2 matrix | A 2D array of image values, `image.ivdt(:,1)`, and the corresponding electron density, `image.ivdt(:,2)` in g/cm<sup>3</sup>. The function will linearly interpolate values to determine the density of each voxel. |