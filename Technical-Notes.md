**Table of Contents**
1. [Overview of template setups for RAVEN and OSTRICH](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#overview-of-template-setups-for-raven-and-ostrich) 
2. [Example setups for GR4J with Cema Neige](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-gr4j-with-cema-neige)
3. [Example setups for MOHYSE](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-mohyse)
4. [Example setups for HMETS](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-hmets)
5. [Example setups for HBV-EC](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-environment-canadas-version-of-hbv)
6. [Switch RAVEN I/O to NetCDF](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#switch-raven-io-to-netcdf)
7. [Get access to Raven SVN](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#get-access-to-raven-svn)

**Download** <a href="https://github.com/Ouranosinc/raven/wiki/presentations/2018_10_10_PAVICS-hydro-kick-off-meeting_Julie-Mai.pdf" download="2018_10_10_PAVICS-hydro-kick-off-meeting_Julie-Mai.pdf">(.pdf)</a> presentation introducing RAVEN and OSTRICH and points 1-4 and 6,7 above<br>
**Download** (<a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/Raven_rev157.zip" download="Raven_rev157.zip">.zip</a>) RAVEN source code (rev 157)<br>
**Download** (<a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/Ostrich_2017-12-19_plus_progressJSON.zip" download="Ostrich_2017-12-19_plus_progressJSON.zip">.zip</a>) OSTRICH source code (v 2017-12-19 incl. progress file in JSON format)

## Overview of template setups for RAVEN and OSTRICH

Program        | Model            | Catchment    | Performance<br>NSE | Description | Setup<br>(.zip)
:------------- | :--------------- | :----------  | -----------------: | :---------- | :--------------
MATLAB         | GR4J+CemaNeige   | Salmon River | n/a                | n/a         | n/a
RAVEN          | GR4J+CemaNeige   | Salmon River | -0.7389            | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-gr4j-with-cema-neige) | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-gr4j-salmon.zip" download="raven-gr4j-salmon.zip">Download</a>
OSTRICH        | GR4J+CemaNeige   | Salmon River | 0.5780             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-gr4j-with-cema-neige) | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-gr4j-salmon.zip" download="ostrich-gr4j-salmon.zip">Download</a>
MATLAB         | MOHYSE           | Salmon River | 0.3980             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-mohyse) | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/matlab-mohyse-salmon.zip" download="matlab-mohyse-salmon.zip">Download</a>
RAVEN          | MOHYSE           | Salmon River | 0.3911             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-mohyse) | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-mohyse-salmon.zip" download="raven-mohyse-salmon.zip">Download</a>
OSTRICH        | MOHYSE           | Salmon River | 0.6583             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-mohyse) | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-mohyse-salmon.zip" download="ostrich-mohyse-salmon.zip">Download</a>
MATLAB         | HMETS            | Salmon River | 0.6434             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-hmets) | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/matlab-hmets-salmon.zip" download="matlab-hmets-salmon.zip">Download</a>
RAVEN          | HMETS            | Salmon River | 0.6360            | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-hmets)     | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-hmets-salmon.zip" download="raven-hmets-salmon.zip">Download</a>
OSTRICH        | HMETS            | Salmon River | 0.6350            | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-hmets)     | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-hmets-salmon.zip" download="ostrich-hmets-salmon.zip">Download</a>
MATLAB         | HBV-EC           | Salmon River | n/a                | n/a         | n/a
RAVEN          | HBV-EC           | Salmon River | 0.5858             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-environment-canadas-version-of-hbv)     | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-hbv-salmon.zip" download="raven-hbv-salmon.zip">Download</a>
OSTRICH        | HBV-EC           | Salmon River | 0.6035             | [Link](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-environment-canadas-version-of-hbv)     | <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-hbv-salmon.zip" download="ostrich-hbv-salmon.zip">Download</a>

## Example setups for GR4J with Cema Neige

GR4J with Cema Neige support is incorporated in every major Raven version, for example, version 2.8 downloadable from [here](http://raven.uwaterloo.ca/Downloads.html).

The example setup used throughout all templates is the Salmon River near Prince George (gauge #08KC001). The data have been shared by Richard Arsenault. 

The example **RAVEN** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-gr4j-salmon.zip" download="raven-gr4j-salmon.zip">here</a>. It uses a random parameter set which yields an NSE of -0.7389. 

<figure>
    <p align="center">
    <img src="https://github.com/Ouranosinc/raven/wiki/figures/GR4J_raven_run.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: Raven run of GR4J with CemaNeige. (a) Model outputs over the time period forcings are given. (b) The model outputs over a shorter period of time (line) and the observed discharge for this period (dots).<br>
    </figcaption>
    </font>
</figure>


***

The six parameters of the GR4J and CemaNeige model are incorporated in the RAVEN model at the following places:

Name           | Alias<sup>1)</sup>  |  Example<br>Value | Lower<br>Bound | Upper<br>Bound | File   | Block | Parameter
:------------- | :----- | ---------------: | -------------: | -------------: | :----  | :--------------------- | :-------------------------------------
GR4J_X1        | X1 - PROD |   0.696 |   0.01 |   2.5 | rvp | :SoilProfiles             | thickness of first soil layer (SOIL_PROD)
"              | "         |  "      | "      | "     | rvc | :UniformInitialConditions | SOIL[0] = GR4J_X1 / 2.0 = 348 [mm]<sup>2)</sup> 
"              | "         |  "      | "      | "     | rvc | :HRUStateVariableTable    | SOIL[0] = GR4J_X1 / 2.0 = 348 [mm]<sup>2)</sup>
GR4J_X2        | X2 - CES  |   0.700 | -15.0  |  10.0 | rvp | :SoilParameterList        | parameter GR4J_X2 
GR4J_X3        | X3 - ROUT |  19.700 |  10.0  | 700.0 | rvp | :SoilParameterList        | parameter GR4J_X3 
GR4J_X4        | X4 - TB   |   2.090 |   0.0  |   7.0 | rvp | :LandUseParameterList     | parameter GR4J_X4
CEMANEIGE_X1   | Kf        | 123.300 |   1.0  |  30.0 | rvp | :GlobalParameter          | :AvgAnnualSnow
CEMANEIGE_X2   | CTG       |   0.250 |   0.0  |   1.0 | rvp | :GlobalParameter          | :AirSnowCoeff = 1.0 - CEMANEIGE_X2 = 1.0 - 0.25<sup>2)</sup>

<sup>1)</sup> Alias noted the parameter name in the original model code if parameter was named there. Please be aware that parameter names might have changed between different versions of the original code.
<sup>2)</sup> This parameter needs to be implemented as _tied parameter_ for calibration (see `ostIn.txt` in Ostrich template setup).

You can run this setup the using:
```
   $ ./Raven_rev153_MacOS.exe raven-gr4j-salmon -o output/
```

The example **OSTRICH** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-gr4j-salmon.zip" download="ostrich-gr4j-salmon.zip">here</a>. It has a fixed random number seed, uses DDS with a budget of 50 function evaluations. The final best parameter set yields an NSE of 0.5780.

You can run this setup the using:
```
   $ ./Ostrich_v20171219_GCC_MacOS.exe
```

Please be aware that you might need to replace the OSTRICH and RAVEN executables in the example setups with executables compiled on your system. It comes only with MacOS executables. :)

## Example setups for MOHYSE

MOHYSE support was recently added to Raven and fully operational since Raven's SVN rev #156 (<a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/Raven_rev156.zip" download="Raven_rev156.zip">.zip</a>). MOHYSE is fully emulated in Raven besides the support of negative AET/ soil moisture. This leads to minor differences between the MATLAB implementation received from Richard Arsenault and the Raven version.

The **MATLAB** example setup can be downloaded <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/matlab-mohyse-salmon.zip" download="matlab-mohyse-salmon.zip">here</a>. It yields an NSE of 0.3980. You can run it in MATLAB using:
```
   $ run_MOHYSE
```

<figure>
    <p align="center">
    <img src="https://github.com/Ouranosinc/raven/wiki/figures/MOHYSE_comparison.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: Comparison of Matlab (grey line) and Raven (blue line) implementation of MOHYSE. (a) Model outputs over the time period forcings are given. (b) The differences in the model outputs. (c) The model outputs of both implementations over a shorter period of time (lines) and the observed discharge for this period (dots).<br>
    </figcaption>
    </font>
</figure>


***

The example setup used throughout all templates is the Salmon River near Prince George (gauge #08KC001). The data have been shared by Richard Arsenault. 

The example **RAVEN** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-mohyse-salmon.zip" download="raven-mohyse-salmon.zip">here</a>. It uses a random parameter set which yields an NSE of 0.3911 (compared to 0.3980 from MATLAB). The ten parameters of the MOHYSE model are incorporated in the RAVEN model at the following places:

Name           | Alias<sup>1)</sup>  |  Example<br>Value | Lower<br>Bound | Upper<br>Bound |  File   | Block  | Parameter
:------------- | :----- | ---------------: | -------------: | -------------: | :----  | :-------------------  | :--------
MOHYSE_PARA_1  | para(1)  | 1.0000 |   0.01 |   20.0 | rvp | :GlobalParameter       | MOHYSE_PET_COEFF
MOHYSE_PARA_2  | para(2)  | 0.0468 |   0.01 |    1.0 | rvp | :LandUseParameterList  | AET_COEFF
MOHYSE_PARA_3  | para(3)  | 4.2952 |   0.01 |   20.0 | rvp | :LandUseParameterList  | MELT_FACTOR
MOHYSE_PARA_4  | para(4)  | 2.6580 |  -5.00 |    5.0 | rvp | :LandUseParameterList  | DD_MELT_TEMP
MOHYSE_PARA_5  | para(5)  | 0.4038 |   0.01 |    0.5 | rvp | :SoilProfiles          | thickness      (TOPSOIL) (must be in [m] not [mm])
MOHYSE_PARA_6  | para(6)  | 0.0621 |   0.01 |    1.0 | rvp | :SoilParameterList     | PERC_COEFF     (TOPSOIL)
MOHYSE_PARA_7  | para(7)  | 0.0273 |   0.01 |    1.0 | rvp | :SoilParameterList     | BASEFLOW_COEFF (TOPSOIL)
MOHYSE_PARA_8  | para(8)  | 0.0453 |   0.01 |    1.0 | rvp | :SoilParameterList     | BASEFLOW_COEFF (GWSOIL)
MOHYSE_PARA_9  | para(9)  | 0.9039 |   0.01 |   15.0 | rvh | :SubBasinProperties    | GAMMA_SHAPE
MOHYSE_PARA_10 | para(10) | 5.6167 |   0.01 |   15.0 | rvh | :SubBasinProperties    | GAMMA_SCALE = 1.0 / MOHYSE_PARA_10 = 0.178<sup>2)</sup>

<sup>1)</sup> Alias noted the parameter name in the original model code if parameter was named there. Please be aware that parameter names might have changed between different versions of the original code.
<sup>2)</sup> This parameter needs to be implemented as _tied parameter_ for calibration (see `ostIn.txt` in Ostrich template setup).

You can run this setup the using:
```
   $ ./Raven_rev153_MacOS.exe raven-mohyse-salmon -o output/
```

The example **OSTRICH** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-mohyse-salmon.zip" download="ostrich-mohyse-salmon.zip">here</a>. It has a fixed random number seed, uses DDS with a budget of 50 function evaluations. The final best parameter set yields an NSE of 0.6583.

You can run this setup the using:
```
   $ ./Ostrich_v20171219_GCC_MacOS.exe
```

Please be aware that you might need to replace the OSTRICH and RAVEN executables in the example setups with executables compiled on your system. It comes only with MacOS executables. :)


## Example setups for HMETS

HMETS support was recently added to Raven and fully operational since Raven's SVN rev #153 (<a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/Raven_rev153.zip" download="Raven_rev153.zip">.zip</a>). HMETS is more or less fully emulated in Raven with the exception of some early/mid-winter rain-on-snow events that are different due to the splitting of precipitation and snow balance operations in Raven.  This leads to minor differences between the MATLAB implementation received from Richard Arsenault and the Raven version.

The **MATLAB** example setup can be downloaded <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/matlab-hmets-salmon.zip" download="matlab-hmets-salmon.zip">here</a>. It yields an NSE of 0.6434. You can run it in MATLAB using:
```
   $ run_HMETS
```

<figure>
    <p align="center">
    <img src="https://github.com/Ouranosinc/raven/wiki/figures/HMETS_comparison.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 3</b>: Comparison of Matlab (grey line) and Raven (blue line) implementation of HMETS. (a) Model outputs over the time period forcings are given. (b) The differences in the model outputs. (c) The model outputs of both implementations over a shorter period of time (lines) and the observed discharge for this period (dots).<br>
    </figcaption>
    </font>
</figure>

***

The example setup used throughout all templates is the Salmon River near Prince George (gauge #08KC001). The data have been shared by Richard Arsenault. 

The example **RAVEN** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-hmets-salmon.zip" download="raven-hmets-salmon.zip">here</a>. It uses a random parameter set which yields an NSE of 0.6369 (compared to 0.6434 from MATLAB). The 21 parameters of the HMETS model are incorporated in the RAVEN model at the following places:

Name           | Alias<sup>1)</sup>   | Example<br>Value | Lower<br>Bound | Upper<br>Bound | File   | Block                  | Parameter
:------------- | :-------- | ---------------: | -------------: | -------------: | :----  | :--------------------- | :-------------------------------------
HMETS_PARA_1   | alpha1        	     |    9.5019 |  0.3    | 20.0 | rvp | :LandUseParameterList     | GAMMA_SHAPE
HMETS_PARA_2   | beta1         	     |    0.2774 |  0.01   |  5.0 | rvp | :LandUseParameterList     | GAMMA_SCALE
HMETS_PARA_3   | alpha2        	     |    6.3942 |  0.5    | 13.0 | rvp | :LandUseParameterList     | GAMMA_SHAPE2
HMETS_PARA_4   | beta2         	     |    0.6884 |  0.15   |  1.5 | rvp | :LandUseParameterList     | GAMMA_SCALE2
HMETS_PARA_5   | ddf_min       	     |    1.2875 |  0.0    | 20.0 | rvp | :LandUseParameterList     | MIN_MELT_FACTOR
HMETS_PARA_6   | ddf_plus      	     |    5.4134 |  0.0    | 20.0 | rvp | :LandUseParameterList     | MAX_MELT_FACTOR = HMETS_PARA_5 + HMETS_PARA_6 = 6.7009<sup>2)</sup>
HMETS_PARA_7   | Tbm           	     |    2.3641 | -2.0    |  3.0 | rvp | :LandUseParameterList     | DD_MELT_TEMP
HMETS_PARA_8   | Kcum          	     |    0.0973 |  0.01   |  0.2 | rvp | :LandUseParameterList     | DD_AGGRADATION
HMETS_PARA_9   | fcmin         	     |    0.0464 |  0.0    |  0.1 | rvp | :GlobalParameter          | SNOW_SWI_MIN
HMETS_PARA_10  | fcmin_plus    	     |    0.1998 |  0.01   |  0.3 | rvp | :GlobalParameter          | SNOW_SWI_MAX = HMETS_PARA_9 + HMETS_PARA_10 = 0.2462<sup>2)</sup>
HMETS_PARA_11  | Ccum          	     |    0.0222 |  0.005  |  0.1 | rvp | :GlobalParameter          | SWI_REDUCT_COEFF
HMETS_PARA_12  | Tbf           	     |   -1.0919 | -5.0    |  2.0 | rvp | :LandUseParameterList     | DD_REFREEZE_TEMP
HMETS_PARA_13  | Kf            	     |    2.6851 |  0.0    |  5.0 | rvp | :LandUseParameterList     | REFREEZE_FACTOR
HMETS_PARA_14  | exp_fe        	     |    0.3740 |  0.0    |  1.0 | rvp | :LandUseParameterList     | REFREEZE_EXP
HMETS_PARA_15  | ET_efficiency 	     |    1.0000 |  0.0    |  3.0 | rvp | :SoilParameterList        | PET_CORRECTION (1st layer)
HMETS_PARA_16  | coef_runoff         |    0.4739 |  0.0    |  1.0 | rvp | :LandUseParameterList     | HMETS_RUNOFF_COEFF
HMETS_PARA_17  | coef_vadose2phreatic|    0.0114 |  0.00001|  0.02| rvp | :SoilParameterList        | PERC_COEFF (1st layer)
HMETS_PARA_18  | coef_vadose         |    0.0243 |  0.0    |  0.1 | rvp | :SoilParameterList        | BASEFLOW_COEFF (1st layer)
HMETS_PARA_19  | coef_phreatic       |    0.0069 |  0.00001|  0.01| rvp | :SoilParameterList        | BASEFLOW_COEFF (2nd layer)
HMETS_PARA_20  | vadose_max_level    |  0.3107211 |  0.0    |  0.5 | rvp | :SoilProfiles             | thickness of 1st layer = 0.3107 [m] (not [mm]) 
"              | " 		     |  "        | " 	   | "    | rvc | :UniformInitialConditions | SOIL[0] = HMETS_PARA_20 * 1000.0 / 2.0 = 155.3 [mm]<sup>2)</sup> 
"              | " 		     |  "        | " 	   | "    | rvc | :HRUStateVariableTable    | SOIL[0] = HMETS_PARA_20 * 1000.0 / 2.0 = 155.3 [mm]<sup>2)</sup>
HMETS_PARA_21  | phreatic_max_level  |  0.9161947 |  0.0    |  2.0 | rvp | :SoilProfiles             | thickness of 2nd layer = 0.9162 [m] (not [mm]) 
"              | " 		     |  "        | " 	   |      | rvc | :UniformInitialConditions | SOIL[1] = HMETS_PARA_21 * 1000.0 / 2.0 = 458.1 [mm]<sup>2)</sup> 
"              | " 		     |  "        | " 	   |      | rvc | :HRUStateVariableTable    | SOIL[1] = HMETS_PARA_21 * 1000.0 / 2.0 = 458.1 [mm]<sup>2)</sup>

<sup>1)</sup> Alias noted the parameter name in the original model code if parameter was named there. Please be aware that parameter names might have changed between different versions of the original code.
<sup>2)</sup> This parameter needs to be implemented as _tied parameter_ for calibration (see `ostIn.txt` in Ostrich template setup).

You can run this setup the using:
```
   $ ./Raven_rev153_MacOS.exe raven-hmets-salmon -o output/
```

The example **OSTRICH** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-hmets-salmon.zip" download="ostrich-mohyse-salmon.zip">here</a>. It has a fixed random number seed, uses DDS with a budget of 50 function evaluations. The final best parameter set yields an NSE of 0.6350.

You can run this setup the using:
```
   $ ./Ostrich_v20171219_GCC_MacOS.exe
```

Please be aware that you might need to replace the OSTRICH and RAVEN executables in the example setups with executables compiled on your system. It comes only with MacOS executables. :)



## Example setups for Environment Canada's version of HBV

HBV-EC support is incorporated in every major Raven version, for example, version 2.8 downloadable from [here](http://raven.uwaterloo.ca/Downloads.html). See the `Alouette2` example in the [Raven Tutorials](http://raven.uwaterloo.ca/files/RavenTutorialFiles.zip).

The example setup used throughout all templates is the Salmon River near Prince George (gauge #08KC001). The data have been shared by Richard Arsenault. 

The example **RAVEN** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-hbv-salmon.zip" download="raven-hbv-salmon.zip">here</a>. It uses a random parameter set which yields an NSE of 0.5858. 

<figure>
    <p align="center">
    <img src="https://github.com/Ouranosinc/raven/wiki/figures/HBV_raven_run.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: Raven run of HBV-EC. (a) Model outputs over the time period forcings are given. (b) The model outputs over a shorter period of time (line) and the observed discharge for this period (dots).<br>
    </figcaption>
    </font>
</figure>


***

The 21 parameters of the HBV-EC model are incorporated in the RAVEN model at the following places:

Name         | Alias<sup>1)</sup>  | Example<br>Value | Lower<br>Bound | Upper<br>Bound | File   | Block                  | Parameter
:----------- | :----- | ---------------: | -------------: | -------------: | :----  | :--------------------- | :-------------------------------------
HBV_PARA_01  | TT     | 0.05984519       | -3.0  |   3.0  |   rvp    | :GlobalParameter       | :RainSnowTransition (1st value)
HBV_PARA_02  | CFMAX  | 4.072232         |  0.0  |   8.0  |   rvp    | :LandUseParameterList  | MELT_FACTOR
HBV_PARA_03  | CFR    | 2.001574         |  0.0  |   8.0  |   rvp    | :LandUseParameterList  | REFREEZE_FACTOR
HBV_PARA_04  | CWH    | 0.03473693       |  0.0  |   0.1  |   rvp    | :GlobalParameter       | :IrreducibleSnowSaturation
HBV_PARA_05  | -      | 0.09985144       |  0.0  |   1.0  |   rvp    | :SoilParameterList     | POROSITY       [DEFAULT]
HBV_PARA_06  | LP     | 0.5060520        |  0.3  |   1.0  |   rvp    | :SoilParameterList     | FIELD_CAPACITY [DEFAULT]
HBV_PARA_07  | BETA   | 3.438486         |  0.0  |   7.0  |   rvp    | :SoilParameterList     | HBV_BETA       [DEFAULT]
HBV_PARA_08  | PERC   | 38.32455         |  0.0  | 100.0  |   rvp    | :SoilParameterList     | MAX_PERC_RATE  [FAST_RES]
HBV_PARA_09  | K1     | 0.4606565        |  0.01 |   1.0  |   rvp    | :SoilParameterList     | BASEFLOW_COEFF [FAST_RES]
HBV_PARA_10  | K2     | 0.06303738       |  0.05 |   0.1  |   rvp    | :SoilParameterList     | BASEFLOW_COEFF [SLOW_RES]
HBV_PARA_11  | MAXBAS | 2.277781         |  0.01 |   6.0  |   rvh    | :SubBasinProperties    | TIME_CONC
"            | "      | "                |  "    |   "    |   rvh    | :SubBasinProperties    | TIME_TO_PEAK = HBV_PARA_10 / 2 = 1.138890<sup>2)</sup>
HBV_PARA_12  | PCALT  | 4.873686         |  0.0  |   5.0  |   rvp    | :GlobalParameter       | PRECIP_LAPSE
HBV_PARA_13  | TCALT  | 0.5718813        |  0.0  |   5.0  |   rvp    | :GlobalParameter       | :AdiabaticLapseRate
HBV_PARA_14  | -      | 0.04505643       |  0.0  |   0.2  |   rvp    | :SoilParameterList     | SAT_WILT [DEFAULT]
HBV_PARA_15  | ALPHA  | 0.877607         |  0.0  |   1.0  |   rvp    | :SoilParameterList     | BASEFLOW_N [FAST_RES] = 1 + HBV_PARA_15 = 1.877607<sup>2)</sup>
HBV_PARA_16  | -      | 18.94145         |  0.0  |  30.0  |   rvp    | :SoilParameterList     | MAX_CAP_RISE_RATE [DEFAULT]
HBV_PARA_17  | -      | 2.036937         |  0.01 |   3.0  |   rvp    | :SoilProfiles          | thickness (TOPSOIL) (must be in [m] not [mm])
HBV_PARA_18  | -      | 0.4452843        |  0.0  |   2.0  |   rvp    | :LandUseParameterList  | HBV_MELT_FOR_CORR
HBV_PARA_19  | -      | 0.6771759        |  0.05 |   1.0  |   rvp    | :LandUseParameterList  | GLAC_STORAGE_COEFF
HBV_PARA_20  | RFCF   | 1.141608         |  0.8  |   1.2  |   rvt    | :Gauge                 | :RainCorrection
HBV_PARA_21  | SFCF   | 1.024278         |  0.8  |   1.5  |   rvt    | :Gauge                 | :SnowCorrection

<sup>1)</sup> Alias noted the parameter name in the original model code if parameter was named there. Please be aware that parameter names might have changed between different versions of the original code.
<sup>2)</sup> This parameter needs to be implemented as _tied parameter_ for calibration (see `ostIn.txt` in Ostrich template setup).

You can run this setup the using:
```
   $ ./Raven_rev153_MacOS.exe raven-hbv-salmon -o output/
```

The example **OSTRICH** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-hbv-salmon.zip" download="ostrich-hbv-salmon.zip">here</a>. It has a fixed random number seed, uses DDS with a budget of 50 function evaluations. The final best parameter set yields an NSE of 0.6035.

You can run this setup the using:
```
   $ ./Ostrich_v20171219_GCC_MacOS.exe
```

Please be aware that you might need to replace the OSTRICH and RAVEN executables in the example setups with executables compiled on your system. It comes only with MacOS executables. :)


## Switch RAVEN I/O to NetCDF

All the above sample setups read inputs and write outputs as ASCII files. It is fairly easy to switch that to NetCDF. Julie has converted the inputs for the Salmon River catchment into NetCDF (see data_obs folder in <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-gr4j-salmon-nc.zip" download="raven-gr4j-salmon-nc.zip">example setup using NetCDF inputs (Download)</a>). 

Things to do:
1. _This will enable the writing of outputs to NetCDF._<br>
   Add the following line to the bottom of the *.rvi files:<br>
   ```
   :WriteNetcdfFormat  yes
   ```
2. _This will enable the reading of time series of forcing variables from NetCDF._<br>
   Remove the following lines from the *.rvt file:<br>
   ```
   :Gauge
      :Latitude    54.4848
      :Longitude -123.3659
      :Elevation  843.0
      :RedirectToFile data_obs/Salmon-River-Near-Prince-George_meteo_daily.rvt
   :EndGauge
   ```
   and substitute it with the following:<br>
   ```
   :Gauge meteorological forcings
      :Latitude    54.4848
      :Longitude -123.3659
      :Elevation  843.0
      :Data RAINFALL mm/d
         :ReadFromNetCDF
            :FileNameNC     data_obs/Salmon-River-Near-Prince-George_meteo_daily.nc
            :VarNameNC      rain
            :DimNamesNC     time
         :EndReadFromNetCDF
      :EndData
      :Data SNOWFALL mm/d
         :ReadFromNetCDF
            :FileNameNC     data_obs/Salmon-River-Near-Prince-George_meteo_daily.nc
            :VarNameNC      snow
            :DimNamesNC     time
         :EndReadFromNetCDF
      :EndData
      :Data TEMP_MIN deg_C
         :ReadFromNetCDF
            :FileNameNC     data_obs/Salmon-River-Near-Prince-George_meteo_daily.nc
            :VarNameNC      tmin
            :DimNamesNC     time
         :EndReadFromNetCDF
      :EndData
      :Data TEMP_MAX deg_C
         :ReadFromNetCDF
            :FileNameNC     data_obs/Salmon-River-Near-Prince-George_meteo_daily.nc
            :VarNameNC      tmax
            :DimNamesNC     time
         :EndReadFromNetCDF
      :EndData
      :Data PET mm/d
         :ReadFromNetCDF
            :FileNameNC     data_obs/Salmon-River-Near-Prince-George_meteo_daily.nc
            :VarNameNC      pet
            :DimNamesNC     time
         :EndReadFromNetCDF
      :EndData
   :EndGauge
   ```
   If your forcings are gridded you should use `:GriddedForcings` rather than `:ReadFromNetCDF`. See the RAVEN documentation section "A.4.5 NetCDF Gridded Input Data".
3. _This will enable the reading of observation time series from NetCDF._<br>
   Remove the following line from the *.rvt file:<br>
   ```
   :RedirectToFile data_obs/Salmon-River-Near-Prince-George_Qobs_daily.rvt
   ```
   Replace it with the following:
   ```
   :ObservationData HYDROGRAPH <sub-basin ID> m3/s
       :ReadFromNetCDF
            :FileNameNC     data_obs/Salmon-River-Near-Prince-George_meteo_daily.nc
            :VarNameNC      qobs
            :DimNamesNC     time
       :EndReadFromNetCDF
   :EndObservationData
   ```
   The `<sub-basin ID>` (e.g., gr4j-salmon) needs to correspond to the sub basin name specified in *.rvh in the `:SubBasins-:EndSubBasins` block. Look for the sub basin that is `Gauged = 1`. If there are multiple stations in this NetCDF file you need to specify `:StationIdx` specifying the station you want to read.

## Get access to Raven SVN

The Raven SVN is hosted by the Canadian Hydrological Model Stewardship (CHyMS) server at the NRC. To get an account there you need to fill out <a href="https://github.com/ouranosinc/raven/wiki/misc/Example_RequestNewCHyMSAccount.docx" download="Example_RequestNewCHyMSAccount.docx">this document</a> and send it to <a href="mailto:alan.barton@nrc-cnrc.gc.ca">Alan Barton</a> at the NRC. 

If you have already a CHyMS account and you are only applying for access to the Raven SVN, you need to fill out <a href="https://github.com/ouranosinc/raven/wiki/misc/Example_RequestAccessToAnotherCHyMSProject.docx" download="Example_RequestAccessToAnotherCHyMSProject.docx">this document</a> and send it to <a href="mailto:alan.barton@nrc-cnrc.gc.ca">Alan Barton</a>.

You may want to cc <a href="mailto:jrcraig@uwaterloo.ca">James Craig</a> on these emails such that he knows who has access to the Raven SVN.