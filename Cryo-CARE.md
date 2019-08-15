# Cryo-CARE on your Data
The simplest way to use cryo-CARE on your data is to exchange `Tomo110` in `example/data` with your data `<TomoName>`. Once your data is inplace you just have to adopt the paths in the example notebooks (01-05) and execute them. 

Your data direcotry `<TomoName>` has to contain two sub-direcotries `frames` and `imod`. 

The directory `frames` contains the raw direct detector movie-frames. It is important that these frames are already in the correct order, since no reordering is performed in the example notebooks. 

The directory `imod` contains the tomogram reconstruction files. These files are generated if you reconstruct the tomogram and are needed to automatically reconstruct the even and odd tomogram with the exact same parameters. The following files are needed:
* `cftcorrection.com`
* `eraser.com`
* `newst.com`
* `rotation.xf`
* `tilt.com`
* `<TomoName>.defocus`
* `<TomoName>local.xf`
* `<TomoName>.tlt`
* `<TomoName>.xf`
* `<TomoName>.xtilt`

Additionally three parameters for the dose-weight filtering (mtffilter), which is performed during tomogram reconstruction, are needed:
* `dfixed`: The fixed dose
* `initial`: The initial dose
* `volt`: The used voltage

If you use a different reconstruction protocol the `02_Tomogram_Reconstruction` notebook will not work. In that case you would have to reconstruct the even and odd tomogram from the splitted data  yourself. The splitted and summed up movie frames can be found in the following directories (after the `01_Split_Frames` is executed):
* `example/data/<TomoName>/frames/even`
* `example/data/<TomoName>/frames/odd`

__Note:__ In any case it is very important that the two halves get reconstructed with the exact same parameters.