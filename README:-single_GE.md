This example uses several scans for a single ruby crystal.
There are two YAML config files available to run.
The first is a completeness study, `cstudy.yml`.
It examines the effect on completeness of changing the selected HKLs in a systematic way.
The second shows multiple scans on the same grain. 
There are six different imageseries files for the scans, and each is used to fit the grain.

These examples illustrate the following features of hexrd:
* **HKL selection**. For the command line, the `dmin` parameter is set in the _material_ section of the config file;
it's value is a cutoff for the lattice spacing, and it determines how many HKLs are available.
Also in the material section is the `min_sfac_ratio` parameter; it sets a lower limit on the structure factor.
It's value is a proportion of the largest structure factor. So a value of 0.05 would eliminate (mark as inactive) 
any HKL with a structure factor less than 5% of the maximum structure factor. 
The third option is the parameter `tth_max`, which sets the maximum value of two theta and is in the _fit-grains_ section of the config file. 
It's values can be
_true_, _false_, or a positive value; if value is _true_, then the value is set to the largest two theta on the detector.
**Currently, if the value of not _false_, this overrides the structure factor parameter.**
**Since you can get the same effect using the `dmin` parameter, we recommend setting the _tth_max_ parameter to _false_.**

* **Multiple Config documents**.
This is a feature of the command line interface. If there are multiple documents in the config file, they are read in sequence, and each subsequent document provides updates to the previous one. In that way, all of the required parameters are in the first document, and for subsequent documents you only have to specify values that are different.

## Completeness Study
In the completeness study, we vary both the `dmin` (minimum lattice spacing) parameter and the `sfac` parameter (structure factor).
We vary the `dmin` parameter for values 0.75 (all HKLs), 0.8 (all rings that are entirely on the detector), 1.0, 1.5 and 1.6 (excluding all rings except the six used for indexing).

The data is for a single ruby crystal. 

To run the completeness study:
```
mkdir cstudy
hexrd fit-grains cstudy.yml
```
The completeness results are shown in the table below.
Even including all rings, we get a completeness of over 94%. 
Increasing the structure factor cutoff, we get over 99% completeness at 1% cutoff and quickly get to 100%.
Finally, for the highest values of `dmin` (1.6), the fitting essentially fails because we don't enough rings
to fit all the grain data.

```
  |        |   d=0.75 |    d=0.8 |    d=1.0 |   d=1.50 |    d=1.6 |
  |--------+----------+----------+----------+----------+----------|
  | sf=0%  | 0.946759 | 0.959893 | 0.971429 | 1.000000 | 0.906250 |
  | sf=1%  | 0.996552 | 0.996032 | 1.000000 | 1.000000 | 0.906250 |
  | sf=5%  | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 0.296296 |
  | sf=10% | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 0.296296 |
```
## Multiple Scans
To run this example:
```
mkdir ruby
hexrd fit-grains ruby-config.yml
```


