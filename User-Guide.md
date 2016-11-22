## Running from the command line

The most basic way to run the toolbox for a visual pRF fMRI experiment is with the following two commands:  

`COpRF_options = initCOpRF_options;`  

`[results, B, G] = Convex_pRF_fit_parallel(stimulus,data,TR,COpRF_options,fitHRF);`  

where `COpRF_options` would be the default set of COpRF options, `stimulis` is the set of aperture masks used for the experiment, `data` refers to the fMRI timeseries data, `TR` specifies the repetition time between datapoints in seconds, . The inputs and outputs of the COpRF toolbox are explained in detail in the code documentation.