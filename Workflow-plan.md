**19 Aug 22: Reduce Scan**

ImageJ and Nova; -> 2x run FITS with header; -> FITS data (+ differences); add FITS data to initial metadata CSV (using astropy table)
DB, IE, SP


**20 Aug 22: Look at NP plates to determine if they are good candidates**

All


**26 Aug 22: Initial metadata**

* Logbook stuff
* Envelope info 
* Plate markings
* Etc
RW


**26 Aug 22: FITS header/CSV**

updated FITS image header
RB


**26 Aug 22: Catalogs, FITS**

'-> number of sources; -> mag limit, PSF; add to header
RG, AS, GW


**TBD date: Astrometric Correction**

Using detailed scan, use Sextractor to get the coordinates
input Gaia DR3; correct; -> source list corrected for wiggles; -> source list uncorrected for wiggles
GW


**14 Sept 22: Photometric correction**

using Full Scan, uncorrected source list
input base transformation, specify starting parameters from FITS image 
optimize parameters using multiple runs of SExtractor
two directions: stellar or galaxy surface photometry
RUN on both uncorrected (our coords) & gaia match; -> return FWHM, add to header -> catalogs (2) 
(PROSPECTOR??)
AS, RG, IE, GW



