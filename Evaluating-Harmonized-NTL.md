The DMSP and VIIRS nighttime lights satellites are valuable datasets for assessing economics, but they suffer from incomparability across the sensors, creating a clear break between 2012 and 2013. [Li et al. (2018)](https://figshare.com/articles/dataset/Harmonization_of_DMSP_and_VIIRS_nighttime_light_data_from_1992-2018_at_the_global_scale/9828827/2) attempted a harmonized dataset, but there have been issues in applications in the developing world, especially in rural areas; this is addressed in the paper:

>The simulated VIIRS data have a larger extent than DMSP as VIIRS had improved detection (sensitivity of sensors) as well as the aggregation procedure using a kernel density method, especially in low-lit regions “It is worth to note that users should be cautious when applying the data in rural areas due to the uncertainty in low luminance regions.”
>The consistent trend improved as they increased minimum threshold of 7, 20 and 30, where the authors conclude “derived temporal patterns of SNTL [Sum of NTL] and lit pixels are more reliable for pixels with DN values above 30”

Herein we will demonstrate these effects through maps and calculations of sum of lights (SoL) at three thresholds - DN 7, 20, and 30.

[Code to create sum of lights](https://github.com/bpstewar/gostrocks/blob/main/notebooks/ZON_DECAT_B_ZonalStatsNTLHarmonized.ipynb)  
[Sum of lights results for thresholds above](https://github.com/bpstewar/gostrocks/blob/main/data/RAW/gadm2_HoA_SoL.csv)

# Maps
![Map of nighttime lights in 2013](https://github.com/bpstewar/gostrocks/blob/main/docs/NTL/ETH_NTL_CALDMSP_2013.png)
![Map of nighttime lights in 2014](https://github.com/bpstewar/gostrocks/blob/main/docs/NTL/ETH_NTL_SIMVIIRS_2014.png)

# Chart
TBD - code to create 

# Conclusion