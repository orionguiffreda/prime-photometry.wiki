# InSPIRIT - Photometrus Photometry & Single_Photometry Instruction and Basic Usage

## Before using Photometry

Before using this script, make sure you already possess at least 1 co-added final image, likely created through usage of _photometrus pipeline_.  Since _photometrus photometry_ (_multiphotom.py_) and _photometrus single_photometry_ (_photometry.py_) are very similar, I will explain both here.  The former is extends the functionality of the latter in a more basic form, to be used on all detectors.  It's set up this way because I initially wrote the photometry code for just 1 chip, and I've been expanding the functionality since.  I intend in the future to have _photometrus photometry_ assimilate all the features of _single_photometry_.

## Using Photometry

Running the help command: 

    photometrus photometry -h

will present helpful text on what each argument is, though the amount of them can be daunting.  The formatting is as follows:
  
> photometrus [-h] [-stackpath STACKPATH] [-band BAND] [-chip CHIP] [-survey SURVEY] [-grb_ra GRB_RA] [-grb_dec GRB_DEC] [-grb_coordlist GRB_COORDLIST [GRB_COORDLIST ...]] [-grb_radius GRB_RADIUS]

Let us start with required arguments:

### Required Arguments

- _-stackpath_ is a string denoting the path to where the stacked images are stored.  It's usually formatted: _/parent/band/stack/_.

- _-band_ is a single character string which denotes the filter of the co-added final images.  This should be clear from the filenames of the images.  For instance, 'Open-J' is J band, so we would put 'J' for this argument.

### Optional Arguments

- _-chip_ is a field denoting which detectors you want to run photometry on.  The default behavior is all 4 detectors, but you can specify with the format _-chip 1,2,3,4_

- _-survey_ is a string which you can manually use to denote which survey will be used for photometric calibration.  The default behavior of this script is to **automatically** pick a survey from those specified below depending on the survey coverage in the area of the image.  However, if this for some reason fails or you want to compare to a specific survey, use this arg.

    Currently, there are 6 surveys supported: 2MASS, VISTA Hemisphere Survey (VHS), VIKING, Skymapper, SDSS, and UKIDSS.  VHS is a deeper survey and generally a better pick for photometry, but it is limited in area to targets in the southern hemisphere, so keep this in mind or you may get an error.  In addition, while VHS has nearly all S. hemi. coverage in J (and Ks, but PRIME doesn't have that filter), its coverage in H, Y, and Z is far less.  2MASS is all-sky, so it should be fine anywhere in J and H (though it is shallow).

    To supplement the gaps in both coverage and filters from VHS, we have the other surveys.  VIKING covers some gaps in VHS in both J and H.  Skymapper has Z band coverage in nearly all of the Southern Hemisphere, though is shallower than the equivalent VHS limiting mag in J.  SDSS is much deeper in Z, but covers less area.  Finally, UKIDSS provides Y band coverage, but only in certain areas.  The links below show coverage maps for VISTA and other surveys in each filter.  To utilize 2MASS, put '2MASS', to utilize VISTA, put 'VHS', for the others, put the exact names I mentioned earlier.

    - http://casu.ast.cam.ac.uk/vistasp/overview/
    - https://skymapper.anu.edu.au/data-release/
    - https://www.sdss4.org/science/data-release-publications
    - http://www.ukidss.org/surveys/surveys.html   

- _-exp_query_ is an optional flag that will make this script export an .ecsv file of the survey query results.  This file will contain that survey's information about any sources that were found, excluding the cropped edges.

- _-exp_query_only_ is an optional flag which will only generate the survey query results, and not complete photometry.

- _-no_plots_ is an optional flag that will **stop the generation** of many plots.  Examine the **How Photometry Works** section to see all the plots. 

- _-plots_only_ is an optional flag that you can use if photometry has already been generated once.  This will quickly generate the plots only.

### Transient-Specific Arguments

- Many times you're trying to find a specific source.  This script allows input of the RA and Dec of the GRB you wish to find, along with a search threshold diameter.  _photometry.py_ will search for a sextracted source within that area.  If it finds one, it will print information about the source to the command line, along with generating an .ecsv file with the same information.  If it finds multiple sources, it will let you know in the command line and log info for all found sources in the .ecsv.  This info includes the source's RA & Dec, calculated magnitude & error, 90% flux radius, SNR, and distance from inputted coords.  Below are the optional arguments that must be inputted when using this flag.
    - _-grb_ra_: GRB RA
    - _-grb_dec_: GRB Dec
    - _-grb_radius_: Search diameter in arcsec, default = 4"
 
- _-grb_coordlist_ is an optional flag to be used instead of specifying a single ra and dec, as explained previously.  If a user has many areas they want to search for sources in, instead of running photometry several times, they can use this field.  Input RA and DEC of each area with a comma between them, and put spaces between each pair of coordinates.  If sources are found in any of the search areas, they will be output to seperate .ecsvs.  For instance the usage for 2 search areas is below.  
    *NOTE* When using this flag, you must still specify _-grb_radius_.  Currently, only 1 thresh is supported for all search areas.   

    -coordlist 123,-45 321,-54

- _-grb_only_ is an optional flag to be used if you want to run the grb functionality again, use it with ra, dec, and radius.

Now that all of that is out of the way, here is a sample command using all the arguments:

    photometrus photometry -stackpath /../../J/stack/ -band J -chip 1,2

## Using Single_Photometry

Single_photometry has many of the same args are above, but has a couple more knobs I haven't added to the above script yet.  This script only runs on 1 stacked image per command.  Below, I will explain only arguments that haven't yet been talked about.

Running the help command: 

    photometrus single_photometry -h

will present helpful text on what each argument is, though the amount of them can be daunting.  The formatting is as follows:

> photometry.py [-h] [-filepath FILEPATH] [-band BAND] [-survey SURVEY] [-crop CROP] [-grb_only] [-grb_ra GRB_RA] [-grb_dec GRB_DEC] [-grb_radius GRB_RADIUS] [-grb_coordlist ...] [-exp_query] [-exp_query_only] [-no_plots] [-plots_only] [-keep] 

### Other Arguments

- _-filepath_ is a string that denotes the full filepath to the stacked image.  One can also simply put the filename if they are cd'd into the directory with that file.  An example is below:

  > /obs/J/stack/coadd.Open-#.12345678-12345678.C#.fits

- _-crop_ in an integer which denotes how far in pixels from the edge of the stacked image the script should crop out sources.  This is used to combat the empty edges present in stacked images, along with bad edge artifacts which would result in many false positive sources.  The default is 300 pixels.

- _-keep_ is an optional flag that will **keep** intermediate catalogs that have no use after photometry.  The default behavior is to remove these, as these are only used to generate the photometry and never again.

Now that all of that is out of the way, here is a sample command using all the arguments:

    photometrus single_photometry -filepath /../../J_Band/stack/coadd.Open-#.12345678-12345678.C#.fits -band J -crop 400 -grb_ra 221.248375 -grb_dec -60.697972 -grb_radius 2.0

## How Photometry Works

Here I will explain how the photometry scripts function, in depth.  I will first explain how _single_photometry functions.

- To begin, _single_photometry_ reads the WCS of the co-added final image, in order to find the RA and Dec at the center of the image.  In default behavior, it then runs a multi-catalog 48' box query around these coordinates using astroquery.  Specific catalogs are queried depending on the band, with number of sources limited for speed.  The catalogs are sorted by preference, so if it finds there are sources in the first catalog's query, it will decide to use that catalog.  If not, it tries the next catalog, continuing through all in the multi-catalog query.  It errors out if it cannot find any.  Catalogs are defined in _settings.py_.  One can avoid this step by manually specifying the chosen catalog.   
- Once it determines the correct catalog it then uses astroquery again to remotely run a full 48' box query for the chosen catalog (no limit on # of sources).  This will be used for crossmatching and calibration.
- Sextractor is then run on the co-added image in order to initially extract sources.  Once this catalog is generated, PSFex is run on the catalog to create a PSF model for sources in the catalog.  Then, this PSF model is run back through sextractor, performing model-fitting on sources and calculating PSF-fit magnitudes.
- Once this final sextractor catalog is generated, both it and the previous survey query catalogue have sources on the edges cropped.  The two catalogues are then crossmatched, with a crossmatch being defined as sources in both catalogues that are within ~0.6" of eachother.  _single_photometry_ prints the amount of crossmatches to the command line.
  - If you included _-exp_query_, it is at this point that the cropped survey query catalogue is saved.
- Each crossmatched source then has their sextractor calculated mags subtracted from the catalog source mags.  These offsets are used to calculate the zero point.  This is done by calculating the median and standard deviation of the offset data, excluding sources > 3&#963; from the median.
- For each source, the zero point is then added to the sextractor mags to generate the final filter mag.  The error in this mag is calculated by combining the sextractor mag error and weighted zero-point error in quadrature.  If the chosen survey was not already in AB mag (making the calibrated PRIME mags also AB), the Vega mags are converted to AB.  These mags are then written to columns and added as an addition to the sextractor columns, before being written to a new .ecsv file.  (The _VIGNET_ column is removed from the sextractor catalogue before this writing)
    - After this point, your photometry is done! If you've included grb functionality, then after this file is written, it is read back in and an attempt at a crossmatch is made using your inputted RA, Dec, and thresh.  If it finds a source within these parameters, it will give source information and write it to an .ecsv file.  If not, then it'll let you know.
- Unless you included _-no_plots_, then it will also read in the final sextractor .ecsv and the cropped survey query in order to generate the following plots (there are MANY! Many are legacy, so I plan to cut down on the number.  For the plots I think are the most relevant, check the. *Data Products* section:

    * The first plot is a magnitude comparison plot.  It plots the calculated PRIME mags and survey mags of crossmatched sources against eachother.

    * For a more in depth look, the 2nd plot is a residuals plot.  A linear fit is run on the crossmatched mag data and then residuals are calculated and plotted.  The residual plot contains useful information, such as lines representing &#963; values, fitted slope & intercept values and error, along with R<sup>2</sup> and RSS values.  A histogram version of this plot (showing density of sources) is also generated.

    * A similar mag comparison plot with the linear fit line overlaid is generated, with an alternative histogram version.  Yet another version of both the residuals and linear fit line plots are generated for remaining sources after sigma-clipping.  

    * A limiting magnitude plot is generated.  This bins all sextracted sources by 0.1 mag, from 12 to 25 mag, plotting number of sources per mag against mag.  The half-max point of this plot (the limiting mag) is printed to command line and presented in the plot.  

    * Finally, a source location plot is generated, plotting the locations of all crossmatched sources over the image.
 
## Data Products

After running this script, the main product that will be outputted will be the .ecsv file with the corrected mags and sextractor columns.  If we call the filename of the co-added image: **COADD** (just for simplicity), then the naming format of the .ecsv would be:

> COADD.fits._survey_.ecsv

Here, _survey_ is the chosen survey name.
There are several other catalogues that are outputted, including the initial sextractor catalogue, the psf model file, and the final model-fitted sextractor catalogue (look at 'How Photometry.py Works' section for more info).  The format for these files, respectively, is:

> COADD.fits.cat,
> COADD.fits.psf,
> COADD.psf.cat

We don't really utilize these catalogues once the photometry is done, the _-keep_ flag will keep these if you like.

In addition, the optional args can output more products.  In the case for _-exp_query_, the outputted query catalogue will be (where C# is the chip number):

> _survey_-C#-query.ecsv

For _-plots_, the outputted mag comparison and residual plots will be PNGS with the respective names (where NUM is the last number of the coadded image):

> * survey_C#_mag_comp_plot_NUM.png,
> * survey_C#_residual_plot_NUM.png
> * survey_C#_residual_plot_int_NUM.png
> * survey_C#_residual_plot_int_hist_NUM.png
> * survey_C#_WLS_fit_plot_NUM.png
> * survey_C#_WLS_fit_hist_plot_NUM.png
> * survey_C#_WLS_fit_3sig_plot_NUM.png
> * survey_C#_WLS_fit_3sig_hist_plot_NUM.png
> * survey_C#_lim_mag_plot_NUM.png
> * survey_C#_source_check_plot_NUM.png

Again, way too many plots for now.  To check photometry, I recommend examining the residual histogram (survey_C#_residual_plot_int_hist_NUM.png) and sigma-clipped WLS-fit histogram (survey_C#_WLS_fit_3sig_hist_plot_NUM.png) plots.

During plot generation, a table of sigma-clipped residual statistics is also generated (including means, spreads, skews, and # of sources of 1 mag bins from 10 - 22 mag), with the format:

> Resid_3-sig_Data_Band_C#_survey.csv

Finally, for grb functionality, the .ecsv with the found source's (or sources') information will be named:

> GRB-_filter_-Data-_survey_.ecsv or GRB_Multisource-_filter_-Data-_survey_.ecsv

If you use _-coordlist_ for multiple search areas, the .ecsvs will be output for each area with a found source.  

> GRB-_filter_-Data-_survey_-loc_#.ecsv or GRB_Multisource-_filter_-Data-_survey_-loc_#.ecsv

Where the loc_# is the number corresponding to the pair of coordinates you inputted.  For instance, loc_2 would correspond to the second pair you put in the command.
