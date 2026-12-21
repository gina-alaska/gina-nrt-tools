# Fetching
This directory includes sample scripts for fetching data from GINA's NRT system. 
 - [mirror_products.sh](./mirror_products.sh) provides a template for retrieving data from a unix command line.
 - [mirror_products_test.sh](./mirror_products_test.sh) provides a template for retrieving data from the GINA test stack.
 - [gina_nrt_fetch.py](./gina_nrt_fetch.py) provides similar functionality to mirror_products in python, with additional filtering options. Optionally accesses test stack with the --test-stack flag.

# Note:  GINA's NRT system has some access controls in place. 
Users of GINA's NRT data have two options: 
* Provide GINA your network addresses to have them whitelisted
  * Please verify the address; the easiest way to do this is using [The AWS IP Servce](https://checkip.amazonaws.com/) using curl from the server that will be pulling data.
    * From the server, run this command to get the public ip:
    ```
    user@example$ curl checkip.amazonaws.com
    123.66.66.13
    ```
    In this case, the public IP would be *123.66.66.13*
* Contact GINA to obtain credentials for GINA's NRT system
   * The credentials can be used from any network address, and are a great solution if the address changes or is hard to obtain. 

## If credentials are used, we suggest using a [netrc file](https://everything.curl.dev/usingcurl/netrc.html)
Here is a basic template Netrc file, place it in "~/.netrc"
```
machine nrt-status.gina.alaska.edu
login XXXX
password XXXX
```
The example scripts provided here will use a netrc file if one exists to access GINA's NRT system.  

# Scripts

See sections below for further details on these two scripts. These scripts should be considered templates and are not intended to have fully developed error handling.

Dropdown options can be viewed at http://nrt-status.gina.alaska.edu/products to determine available parameters. Parameters may change over time with updates, such as the addition of new satellite retrievals.

 - [getGINAsat.py](./getGINAsat.py) & [getLatestSat_GINA.sh](./getLatestSat_GINA.sh) - Documention can be found in [README.getGINAsat](./README.getGINAsat).

## mirror_products.sh
- This script is intended to provide an easy way to retrieve data from GINA's NRT processing system in a scripted manner.  It is intended to be used on a modern linux box, but should work on most unix based systems.
- This script is intended to be run on a directory at a fixed interval - it will pull data matching the arguements (see below),  and skip any data that was previously downloaded. 
- It can be used as a starting point for a custom script if it does not meet the users needs. 
- It has these options (from ./mirror_products.sh -h ):
```
OPTIONS:
 -h   Show this message
 -s   Fetch data for SATELLITE
 -i   Fetch data for SENSOR
 -f   Fetch data for FACILITY
 -p   Fetch data for PROCESSING_LEVEL
 -n   Namespace the data (Place in sub-directorys for each pass)
 -o   Path to write data to (Default: .)
```
A few notes on the arguments:
* Satellite (-s)
  * examples: noaa21, metop-c
* Sensor (-i) 
  - examples: viirs, avhrr
* Facility( -f ) 
  - we recommend users __do not__ specify a facility as satellite passes may be recieved at different facilities depending on priorites.
* Processing level (-p) 
  - most users are interested in level1 data (level1) or geotiff data (geotiff_l2). Contact us at support@gina.alaska.edu if other datasets are needed and we can offer advice.
* namespace (-n)
  - this option places each "pass" in it's own directory - this is useful if a pass is taken at two sites, and the different sites will end up in seperate directories.  Without this option the files are all placed inside the path specified in the "-o" option. 


## Examples

* To fetch all the recient GeoTiff data that goes into Feeder, with different "passes" in their own subdirectories:
```
 ./mirror_products.sh  -p geotiff_l2 -n -o ./test/ 
 tree test
test
├── JPSS1.20260609.212259
│   ├── noaa20.20260609.2122_DNB_adaptive.small.png
│   ├── noaa20.20260609.2122_DNB_adaptive.tif
│   ├── noaa20.20260609.2122_DNB.small.png
│   ├── noaa20.20260609.2122_DNB.tif
│   ├── noaa20.20260609.2122_I03_I02_I01.small.png
│   ├── noaa20.20260609.2122_I03_I02_I01.tif
│   ├── noaa20.20260609.2122_i03_m08_i01.small.png
│   ├── noaa20.20260609.2122_i03_m08_i01.tif
│   ├── noaa20.20260609.2122_i04_colored.small.png
│   ├── noaa20.20260609.2122_i04_colored.tif
│   ├── noaa20.20260609.2122_i04_i02_i01.small.png
│   ├── noaa20.20260609.2122_i04_i02_i01.tif
│   ├── noaa20.20260609.2122_i05_colored.small.png
│   ├── noaa20.20260609.2122_i05_colored.tif
│   ├── noaa20.20260609.2122_I05.small.png
│   ├── noaa20.20260609.2122_I05.tif
│   ├── noaa20.20260609.2122_m12_m11_m10.small.png
│   ├── noaa20.20260609.2122_m12_m11_m10.tif
│   ├── noaa20.20260609.2122_micro_physics.small.png
│   ├── noaa20.20260609.2122_micro_physics.tif
│   ├── noaa20.20260609.2122_true_color.small.png
│   └── noaa20.20260609.2122_true_color.tif
├── NPP.20260609.210420
│   ├── npp.20260609.2102_i03_m08_i01.small.png
│   ├── npp.20260609.2102_i03_m08_i01.tif
│   ├── npp.20260609.2102_i04_colored.small.png
│   ├── npp.20260609.2102_i04_colored.tif
│   ├── npp.20260609.2102_i05_colored.small.png
│   ├── npp.20260609.2102_i05_colored.tif
│   ├── npp.20260609.2102_micro_physics.small.png
│   └── npp.20260609.2102_micro_physics.tif
└── tp2026160214355.METOP-C.dat.gz
    ├── metop-c.20260609.2145_3a_2_1.small.png
    ├── metop-c.20260609.2145_3a_2_1.tif
    ├── metop-c.20260609.2145_4.small.png
    ├── metop-c.20260609.2145_4.tif
    ├── metop-c.20260609.2145_5.small.png
    └── metop-c.20260609.2145_5.tif
(snip..)
```
* To fetch all the recient L1 VIIRS data from NOAA-21:
```
./mirror_products.sh -p level1 -i viirs -s noaa21 -n -o ./test/
tree ./test/

./test/
├── JPSS2.20261103.175707
│   ├── GIMGO_j02_d20261103_t1756023_e1757252_b20635_c20261103181011084371_cspp_dev.h5
│   ├── GMODO_j02_d20261103_t1800183_e1801411_b20635_c20261103181015287210_cspp_dev.h5
│   ├── SVDNB_j02_d20261103_t1756023_e1757252_b20635_c20261103181035321326_cspp_dev.h5
│   ├── SVDNB_j02_d20261103_t1757264_e1758511_b20635_c20261103181044307596_cspp_dev.h5
│   ├── SVDNB_j02_d20261103_t1803083_e1804330_b20635_c20261103181036599669_cspp_dev.h5
│   ├── SVDNB_j02_d20261103_t1805583_e1807230_b20635_c20261103181033783898_cspp_dev.h5
│   ├── SVI01_j02_d20261103_t1758524_e1800170_b20635_c20261103181050638284_cspp_dev.h5
│   ├── SVI01_j02_d20261103_t1804342_e1805571_b20635_c20261103181033966531_cspp_dev.h5
│   ├── SVI01_j02_d20261103_t1805583_e1807230_b20635_c20261103181034002328_cspp_dev.h5
│   ├── SVI02_j02_d20261103_t1756023_e1757252_b20635_c20261103181035991642_cspp_dev.h5
│   ├── SVI02_j02_d20261103_t1805583_e1807230_b20635_c20261103181034035968_cspp_dev.h5
│   ├── SVI03_j02_d20261103_t1756023_e1757252_b20635_c20261103181036214451_cspp_dev.h5
│   ├── SVI03_j02_d20261103_t1803083_e1804330_b20635_c20261103181036866678_cspp_dev.h5
│   ├── SVI04_j02_d20261103_t1757264_e1758511_b20635_c20261103181049288465_cspp_dev.h5
│   ├── SVI04_j02_d20261103_t1803083_e1804330_b20635_c20261103181037083070_cspp_dev.h5
│   ├── SVI05_j02_d20261103_t1756023_e1757252_b20635_c20261103181036682407_cspp_dev.h5
│   ├── SVI05_j02_d20261103_t1757264_e1758511_b20635_c20261103181049515243_cspp_dev.h5
│   ├── SVI05_j02_d20261103_t1800183_e1801411_b20635_c20261103181049938347_cspp_dev.h5
│   ├── SVI05_j02_d20261103_t1801424_e1803070_b20635_c20261103181039057599_cspp_dev.h5
│   ├── SVM01_j02_d20261103_t1756023_e1757252_b20635_c20261103181036752606_cspp_dev.h5
│   ├── SVM01_j02_d20261103_t1800183_e1801411_b20635_c20261103181050013890_cspp_dev.h5
│   ├── SVM01_j02_d20261103_t1803083_e1804330_b20635_c20261103181037326989_cspp_dev.h5
│   ├── SVM01_j02_d20261103_t1805583_e1807230_b20635_c20261103181034609253_cspp_dev.h5
│   ├── SVM02_j02_d20261103_t1800183_e1801411_b20635_c20261103181050085377_cspp_dev.h5
│   ├── SVM02_j02_d20261103_t1801424_e1803070_b20635_c20261103181039201540_cspp_dev.h5
│   ├── SVM02_j02_d20261103_t1803083_e1804330_b20635_c20261103181037345033_cspp_dev.h5
│   ├── SVM03_j02_d20261103_t1757264_e1758511_b20635_c20261103181049749361_cspp_dev.h5
│   ├── SVM04_j02_d20261103_t1757264_e1758511_b20635_c20261103181049830841_cspp_dev.h5
│   ├── SVM04_j02_d20261103_t1758524_e1800170_b20635_c20261103181051873728_cspp_dev.h5
│   ├── SVM04_j02_d20261103_t1800183_e1801411_b20635_c20261103181050248628_cspp_dev.h5
│   ├── SVM05_j02_d20261103_t1801424_e1803070_b20635_c20261103181039431721_cspp_dev.h5
│   ├── SVM05_j02_d20261103_t1804342_e1805571_b20635_c20261103181034551883_cspp_dev.h5
│   ├── SVM05_j02_d20261103_t1805583_e1807230_b20635_c20261103181034692575_cspp_dev.h5
│   ├── SVM08_j02_d20261103_t1801424_e1803070_b20635_c20261103181039646662_cspp_dev.h5
│   ├── SVM09_j02_d20261103_t1804342_e1805571_b20635_c20261103181034742376_cspp_dev.h5
│   ├── SVM10_j02_d20261103_t1800183_e1801411_b20635_c20261103181050732622_cspp_dev.h5
│   ├── SVM10_j02_d20261103_t1803083_e1804330_b20635_c20261103181037649471_cspp_dev.h5
│   ├── SVM11_j02_d20261103_t1756023_e1757252_b20635_c20261103181037584482_cspp_dev.h5
│   ├── SVM11_j02_d20261103_t1757264_e1758511_b20635_c20261103181050378739_cspp_dev.h5
│   ├── SVM11_j02_d20261103_t1758524_e1800170_b20635_c20261103181052405033_cspp_dev.h5
│   ├── SVM11_j02_d20261103_t1800183_e1801411_b20635_c20261103181050805969_cspp_dev.h5
│   ├── SVM11_j02_d20261103_t1801424_e1803070_b20635_c20261103181040044545_cspp_dev.h5
│   ├── SVM11_j02_d20261103_t1803083_e1804330_b20635_c20261103181037721057_cspp_dev.h5
│   ├── SVM12_j02_d20261103_t1758524_e1800170_b20635_c20261103181052477649_cspp_dev.h5
│   ├── SVM14_j02_d20261103_t1757264_e1758511_b20635_c20261103181050592806_cspp_dev.h5
│   ├── SVM14_j02_d20261103_t1758524_e1800170_b20635_c20261103181052588986_cspp_dev.h5
│   ├── SVM15_j02_d20261103_t1758524_e1800170_b20635_c20261103181052658103_cspp_dev.h5
│   ├── SVM15_j02_d20261103_t1803083_e1804330_b20635_c20261103181037987621_cspp_dev.h5
│   ├── SVM16_j02_d20261103_t1757264_e1758511_b20635_c20261103181050752024_cspp_dev.h5
│   ├── SVM16_j02_d20261103_t1800183_e1801411_b20635_c20261103181051154867_cspp_dev.h5
│   └── SVM16_j02_d20261103_t1805583_e1807230_b20635_c20261103181035341994_cspp_dev.h5
└── JPSS2.20261103.193459
    ├── GDNBO_j02_d20261103_t1939524_e1941153_b20636_c20261103195028919815_cspp_dev.h5
    ├── GIMGO_j02_d20261103_t1934106_e1935352_b20636_c20261103195032502721_cspp_dev.h5
    ├── GITCO_j02_d20261103_t1939524_e1941153_b20636_c20261103195029482459_cspp_dev.h5
    ├── GITCO_j02_d20261103_t1942424_e1944071_b20636_c20261103195020968301_cspp_dev.h5
(snip)
```


## gina_nrt_fetch.py

This script provides the same data access as mirror_products.sh with similar parameters. Additional options exist for filtering by a wildcard or suffix, or pulling from GINA's test stack.

### Usage

```
$ python gina_nrt_fetch.py --help
usage: gina_nrt_fetch.py [-h] [-s SATELLITE [SATELLITE ...]] [-i SENSOR [SENSOR ...]] [-f FACILITY [FACILITY ...]]
                         [-p PROCESSING_LEVEL [PROCESSING_LEVEL ...]] [-n] [-o OUTPUT] [--start-date START_DATE]
                         [--end-date END_DATE] [-w WILDCARD] [-r REGEX] [--suffix SUFFIX] [--overwrite]
                         [--test-stack] [--verbose]

Fetch and download files from gina processing stack

options:
  -h, --help            show this help message and exit
  -s SATELLITE [SATELLITE ...], --satellite SATELLITE [SATELLITE ...]
                        Fetch data for SATELLITE
  -i SENSOR [SENSOR ...], --sensor SENSOR [SENSOR ...]
                        Fetch data for SENSOR
  -f FACILITY [FACILITY ...], --facility FACILITY [FACILITY ...]
                        Fetch data for FACILITY
  -p PROCESSING_LEVEL [PROCESSING_LEVEL ...], --processing-level PROCESSING_LEVEL [PROCESSING_LEVEL ...]
                        Fetch data for PROCESSING_LEVEL
  -n, --namespace       Namespace the data (Place in sub-directories for each pass)
  -o OUTPUT, --output OUTPUT
                        Path to write data to (Default: current directory)
  --start-date START_DATE
                        Start date for filtering products (YYYY-MM-DD format)
  --end-date END_DATE   End date for filtering products (YYYY-MM-DD format)
  -w WILDCARD, --wildcard WILDCARD
                        Wildcard filter for filenames (only download files containing this string)
  -r REGEX, --regex REGEX
                        Wildcard filter in valid regex format for filenames (only download files matching this
                        regex pattern)
  --suffix SUFFIX       Filter by file suffix (e.g., '.png' or 'small.png')
  --overwrite           Overwrite existing files (default: skip if file exists)
  --test-stack          Search and pull data from the GINA test stack.
  --verbose             Enable verbose logging
```

Python users can `pip install ./fetching` from the repository root to import functions into other scripts. For example, to create a list of available VIIRS Active Fire text file URLs without downloading:

```
from gina_nrt_fetch import (
    SearchParams,
    filter_by_wildcard,
    retrieve_product_list,
)
search_params = SearchParams(sensor='viirs', processing_level='fire')
products = retrieve_product_list(search_params)
txt_products = filter_by_wildcard(products, '.txt')
```