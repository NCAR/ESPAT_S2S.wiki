# Experiments
**CESM(CAM6) S2S Initial Conditions**

| Component  | Source                                     |Derecho Location
|------------|--------------------------------------------|------------------------------------------------------------------|
| Atmosphere | NCEPCFSv2*                                 | /glade/campaign/cesm/development/cross-wg/S2S/CESM2/CAMI/CFSv2/  |
| Land       | stand-alone land model forced by NCEPCFSv2 | /glade/campaign/cesm/development/cross-wg/S2S/land/rest/         |
| Ocean      | stand-alone ocean model forced by JRA55-do | /glade/campaign/cesm/development/cross-wg/S2S/CESM2/OCEANIC/     |

*rerunning with ERA5 instead of NCEPCFSv2 (in-progress)

**Hindcast Output**: /glade/campaign/cesm/development/cross-wg/S2S/CESM2/S2SHINDCASTS

**More information here**: https://www.cesm.ucar.edu/working-groups/earth-system/simulations/subseasonal-reforecasts-forecasts

# Analysis
* Data processing: Concatenate data, compute lead dependent climatology and anomalies https://github.com/sglanvil/scripts_S2SforESP/blob/main/concatenate_data_S2SforESP.ipynb 





