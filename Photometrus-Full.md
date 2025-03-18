# InSPIRIT - Photometrus Full Instruction and Basic Usage

## Before Using

I recommend reading through the README to get an understanding on how one would go about processing a given observation.  Once you've done that, we can continue!

## Using Full Pipeline

Running the help command: 

    photometrus full -h

will present helpful text on what each argument is, though the amount of them can be daunting.  The formatting is as follows:

> photometrus [-h] [-target TARGET] [-date DATE] [-band BAND] [-chip CHIP] [-no_get_files] [-no_download] [-no_shift] [-astromnet] [-removal] [-parent PARENT] [-rot_val ROT_VAL] [-sky_override SKY_OVERRIDE] [-no_mflat] [-survey SURVEY] [-grb_ra GRB_RA] [-grb_dec GRB_DEC] [-grb_coordlist GRB_COORDLIST [GRB_COORDLIST ...]] [-grb_radius GRB_RADIUS]

These are MANY (maybe too many) arguments, let's begin with the required positional arguments:

## Required Arguments

- _-target_ is a string that denotes the field you're attempting to run the pipeline on.  It should be in the PRIME logs under OBJNAME with the format _field12345_.

- _-date_ is a string denoting the date the observation was taken.

- _-band_ is a single character string denoting the filter of the observation. Ex: 'J'

These are all the required arguments to fully process an observation!  Using these 3 arguments will allow the pipeline to run in it's most general setup, delivering stacked images and photometric catalogs for all detectors.  The other args are for either transient-specific observations or are more knobs to turn for unique observations.

## Pipeline-Specific Arguments

- _-parent_ denotes a user-defined parent directory in which to place all the data products.  If not specified, it will default to a general format: _/PIPELINE_DEFAULT_DIR/field####_date/band/_.  

- _-rot_val_ **depreciated**

- _-sky_override_ is a string that allows a user to specify a filepath to an already created sky image, for the purposes of sky subtraction.

- _-no_mflat_ is an optional flag that stops the automatic master flat generation functionality.

- _-no_get_files_ is an optional flag that uses an old method of retrieving initial ramp images (through SCP).  This was replaced with a more space efficient method and is mostly depreciated.

- _-no_download_ is an optional flag to use if you _already_ have downloaded data in the appropriate subdirectories.

- _-no_shift & -astromnet_ are old methods of conducting astrometric calibration, these are essentially **depreciated**.

- _-removal_ is an optional flag that removes most of the subdirectories after the final stacks are made, for the purposes of saving disk space.

## Transient / Photometry-Specific Arguments
These arguments would be used when, for instance, there is a GRB with a small localization that was observed.  

- _-grb_ra_ denotes the RA of an observed target

- _-grb_dec_ denotes the Dec of an observed target

- _-grb_radius_ denotes the error radius of the observed target (i.e. localization)

- _-grb_coordlist_ can be used to specify multiple areas to search for an observed target in an image, with the format: _-grb_coordlist RA,Dec  RA, Dec, etc.._. You must also specify _-grb_radius_.

- _-survey_ is an optional argument if you want to specify a specific survey to be used for the photometric analysis.  The default behavior picks a survey automatically.

There is certainly much to sift through!  I **highly** recommend, if you're confused on these basic explanations of the arguments, to explore the documentation on _photometrus pipeline_ and _photometrus photometry_.  They go in-depth on arguments and how both the processing and photometry is done.