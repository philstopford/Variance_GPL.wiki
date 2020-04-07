Variance is a production-proven, high performance 2D variation analysis tool. It runs under .NET Core 3.1 on all supported platforms, with a consistent GUI. A headless executable is also available for automation.

Extensive documentation is available in the repository and available from the help menu when using the releases. 'Standalone' releases bundle all required libraries; other packages will require .NET Core 3.1 to be installed for the tool to launch (macOS is special here - those builds have the required code always integrated).

This has been built with Visual Studio 2019 for all platforms; JetBrains Rider 2019.x can also be used (based on testing).

Internally, there is a sophisticated multi-threaded shape engine that can use internal primitives
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/Sshape.png)

Arbitrary tip definitions are available, allowing for tip vs side investigations : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/layerSettings_biasEtch.png)

Inner (concave) vs outer (convex) roundings are supported : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/T_noEdgeSlide.png)

Proximity effects are available:
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/u_rays_4.PNG)

Keyhole insertion and removal is automatic:
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/rays_4.PNG)

You are not limited to internal primitives, though. GDS and Oasis layouts can be freely used : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/gds.png)
and even contoured:
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/gds_contour.png) with overlap merging ![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/gds_contour_merging.png)
GDS and Oasis paths are also supported: ![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/gds_contour_path.png)

GDS and Oasis files with DOE cells are also supported, such as those from [Quilt](https://github.com/philstopford/Quilt_GPL) or iDRM.
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/gdsDOE_1.png)

Multi-level noise can be applied : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/ler_preview_perlin_lowFreqLayer1_highFreqLayer2.png)

Lens distortion can also be specified : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/lens_k1_1.3_k2_0.png)

The contour for any layer in the tool can be output to GDSII or Oasis : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/layout_export_1.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/layout_export_2.png)

Complex inter-layer Booleans can be used to generate contours for the simulation, with automatic keyhole reconstruction:
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/ilb_testcase_images/016_001.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/ilb_testcase_images/016_002.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/ilb_testcase_images/016_003.png)

For the variation analysis, complex set-ups can be analyzed with Boolean equations : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/geometric_equation.png)

Analysis options include : 

Area : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/areaCalc_1.png)

Minimum area : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/areaCalc_2.png)

Spacing : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/distanceCalc_1.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/distanceCalc_2.png)

Enclosure : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/distanceCalc_enclosure.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/distanceCalc_enclosure_overlap.png)

Chord lengths : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/chordCalc_2.png)

Intersection angle : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/angleCalc_1.png)

Custom variations can be applied on a per-input basis in the layers : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/custom_RNG.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/custom_RNG_applied.png)

Keyholes are automatically ignored for the computations : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/ilb_testcase_images/sim001_002.png)
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/ilb_testcase_images/sim002_002.png)

Reverse calculations are supported to provide appropriate input ranges for a given range of result(s) : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/pa_search.png)

Simulations can be output to CSV files, as well as to SVG, GDSII or Oasis files for offline review analysis.

Simulations can also be replayed in-tool to investigate fail cases : ![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/replay.png)

There is also an implant shadowing calculation system : 
![](https://github.com/philstopford/Variance_GPL/blob/master/Documentation/images/implant.png)