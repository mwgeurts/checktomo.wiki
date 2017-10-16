Because this tool uses a larger dose volume than the original application, a feature was added to `CheckTomoDose` to allow parent applications to start and/or connect to a MATLAB parallel pool and pass the pool reference as an input argument. Following ray tracing, if a parallel pool is present, the function will attempt to execute the dose calculation loop using MATLAB’s `parfor` function, which distributes the iterations among each available worker in the pool. The code was adjusted to remove all loop dependence.

```matlab
pool = parpool(2);
dose = CheckTomoDose(image, plan, pool);
```

It was decided to make this an input argument, rather than to create a parallel pool each time, to allow the parent to use the same parallel pool when executing multiple calculations (there is considerable overhead in creating and destroying parallel pools).

To evaluate the benefits of parallel computation, a subset of the archive plans (N = 5) was executed with no parallelization, two, three, and four parallel workers. The amount of data transferred between workers was also recorded, to determine if transfer bottlenecks could limit future scalability.

The following figure illustrates the change in computation time with parallelization for five sample cases, each of a different plan type (pelvis, head & neck, abdomen, brain, and lung SBRT) and with a number of projections ranging from 978 to 1378. The mean difference, Gamma pass rate, and mean Gamma indices were compared for each run and confirmed to be equal. As demonstrated on the left, each plan decreased in computation time as more parallel workers were used. Next, the observed speedup (non-parallel time over parallel time) was computed for each plan, plotted on the right. For each plan, Amdahl’s law of parallel computing <sup>[19](References)</sup> was fit to the observed speedup using an unweighted non-linear least squares estimator <sup>[20,21](References)</sup>.

![](https://github.com/mwgeurts/checktomo/blob/master/wiki/Figure1.png)

Convergence was achieved in all cases in up to five iterations, while the residual error ranged from 0.025 to 0.045. The estimated percentage of parallel code for each plan (with standard error s and statistical significance) was 51.2% (s=1.3%, p<0.001), 64.6% (s=0.8%, p<0.001), 69.1% (s=1.1%, p<0.001), 80.8% (s=0.8%, p<0.001), and 91.1% (s=0.3%, p<0.001).

The computation time was also tested for dependence on the number of plan projections using the archive evaluation results. As illustrated in the figure above, the relationship can be modelled according to a quadratic O(N^2 ) complexity. Using an iterative re-weighted least squares (IWLS) regression <sup>[22](References)</sup>, a second degree polynomial was fit to the data (y = 24.5 – 0.12 x + 0.00019 x^2, N=1011, p<0.001, adj. R^2=99.9%). 
 
To validate this model, the MATLAB Profiler was run during an execution of a test plan with 126 projections. As expected, most of the calculation time 72 seconds) was spent in the `dose_from_projection` function. Of this time, 53 seconds (74%) were spent performing 4452 calls of `interp2` (39 seconds), 1484 calls of `interp3` (14 seconds), and 1484 calls of `interp1` (< 1 second). Therefore, a model validation function was developed to approximate this workload. The function executed a parallel loop of 35 `interp2` calls and 12 `interp3` calls per projection, using randomly generated arrays and nearest neighbor interpolation across four pool workers. This validation model was timed for a number of projections ranging from 1000 to 4000, and is plotted alongside the measured data above. The maximum residual between this and the fitted model was 19%, while the Root Mean Square (RMS) residual error was 3.4%.

![](https://github.com/mwgeurts/checktomo/blob/master/wiki/Figure2.png)

The following table compares the calculation time for prostate and head & neck patients to those published by Thomas et al. <sup>[1](References)</sup> using the original code. Using Yuen’s t-test (α=0.2), the mean calculation times were statistically different for both prostate (μ=48 vs. 83 seconds, p<0.001, N = 135, 95% CI [-41 -28] sec) and head & neck (μ = 179 vs. 220 seconds, p<0.001, N = 341, 95% CI [-57 -24] sec). Clearly, the use of parallelization, more modern hardware, and reduced code complexity has made up for the increased number of calculation points. 
 
|   | Thomas et al. <sup>[1](References)</sup> |  | Modified Code |  |
|---|------------------------------------------|--|---------------|--|
| Plan Type | Prostate | H&N | Prostate | H&N |
| Calculation Time (sec) | 83 | 220 | 48 [41 55] | 179 [163 196] |
| Calculation Points | 3.4 x 103 | 3.4 x 103 | 1.9 [1.7 2.2] x 105 | 1.9 [1.7 2.0] x 105 |
| Axial Voxel Size (mm) | 15 | 15 | 7.8 | 7.8  |
| IEC Y Voxel Size (mm) | 15 | 15 | 2.5 | 2.5  |
| Parallel Threads | 1 | 1 | 4 | 4 |
| Processor Speed (GHz) | 2.60 | 2.60 | 3.40 | 3.40 |