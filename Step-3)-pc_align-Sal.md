# What It Needs

**Reference scripts:** This part of the wiki refers to the following three scripts:

-_glacierhack_32_translate.sh_

-_glacierhack_pcalign.sh_

-_glacierhack_WV_coreg_all.sh_


**Required programs:**These scripts have the following dependencies:

- [NASA Aems Stereo Pipeline](https://ti.arc.nasa.gov/tech/asr/intelligent-robotics/ngt/stereo/)


# What it Does

_glacierhack_WV_coreg_all.sh_ is a wrapper around _glacierhack_pcalign.sh_, which is a function that deals with parameter and file passing to the pcalign tool in ASP. the wrapper contains file names of files to be operated on. Note that this step** does not** apply the translation, it only computes it.

To get the final, translated DEM, you need to run _glacierhack_32_translate.sh_, which is a wrapper for apply_dem_translation.py in the [demcoreg](https://github.com/dshean/demcoreg) toolbox written by [dshean](https://github.com/dshean).


# Things to Improve

- Add DEM masking function to automatically filter out non-stable terrain from reference DEM

- Automate the filename identification and wrapper scripts to work with arbitrary amounts of files

- Automatically collate stats and error values from this process into a single log file for the whole process.

- eliminate intermediate products and optimize.


