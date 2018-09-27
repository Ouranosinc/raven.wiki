Use this space for technical discussions and references. 

Table of Contents:
1. [Example setups for GR4J with Cema Neige](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-gr4j-with-cema-neige)
2. [Example setups for MOHYSE](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-mohyse)
3. [Example setups for HMETS](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#example-setups-for-hmets)

## Example setups for GR4J with Cema Neige

GR4J with Cema Neige support is incorporated in every major Raven version, for example, version 2.8 downloadable from [here](http://raven.uwaterloo.ca/Downloads.html).

The example setup used throughout all templates is the Salmon River near Prince George (gauge #08KC001). The data have been shared by Richard Arsenault. 

The example **RAVEN** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-gr4j-salmon.zip" download="raven-gr4j-salmon.zip">here</a>. It uses a random parameter set which yields an NSE of -0.746. The six parameters of the GR4J and CemaNeige model are incorporated in the RAVEN model at the following places:

Name           | Example<br>Value | File   | Block                  | Parameter
:------------- | :--------------- | :----  | :--------------------- | :-------------------------------------
GR4J_X1        | 0.696            | rvp    | :SoilProfiles          | thickness of first soil layer (SOIL_PROD)
GR4J_X2        |   0.7            | rvp    | :SoilParameterList     | parameter GR4J_X2 
GR4J_X3        |  19.7            | rvp    | :SoilParameterList     | parameter GR4J_X3 
GR4J_X4        |  2.09            | rvp    | :LandUseParameterList  | parameter GR4J_X4
CEMANEIGE_X1   | 123.3            | rvp    | :GlobalParameter       | :AvgAnnualSnow
CEMANEIGE_X2   | 0.25             | rvp    | :GlobalParameter       | :AirSnowCoeff = 1.0 - CEMANEIGE_X2 = 1.0 - 0.25

You can run this setup the using:
```
   $ ./Raven_v28_MacOS.exe raven-gr4j-salmon -o output/
```

The example **OSTRICH** setup is <a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/ostrich-gr4j-salmon.zip" download="ostrich-gr4j-salmon.zip">here</a>. It has a fixed random number seed, uses DDS with a budget of 50 function evaluations. The final best parameter set yields an NSE of 0.595.

You can run this setup the using:
```
   $ ./Ostrich_v20171219_GCC_MacOS.exe
```

Please be aware that you might need to replace the OSTRICH and RAVEN executables in the example setups with executables compiled on your system. It comes only with MacOS executables. :)

## Raven example setup for MOHYSE

MOHYSE support was recently added to Raven and fully operational since Raven's SVN rev #142. It will be released in version 2.8.2. MOHYSE is fully emulated in Raven besides the support of negative AET/ soil moisture. This leads to minor differences between the MATLAB implementation received from Richard Arsenault and the Raven version.

<figure>
    <p align="center">
    <img src="https://github.com/Ouranosinc/raven/wiki/figures/MOHYSE_comparison.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: Comparison of Matlab and Raven implementation of MOHYSE. (a) Model outputs over the time period forcings are given. (b) The differences in the model outputs. (c) The model outputs of both implementations over a shorter period of time (lines) and the observed discharge for this period (dots).<br>
    </figcaption>
    </font>
</figure>


***


RAVEN needs 5 setup files:
1. [The main settings `MOHYSE.rvi`](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#the-main-settings-mohyservi)
2. [The HRU setup file `MOHYSE.rvh`](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#the-hru-setup-file-mohyservh)
3. [The parameter file `MOHYSE.rvp`](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#the-properties-file-mohyservp)
4. [The time series (input, observations etc.) file `MOHYSE.rvt`](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#the-time-series-input-observations-etc-file-mohyservt)
5. [The initial condition file `MOHYSE.rvc`](https://github.com/Ouranosinc/raven/wiki/Technical-Notes#the-initial-condition-file-mohyservc)

<a href="https://github.com/Ouranosinc/raven/wiki/raven-template-setups/raven-mohyse-setup.zip" download="raven-mohyse-setup.zip">Download</a> the full RAVEN setup for MOHYSE.

You can run this setup the using:
```
   $ ./raven.exe MOHYSE -o output/
```

The six parameters of the model go into the following place in the setup:

Name           | Example<br>Value | File   | Block                  | Parameter
:------------- | :--------------- | :----  | :--------------------- | :-------------------------------------
MOHYSE_PARA_1  | 1.5589           | rvp    | :GlobalParameter       |   MOHYSE_PET_COEFF
MOHYSE_PARA_2  | 0.9991           | rvp    | :LandUseParameterList  |   AET_COEFF
MOHYSE_PARA_3  | 2.1511           | rvp    | :LandUseParameterList  |   MELT_FACTOR
MOHYSE_PARA_4  | -1.6101          | rvp    | :LandUseParameterList  |   DD_MELT_TEMP
MOHYSE_PARA_5  | 0.5000           | rvp    | :SoilProfiles          |   thickness      (TOPSOIL) (must be in [m] not [mm])
MOHYSE_PARA_6  | 0.1050           | rvp    | :SoilParameterList     |   PERC_COEFF     (TOPSOIL)
MOHYSE_PARA_7  | 0.0533           | rvp    | :SoilParameterList     |   BASEFLOW_COEFF (TOPSOIL)
MOHYSE_PARA_8  | 0.0132           | rvp    | :SoilParameterList     |   BASEFLOW_COEFF (GWSOIL)
MOHYSE_PARA_9  | 1.0474           | rvh    | :SubBasinProperties    |   GAMMA_SHAPE
MOHYSE_PARA_10 | 7.9628           | rvh    | :SubBasinProperties    |   TIME_CONC = MOHYSE_PARA_10 / 0.3 = 26.542666666

### The main settings `MOHYSE.rvi`

```
#########################################################################
#:FileType rvi ASCII Raven 2.8
#:WrittenBy         Juliane Mai & James Craig
#:CreationDate      Sep 2018
#------------------------------------------------------------------------
#
#:RunName              run5
:StartDate             1958-08-01 00:00:00    # until 2003-09-30
:Duration              16497		
:TimeStep              1.0
:Method                ORDERED_SERIES

:SoilModel             SOIL_TWO_LAYER
:PotentialMeltMethod   POTMELT_DEGREE_DAY
:Routing               ROUTE_NONE 
:CatchmentRoute        ROUTE_GAMMA_CONVOLUTION
:Evaporation           PET_MOHYSE
:DirectEvaporation     
:RainSnowFraction      RAINSNOW_DATA
 
:HydrologicProcesses
     :SoilEvaporation  SOILEVAP_LINEAR    SOIL[0]            ATMOSPHERE
     :SnowBalance      SNOBAL_SIMPLE_MELT SNOW PONDED_WATER
     :Precipitation    RAVEN_DEFAULT      ATMOS_PRECIP       MULTIPLE
     :Infiltration     INF_HBV            PONDED_WATER       SOIL[0]
     :Baseflow         BASE_LINEAR        SOIL[0]            SURFACE_WATER
     :Percolation      PERC_LINEAR        SOIL[0]            SOIL[1]
     :Baseflow         BASE_LINEAR        SOIL[1]            SURFACE_WATER
:EndHydrologicProcesses

#---------------------------------------------------------
# Output Options
#
# manual testing settings
:WriteForcingFunctions
:EvaluationMetrics NASH_SUTCLIFFE RMSE
```

### The HRU setup file `MOHYSE.rvh`

```
#########################################################################                                                                                                               
:FileType       rvh ASCII Raven 2.8                                                                            
:WrittenBy      Juliane Mai & James Craig                                                                              
:CreationDate   Sep  2018                   
#------------------------------------------------------------------------                                                                                                               
#                                                                                                               
:SubBasins                                                                                                              
        :Attributes     NAME    DOWNSTREAM_ID   PROFILE   REACH_LENGTH    GAUGED                                                          
        :Units          none    none            none      km              none                                                                                                  
        1,            mohyse,   -1,             NONE,     _AUTO,          1
:EndSubBasins                                                                                                                           
                                                                                                                
:HRUs                                                                                                           
        :Attributes     AREA    ELEVATION  LATITUDE    LONGITUDE  BASIN_ID  LAND_USE_CLASS  VEG_CLASS       SOIL_PROFILE  AQUIFER_PROFILE TERRAIN_CLASS   SLOPE   ASPECT  
        :Units          km2     m          deg         deg        none      none            none            none          none            none            ratio   deg     
                1       11100.0 999.9      49.7492523  [NONE]     1         forest          forest          DEFAULT_P     [NONE]          [NONE]          [NONE]  [NONE]
:EndHRUs

:SubBasinProperties
   :Parameters,             TIME_CONC,   GAMMA_SHAPE,
   :Units,                          d,          none
   #          1, MOHYSE_PARA_10 / 0.3, MOHYSE_PARA_9
              1,         26.542666666,        1.0474 
:EndSubBasinProperties
```

### The properties file `MOHYSE.rvp`

```
#########################################################################                                                                                                               
:FileType       rvp ASCII Raven 2.8                                                                            
:WrittenBy      Juliane Mai & James Craig                                                                              
:CreationDate   Sep  2018                   
#------------------------------------------------------------------------                                                                                                               

#-----------------------------------------------------------------
# Soil Classes
#-----------------------------------------------------------------
:SoilClasses
  :Attributes,
  :Units,
  TOPSOIL
  GWSOIL 
:EndSoilClasses

#-----------------------------------------------------------------
# Land Use Classes
#-----------------------------------------------------------------
:LandUseClasses, 
  :Attributes,        IMPERM,    FOREST_COV, 
  :Units,             frac,      frac, 
  forest,             0.0,       1.0          
:EndLandUseClasses

#-----------------------------------------------------------------
# Vegetation Classes
#-----------------------------------------------------------------
:VegetationClasses, 
  :Attributes,        MAX_HT,       MAX_LAI,    MAX_LEAF_COND, 
  :Units,             m,            none,       mm_per_s, 
  forest,             0.0,          0.0,        0.0         
:EndVegetationClasses

#-----------------------------------------------------------------
# Soil Profiles
#-----------------------------------------------------------------
:SoilProfiles
         LAKE, 0
         ROCK, 0
       # DEFAULT_P,      2, TOPSOIL, MOHYSE_PARA_5, GWSOIL, 10.0
         DEFAULT_P,      2, TOPSOIL,        0.5000, GWSOIL, 10.0
:EndSoilProfiles

#-----------------------------------------------------------------
# Global Parameters
#-----------------------------------------------------------------
#:GlobalParameter      RAINSNOW_TEMP                    -2.0          
# :GlobalParameter     MOHYSE_PET_COEFF        MOHYSE_PARA_1        
:GlobalParameter       MOHYSE_PET_COEFF               1.5589 

#-----------------------------------------------------------------
# Soil Parameters
#-----------------------------------------------------------------
:SoilParameterList
  :Parameters,        POROSITY,  PET_CORRECTION,        HBV_BETA,  BASEFLOW_COEFF,      PERC_COEFF, 
       :Units,               -,               -,               -,               -,               -, # (units not generated by .rvp template)
    # TOPSOIL,            1.0 ,             1.0,             1.0,   MOHYSE_PARA_7,   MOHYSE_PARA_6,
    #  GWSOIL,            1.0 ,             1.0,             1.0,   MOHYSE_PARA_8,             0.0,
      TOPSOIL,            1.0 ,             1.0,             1.0,          0.0533,          0.1050,
       GWSOIL,            1.0 ,             1.0,             1.0,          0.0132,             0.0,
:EndSoilParameterList

#-----------------------------------------------------------------
# Land Use Parameters
#-----------------------------------------------------------------
:LandUseParameterList
  :Parameters,     MELT_FACTOR,       AET_COEFF, FOREST_SPARSENESS,  DD_MELT_TEMP,
       :Units,               -,               -,                 -,          degC,
  # [DEFAULT],   MOHYSE_PARA_3,   MOHYSE_PARA_2,               0.0, MOHYSE_PARA_4,
    [DEFAULT],          2.1511,          0.9991,               0.0,       -1.6101,  
:EndLandUseParameterList

#-----------------------------------------------------------------
# Vegetation Parameters
#-----------------------------------------------------------------
:VegetationParameterList
  :Parameters,    SAI_HT_RATIO,  RAIN_ICEPT_PCT,  SNOW_ICEPT_PCT, 
       :Units,               -,               -,               -, 
    [DEFAULT],             0.0,             0.0,             0.0,   
:EndVegetationParameterList
```

### The time series (input, observations etc.) file `MOHYSE.rvt`

```
#########################################################################                                                                                                               
:FileType       rvt ASCII Raven 2.8                                                                            
:WrittenBy      Juliane Mai & James Craig                                                                              
:CreationDate   Sep  2018                   
#------------------------------------------------------------------------ 
# Meteorological forcings provided by Richard Arsenault
:Gauge Gauge1
  :Latitude   49.749252343189760
  :Longitude -78.095032             # actually not known
  :RedirectToFile data_obs/MOHYSE_meteo_daily.rvt
:EndGauge

:RedirectToFile data_obs/MOHYSE_Qobs_daily.rvt
```

The example basin received from Richard included meteorological forcings that were converted into Raven *.rvt text format. The filename is ```MOHYSE_meteo_daily.rvt```:
```
:MultiData
1958-08-01  0:00:00   1  16497
:Parameters      RAINFALL   SNOWFALL   TEMP_DAILY_AVE
:Units           mm/d       mm/d       C             
                 3.038719   0.000000   13.023941
                 4.949310   0.000000   13.113029
                 13.447537  0.000000   14.577241
                 ...
                 0.000000   0.000000   6.450886
                 0.000000   0.000000   6.011724
:EndMultiData
```

The streamflow observations have been converted to `MOHYSE_Qobs_daily.rvt` format:
```
:ObservationData	HYDROGRAPH	1	m3/s
1958-08-01  0:00:00   1  16497
                 -1.2345 
                 206 
                 206 
                 ...
                 259 
                 250 
:EndObservationData
```
Missing values have been filled in with '-1.2345' (Raven standard for missing observations).

### The initial condition file `MOHYSE.rvc`
```
#########################################################################
:FileType          rvc ASCII Raven 2.8
:WrittenBy         Juliane Mai & James Craig
:CreationDate      Sep 2018
#------------------------------------------------------------------------
#
# there is nothing to set here
```


## Raven example setup for HMETS

HMETS support will be added to Raven. It is not working yet but is supposed to be released in version 2.8.2. 