# InSPIRIT - Photometrus Pipeline Instruction & Basic Usage

In this page I'll explain how both _photometrus pipeline_ and _photometrus stack_ work.  These master scripts are used to process and stack observations for PRIME.

## Using Photometrus Pipeline

This .py file extends the functionality of _photometrus stack_, or _master.py_, to all 4 detector chips, along with including the data downloading step.  Essentially, through 1 command, one is able to download and process an entire observation in a specific band, producing stacked images for each chip.

Before running this file, it's good practice to verify that your observation target has been observed in the date and filter you think it is.  You can verify by checking the ramp log at the link below:

http://www-ir.ess.sci.osaka-u.ac.jp/prime_staff/LOG/Ramp_LOG/

Simply navigate to your date and search for your field and filter.

You can run this file and see the arguments through the format:

    photometrus pipeline -h

Using the default command 'photometrus' with the keyword 'pipeline' allows utilization of _multi_master.py_.

Here is the format:

> photometrus [-h] [-parent PARENT] [-target TARGET] [-date DATE] [-band BAND] [-chip CHIP] [-no_get_files] [-no_download] [-no_shift] [-astromnet] [-removal] [-rot_val ROT_VAL] [-sky_override SKY_OVERRIDE] [-no_mflat]

### Required Arguments

The necessary positional arguments include _-target_, _-date_, and _-band_.  We will go over these now.

- _-target_ is a string that denotes the field you want to download.  In the log, this corresponds to the OBJNAME field.  This is the location on the grid your observation was taken.

- _-date_ is a string that denotes the date the observation was taken.  This tells the downloader which log file to look at.  The format of this argument is: _yyyymmdd_

- _-band_ is a 1 character string that denotes the filter of the observation you want to download.  In the log, this corresponds to the FILTER2 field (in the case of Z band, it is FILTER1).

### Optional Arguments

There are a good amount of these, so I'll list by relevancy.

- _-parent_ is an optional string that is the pathname to the parent directory where you want your ramp file folders, along with the folders for the stacked images and intermediate images, to be stored.  By default, the pipeline will automatically generate a parent directory with the format: _/PIPELINE_DEFAULT_DIR/target_date/band/_, where PIPELINE_DEFAULT_DIR is defined in _settings.py_.

- _-chip_ is an optional argument.  If you want to only download and process a single chip or a couple chips' observations, you can specify them here.  The format is comma separated, like _-chip 1,2,3,4_

- _-removal_ is an optional flag that removes most of the subdirectories after the final stacks are made, for the purposes of saving disk space.  Only the subdirectories _/parent/sky/_ & _/parent/stack_ and the files within will be preserved.

- _-no_mflat_ is an optional flag that *stops* the automatic master flat generation.  This script will, by default, try to automatically generate a master flat for the supplied date if none yet exists.  This is further explained below in **How Pipeline Works**. 

- _-sky_override_ is an optional string field where you can specify an already existing file to be used as a sky image, for the purposes of sky subtraction.  

- _-no_get_files_  is an optional flag that uses an old method of retrieving initial ramp images (through SCP). When the PRIME computer was replaced, this was replaced with a more space efficient method (retrieving direct filepaths instead of re-downloading the files) and is mostly **depreciated**.

- _-no_download_ is an optional flag to use if you already have downloaded data in the appropriate subdirectories, ex: you have initial ramp images in _/parent/C1/ , /parent/C2/ , etc._ .

- _-rot_val_ denotes the rotation offset of the telescope during the observation, but is **depreciated**.  This was previously used because PRIME images possessed an error that prevented the pipeline from correctly reading the telescope's rotation value.  Now, however, it can read the rotation value automatically so this is no longer necessary.

- _-parallel_ is an optional argument for running the processing of chips in parallel.  **This is currently in development and should not be used**

- _-no_shift_ is an optional argument which stops the usage of _photometrus astrom shift_ (_astrom_shift.py_), to improve astrometry.  This is legacy and essentially **depreciated**.

- _-astromnet_ is an optional argument for the astrometry improvement step, utilizing astrometry.net through _gen_astrometry.py_ in _master.py_ (examine the documentation for either script for more info).  This is much less consistent and slower, but more accurate when it works.  I haven't updated or tested this method in months, so it's functional status is unknown.

Now that we've gone over the arguments associated with this script, we'll go over a sample command.  Say we have observed a target in field1111 in J band only, on 06/06/2024.  To download and process that target's data, this is how this script would be used in a normal scenario.  

    photometrus pipeline -target field1111 date 20240606 -band J

## Using Photometrus Stack

_photometrus stack (master.py)_ is the original script I developed for processing and stacking PRIME data.  It has more knobs than _photometrus pipeline_, but to be honest, you're better off simply using _pipeline_.  This is because those knobs were implemented in early development, while we were ironing out settings and how to best make the pipeline work.  Currently, with the new _getfiles.py_ method of retrieving initial ramp image filepaths, you can't easily directly use _photometrus stack_.  I will, however, explain how it works below.

## How the Whole Pipeline Works

### Photometrus Pipeline

- To begin, the _-parent_ directory is generated (or specified if the directory already exists).
- Automatic master flat generation is then run.  This checks the inputted date's ramp log, determining if flat images were taken on that date.  It does this by checking the _/prime-photometry/photomitrus/mflats/_ folder.  Mflats are saved with the format: _mflat.band.date.C#.fits_, where band is the filter, date is the date taken in yyyymmdd, and C# is the chip number.  It checks this directory for a match to the inputted date, and if it finds out, it continues with the processing as normal.  If it doesn't it uses _photometrus process autoflat_ (_auto_mflat.py_) to create a new mflat and store it in the directory, regardless of the filter.  
- _getfiles.py_ is then utilized to get all filepaths associated with a specified observation's data for all 4 chips (or specific chips) to the parent directory under the subdirectories _/parent/C#_, along with the accompanying log file.
- Once the data is downloaded, _photometrus stack_ (_master.py_) is run on each chip individually, or a single chip if specified.

### Photometrus Stack

- To begin, it imports the makedirs function from _settings.py_, which creates directories to store the ramp images with astrometry, the generated sky, flat-fielded images, the processed (cropped and sky-subtracted) images, and the final stacked image.  
- Then the initial astrometry step is run.  The normal usage involves using _astromangle-new.py_ to generate quick astrometry based on the positions of the pointing and the chip edges.  This creates rough astrometry, that is usually offset by a translation on the order of 10".
- It is at this point the ramp images will be cropped accordingly and divided by the master flat specific to the filter and chip, using _flatfield.py_.
- Another command is then run that calls _gen_sky.py_, which generates a sky image based on the given sigma value.  The sky image is then subtracted from each image using _sky_sub.py_.
- Further astrometric refinement is then run, normal usage involves _astrom-shift.py_ to quickly solve for the translation offset from the initial step.
- Once each image has been processed, _astrometry.py_ is used to run sextractor and scamp to generate final astrometry for stacking purposes, through generating sextractor .cat and scamp .head files.
- Finally _stack.py_ is utilized, running swarp to co-add all the processed images into 1 final stacked image.  This image sometimes has bad astrometry at the very edges, so astrometry.net is run again on this stacked image, correcting the edge astrometry.   

## Data Products

There are many, many data products from this pipeline.  Simply enough, it is 4x the amount than a single run of _master.py_, delivering all those data products for each chip (if, of course, you ran this without the -chip optional arg).  Remember, you can save much space using the _-removal_ flag, though you won't have data products to examine if the processing goes wrong.  Below is a sample parent directory using the aforementioned example command.  Below, only the intermediate data products for C1 are shown (for the sake of space).

      ├── field1111
      │   ├── C1_astrom
      │   │   ├── **C1.ramp.new...
      │   ├── C1_FF
      │   │   ├── **C1.flat.fits...
      │   ├── C1_sub
      │   │   ├── old
      │   │   ├── **C1.sky.flat.fits...
      │   │   ├── **C1.sky.flat.cat...
      │   │   ├── **C1.sky.flat.head...
      │   ├── C2
      │   ├── C2_astrom
      │   ├── C2_FF
      │   ├── C2_sub
      │   ├── C3
      │   ├── C3_astrom
      │   ├── C3_FF
      │   ├── C3_sub
      │   ├── C4
      │   ├── C4_astrom
      │   ├── C4_FF
      │   ├── C4_sub
      │   ├── sky
      │   │   ├── sky.Open-#.12345678-12345678.C1.fits
      │   │   ├── sky.Open-#.12345678-12345678.C2.fits
      │   │   ├── sky.Open-#.12345678-12345678.C3.fits
      │   │   ├── sky.Open-#.12345678-12345678.C4.fits
      │   ├── stack
      │   │   ├── coadd.Open-#.12345678-12345678.C1.fits
      │   │   ├── coadd.Open-#.12345678-12345678.C2.fits
      │   │   ├── coadd.Open-#.12345678-12345678.C3.fits
      │   │   ├── coadd.Open-#.12345678-12345678.C4.fits
      │   │   ├── coadd.Open-#.12345678-12345678.C1.wcs
      │   │   ├── coadd.Open-#.12345678-12345678.C2.wcs
      │   │   ├── coadd.Open-#.12345678-12345678.C3.wcs
      │   │   ├── coadd.Open-#.12345678-12345678.C4.wcs
      │   │   ├── weight.Open-#.12345678-12345678.C1.fits
      │   │   ├── weight.Open-#.12345678-12345678.C2.fits
      │   │   ├── weight.Open-#.12345678-12345678.C3.fits
      │   │   ├── weight.Open-#.12345678-12345678.C4.fits
      │   ├── ramp_fit_log_2024-06-06.dat
      │   ├── ramp_fit_log_2024-06-06.clean.dat

Here is an explanation of each subdirectory:

- C1_astrom is where _astromangle_new.py_ deposits the new ramps that now have rough astrometry, hence the name '.ramp.new'.
- C1_FF is a directory which stores the flat fielded ramps.  These files have names '.flat.fits'.
- C1_sub is where the sky subtracted images are stored.  These are the 'sky.flat.fits' files.  This subdirectory is also where the _astrometry.py_ places the sextractor catalogues ('sky.flat.cat') and the scamp .head ('.sky.flat.head') files, for better astrometry when swarp is used.  The subdirectory 'old/' is created by _astrom-shift.py_ and is where the processed images w/o the improved solution are moved to (this was done to combat a disk issue on GoddardPC01, I'll probably change this in the future).  
- sky is where _gen_sky.py_ outputs the sky image.  The filename is similar to the final stacked image.
- stack is where the final co-added image for the chip is placed.  A '.wcs' file will also be there from running astrometry.net. 
