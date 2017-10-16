A copy of the original CheckTomo application, version 3.23, was obtained from a colleague under the GNU GPL v3 license. The application consisted of a primary executable, CheckTomo, accompanied by several support files listed in Table 1. The CheckTomo function contained a total of 136 functions, most of which supported the graphical user interface. From these functions, the following were identified as directly contributing to dose computation: 

* `calculate_dose`
* `dose_from_projection`
* `dose_from_sin`
* `electron_density`
* `radpath`
* `readTomodata`
* `segmentprojection`
* `segmentsubproj`
* `split_projection`

These functions were extracted to a new repository. The function dose_from_sin was chosen to be the primary function, and renamed to CheckTomoDose. The function calculate_dose largely just initializes variables and was merged into CheckTomoDose. The function electron_density converted the CT Hounsfield units to electron density using an empirical formula 6; it was removed as it was decided that the plan Image Value to Density Table (IVDT) would be applied instead. Although this reduces the independence of the algorithm, for the purposes of its intended use in other tools (such as Exit Detector analysis) the advantage of making it more closely agree with the planned dose was considered to outweigh the risk.

Next, the remaining functions were moved into a private folder. Various input and return arguments were then added to each function to remove the use of global variables. The functions split_projection and segmentsubproj were nested into segmentprojection, as they dynamically updated variables from segmentprojection and were found not to benefit from passing the additional values through input arguments. The original tool also contained several extra features, such as 4D calculation and MVCT calculation, which were removed.

The function readTomodata loads the TPR, output factor, and profile data for each commissioned field width from a formatted text file. As discussed in Thomas et al. 1, the TPR data for the 2.5 cm and 5.0 cm field widths was computed by converting measured depth dose profiles 7, while for the 1.0 cm field width the TPR was measured directly. Lateral and longitudinal beam profiles were generated from measurement in water. Thomas et al. 1 demonstrated that even though the TomoTherapy beam is un-flattened, a dose calculation algorithm assuming symmetric fields 8 is still accurate. In order to keep the modified tool compatible with future improvements to this data, the format was left unchanged and the three beam model files were transferred to the new repository.

Finally, comments were added to the source code and some lines were re-factored to simplify the code, including removing for loops during variable definition, leveraging new internal MATLAB functions (such as `repmat`), and adding garbage collection. Where possible, variable names were left unchanged to ease interpretation by those familiar with the original tool.

Following the above modifications, the modified code was tested using input variables from the original tool and found to produce the equivalent output. The code was then committed to a [software configuration management tool](https://git-scm.com) and prepared for modification to accommodate new data structures, discussed in the following section. The new list of source files is provided in Table 2. Consistent with GPL, the code was published to GitHub under the same license. 

***

Table 1. Original application files. The first 12 characters from the SHA-1 checksum are also included.

| File | Checksum | Description |
|------|----------|-------------|
| CheckIni.txt | 13bf32c0593b | Configuration file for CheckTomo, contains default graphic interface parameters and treatment system name and latency parameters |
| CheckTomo.fig | e573cc261014 | MATLAB figure for CheckTomo graphic interface |
| CheckTomo.m | 7ad5b766516b | MATLAB code for CheckTomo function. Can be executed without any input arguments. |
| CheckTomo Work Instruction.pdf | 3a29cd5f644c | PDF instruction manual for the tool |
| GNU GENERAL PUBLIC LICENSE v3.doc | 5719021132d8 | GNU GPL v3 license legal text |
| IniTxt.txt | 5fe47e53d48e | Copyright and version information |
| LA4data10.txt | e1d174ddc83e | 1 cm field width TPR, output factors, and beam profiles |
| LA4data25.txt | e58b4690b534 | 2.5 cm field width TPR, output factors, and beam profiles |
| LA4data50.txt | ddb7664f42dc | 5 cm field width TPR, output factors, and beam profiles |
| Tomodicom-dict.txt | 46c2f2d2f233 | MATLAB DICOM Data Dictionary containing TomoTherapy private tags |
| logfile.csv | 7afa633b6b8a | CSV file for the tool to log dose comparison results |
| readme.doc | 4b5657a157af | Installation instructions and a description of how to extract the latency information from a machine archive |
| readme.txt | eacb5aeb342b | MATLAB Compiler deployment instructions |
| transferlog.csv | cdfeaf7da0e1 | CSV file for the tool to log transfer statistics |


***

Table 2. Modified application files. The most recent version can be downloaded from https://github.com/mwgeurts/thomas_tomocalc 

| File | Description |
|------|-------------|
| CheckTomoDose.m | Primary application function CheckTomoDose, must be called with image and plan input arguments (see README) |
| LICENSE | GNU GPL v3 license legal text |
| README.md | Instructions for use |
| private/dose_from_projection.m | Private function for CheckTomoDose, is called for each sinogram projection and returns a dose volume |
| private/LA4data10.txt | 1 cm beam model file, in same format as original tool |
| private/LA4data25.txt | 2.5 cm beam model file, in same format as original tool |
| private/LA4data50.txt | 5 cm beam model file, in same format as original tool |
| private/radpath.m | Private function for CheckTomoDose, computes the radiation path length from a given gantry angle for each dose voxel |
| private/readTomodata.m | Private function for CheckTomoDose, loads the beam model file for a given plan field width and returns model parameters |
| private/segmentprojection.m | Private function for CheckTomoDose, converts a single projection of binary leaf open times into segments of open fields |
| private/split_projection.m | Private function for CheckTomoDose, separates a single leaf open time into an array of leaf open times for a specified number of sub-projections |
