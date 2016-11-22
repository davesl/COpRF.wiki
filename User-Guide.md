## Running from the command line

The most basic way to run the toolbox for a visual pRF fMRI experiment is with the following two commands:  

`COpRF_options = initCOpRF_options;`  

`[results, B, G] = Convex_pRF_fit_parallel(stimulus,data,TR,COpRF_options);`  

where `COpRF_options` would be the default set of COpRF options, `stimulis` is the set of aperture masks used for the experiment, `data` refers to the fMRI timeseries data and `TR` specifies the repetition time between datapoints in seconds. The inputs and outputs of the COpRF toolbox are explained in detail in the code documentation.

## Cutomising the COpRF options

The default options will be loaded by running `initCOpRF_options.m`. These should suffice in the majority of cases but they can be customised to suit specific purposes. For example an increased number of rfsizes could be modelled to help improve the accuracy of this parameter estimation at the cost of some additional processing time. Other pRF parameters can be customised in a similar fashion. 

The full list of options and their descriptions can be found in `initCOpRF_options.m`.


