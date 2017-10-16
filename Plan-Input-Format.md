The `plan` input to `CheckTomoDose` is a MATLAB structure with the following required fields.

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