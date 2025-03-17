# Welcome!

Here is the wiki of the PRIME telescope photometry pipeline!  Here will be pages of information on how to use the pipeline's scripts, how these scripts function, and other various things, such as recommended index and config files.  I'll try my best to explain everything about the pipeline, and will be updating new and current pages over time as functionality improves! 

To jump right into how to utilize the pipeline, look at the Quick Start Guide in the README!

# General Usage

Once you've activated the correct conda env, all commands are run by first using the command _photometrus_, we'll run the _-h_ flag to see what options there are.

    photometrus -h

![photometrus -h command](https://github.com/orionguiffreda/prime-photometry/blob/refactoring_cmd/docs/images/photometrus-h.png)

There are many, but the commands circled in red are the most important.  We'll go over those first.
* _photometrus full_ : As touched on in the README, this script is the master script that can run both the pipeline processing and photometry on a given observation.  This will be utilized most often.
* _photometrus pipeline_ : This allows the running of the processing pipeline on multiple detectors for a given observation.  It harnesses _photometrus stack_ in a general setup.
* _photometrus stack_ : This is the original script that runs full processing on a single chip.  It has many knobs left over from early development, but for nearly all use-cases just use _pipeline_.
* _photometrus photometry_ : This allows the running of photometric analysis on the stacked images generated from the pipeline.  It harnesses _photometrus single_photometry_ in a general setup.
