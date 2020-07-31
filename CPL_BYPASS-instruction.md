# CLM-Microbe Model Customizing - CPL_BYPASS

**HERE we customize Community Land Model to run with option of 'CPL_BYPASS' (coupler_bypass), developed by Dr. Daniel Ricciuto at ORNL. This configuration will run offline CLM about ```3 times``` faster and ```vey-slightly different``` results, although not bit-for-bit**

## ++++++++++++++++++++++++++++++++++++++++++++++++++++++++

## I. MODEL

*There are 4-5 forms of this configuration, upon what meteorological dataset to drive the land model. We will demonstrate 2 of them for a single site ('US-Brw') as following: ```(1) 'site' - user-provided point metdata ```; and ```(2) 'GSWP3' - GSWP3 v2 ```*



## ++++++++++++++++++++++++++++++++++++++++++++++++++++++++

## II. CASE 1: single-point user-defined metdata 'CLM1PT' (CPL_BYPASS metdata_type of ```'site'```).


* **STEP 1. Create a PTCLM case as usual**

```
  1) cd $MODEL_DIR/scripts

  2) create_newcase --case $CASE_ROOT/testclm4506_US-Brw_I1850CLM45CN_ad_spinup --mach XXXX --compset I1850CLM45CN --res CLM_USRDAT --compiler gnu --mpilib mpich
```

* **STEP 2. Configure the case created in STEP 1 (user-defined 1 point dataset, namely '1x1pt_US-Brw' from 1985-2015)**

```  
  3) cd $CASE_ROOT//testclm4506_US-Brw_I1850CLM45CN_ad_spinup

  4) ./xmlchange, OR, vi env_run.xml
             --id CLM_USRDAT_NAME --val 1x1pt_US-Brw
             --id LND_DOMAIN_PATH --val $DIN_LOC_ROOT/share/domains/domain.clm
             --id LND_DOMAIN_FILE --val domain.lnd.1x1pt_US-Brw_navy.nc
             --id CLM_ACCELERATED_SPINUP --val on
             --id DATM_MODE --val CLM1PT
             --id DATM_CLMNCEP_YR_START --val 1985
             --id DATM_CLMNCEP_YR_END --val 2015

 if 'cold startup', you need to edit 'env_run.xml' as following:
             --id CLM_FORCE_COLDSTART --val on
```
 
*THEN*, issue the following command:
```
  5) ./cesm_setup 
(./cesm_setup --clean FOR cleaning-up)

```
**The above command may or may not be successful (mostly with errors relevant to missing input files). AND it's also missing of metdata and setting for CPL_BYPASS. But, it will generate a few files of 'user_nl_???'. So, modifying ```user_nl_clm``` as following:**
```
 metdata_type = 'site'
 metdata_bypass = '$DIN_LOC_ROOT/atm/datm7/CLM1PT_DATA/1x1pt_US-Brw/cpl_bypass_full'
 aero_file = '$DIN_LOC_ROOT/atm/cam/chem/trop_mozart_aero/aero/aerosoldep_monthly_1850_mean_1.9x2.5_c090803.nc'
 CO2_file = '$DIN_LOC_ROOT/atm/datm7/CO2/fco2_datm_1765-2007_c100614.nc'
```
*NOTE*: (1) Those options are to instruct model read datasets from indicated directory or files. In this case, the 'metdata' is located in directory ```metdata_bypass``` with filename ```all_hourly.nc```.

**THEN**, re-issue command ```./cesm_setup```



* **STEP 3. Build the case from STEP 1-2**

*FOR ```CPL_BYPASS```*, ONE more editing IS required before code compiling. Edit ```Macros``` under case directory as following (appending ```-DCPL_BYPASS``` into CPPDEFS)
```
  CPPDEFS := $(CPPDEFS)  -DFORTRANUNDERSCORE -DNO_R16 -DCPRGNU -DCPL_BYPASS

```
**THEN**, build the model:
```
  6) ./testclm4506_US-Brw_I1850CLM45CN_ad_spinup.build
(./testclm4506_US-Brw_I1850CLM45CN_ad_spinup.build --clean      #cleaning-up model building)
```

* **STEP 4. Run the case**

```
  ./testclm4506_US-Brw_I1850CLM45CN_ad_spinup.submit
```

***NOTES:*** 
*(a) the build direcory (and 'cesm.exe') is:```$RUN_ROOT/testclm4506_US-Brw_I1850CLM45CN_ad_spinup/bld```

*(b) the run direcory is:```$RUN_ROOT/testclm4506_US-Brw_I1850CLM45CN_ad_spinup/run```
      
*(c) The run length is 5 days, with monthly output, i.e. NO real data write out EXCEPT for restart files at the end. 

*(d) If you'd like what-ever time-length of the simulation, editing ```env_run.xml```, for an example, like the following:
```
  --id STOP_OPTION nyears
  --id STOP_N 600
 (These editing will let model run 600 years)
```




## ++++++++++++++++++++++++++++++++++++++++++++++++++++++++

## II. CASE 2: single-point mode, with point GSWP3 atm forcing. (CPL_BYPASS metdata_type of ```'GSWP3'```).

* NOTE: this is an example, very similar as when run CLM globally with GSWP3 data forcing for CPL_BYPASS. That is to say, you configure and build model as usual, but modify 'user_nl_clm' and 'Macros' in case directory as shown here. 


* **STEP 1-4. Create/Build/Run case as in I. CASE 1 above**


* **in STEP 2. 5). For CPL_BYPASS, modifying ```user_nl_clm``` by adding the following:
```
 metdata_type = 'gswp3'
 metdata_bypass = '$DIN_LOC_ROOT/atm/datm7/CLM1PT_DATA/1x1pt_US-Brw/cpl_bypass_GSWP3'
 aero_file = '$DIN_LOC_ROOT/atm/cam/chem/trop_mozart_aero/aero/aerosoldep_monthly_1850_mean_1.9x2.5_c090803.nc'
 CO2_file = '$DIN_LOC_ROOT/atm/datm7/CO2/fco2_datm_1765-2007_c100614.nc'
```
NOTE: Those options are to instruct model read datasets from indicated directory or files. In this case, the 'metdata' is located in directory ```metdata_bypass``` with 7 files of ```GSWP3_xxx_1901-2014_z14.nc``` and 1 file called ```zone_mapping.txt```.


