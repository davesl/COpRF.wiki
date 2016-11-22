## Running from the command line

The most basic way to run the toolbox for a visual pRF fMRI experiment is with the following two commands:  

`COpRF_options = initCOpRF_options;`  

`[results, B, G] = Convex_pRF_fit_parallel(stimulus,data,TR,COpRF_options);`  

where `COpRF_options` would be the default set of COpRF options, `stimulis` is the set of aperture masks used for the experiment, `data` refers to the fMRI timeseries data and `TR` specifies the repetition time between datapoints in seconds. The inputs and outputs of the COpRF toolbox are explained in detail in the code documentation.

## Cutomising the COpRF options

The default options will be loaded by running `initCOpRF_options.m`. These should suffice in the majority of cases but they can be customised to suit specific purposes.

For example an increased number of rfsizes could be modelled to help improve the accuracy of this parameter estimation at the cost of some additional processing time. This can be done by reducing the value of the `COpRF_options.SigmaScale` option. Other pRF parameters can be customised in a similar fashion. 

The full list of options and their descriptions can be found in `initCOpRF_options.m`.

## Building a dictionary to suit your stimuli

One crucial consideration of the convex optimized dictionary approach is that the proceedure will _only be able to estimate parameters within the range modelled by the dictionary_.

This can help to avoid wildly unrealistic parameter estimates (such as pRF centres vary far outside of the stimuli window) which can sometimes occur with nonlinear gradient descent algorithims. However it also means we need to be careful in building a dictionary which covers all realistic parameter values.

By default the `COpRF_options` will model a circular x-y grid out to 120% of the stimulus coverage with pRF sizes up to 64% of the stimulus diameter. Depending upon the visual angle covered in your experiment you may benefit from modifying these options.

The following figure from [Wandell and Winawer (2015)](http://www.cell.com/trends/cognitive-sciences/abstract/S1364-6613(15)00070-4) shows how pRF sizes increase with eccentricity across different human visual field maps. We want to ensure that the largest pRF sizes we model in the dictionary are bigger than those found in our structures of interest.

![pRF size vs. eccentricity in human visual cortex](http://www.cell.com/cms/attachment/2031742402/2048727379/gr1.jpg)

Example: If we imagine an experiment where we use stimuli up to 10-degrees of visual angle then the largest pRF sizes we would expect (in TO2) would be about 15-degrees. This equates to 75% of the stimulus coverage (diameter). In practice the pRF model struggles to accurately map regions with eccentricies close to the edge of the stimuli as only a portion of the receptive field overlaps with the stimuli.

For our data we have found that the default options work well for our purposes but play about with these options, particularly if you are intested in the difficult to map regions of lateral occipital cortex (LO-1/2, TO-1/2).




