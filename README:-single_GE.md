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
Resulting _grains.out_ files are shown below.
* scan-0
```
# grain ID    completeness  chi^2         exp_map_c[0]             exp_map_c[1]             exp_map_c[2]             t_vec_c[0]               t_vec_c[1]               t_vec_c[2]               inv(V_s)[0,0]            inv(V_s)[1,1]            inv(V_s)[2,2]            inv(V_s)[1,2]*sqrt(2)    inv(V_s)[0,2]*sqrt(2)    inv(V_s)[0,1]*sqrt(2)    ln(V_s)[0,0]             ln(V_s)[1,1]             ln(V_s)[2,2]             ln(V_s)[1,2]             ln(V_s)[0,2]             ln(V_s)[0,1]           
0             1.000000      2.898839e-04  6.6920564605309818e-01   -9.8636827971836383e-01  7.3661340254283636e-01   3.6984603463130527e-03   1.4403089640696368e-03   -3.1295493426814866e-03  1.0001636169626134e+00   1.0001921217898209e+00   1.0001921017667663e+00   7.9790143263445385e-05   2.7416418233856374e-05   4.9229965884856450e-05   -1.6360278530582443e-04  -1.9210114013701126e-04  -1.9208153875814149e-04  -5.6408977265197070e-05  -1.9381906194547125e-05  -3.4804105400123045e-05
```
* scan-1
```
# grain ID    completeness  chi^2         exp_map_c[0]             exp_map_c[1]             exp_map_c[2]             t_vec_c[0]               t_vec_c[1]               t_vec_c[2]               inv(V_s)[0,0]            inv(V_s)[1,1]            inv(V_s)[2,2]            inv(V_s)[1,2]*sqrt(2)    inv(V_s)[0,2]*sqrt(2)    inv(V_s)[0,1]*sqrt(2)    ln(V_s)[0,0]             ln(V_s)[1,1]             ln(V_s)[2,2]             ln(V_s)[1,2]             ln(V_s)[0,2]             ln(V_s)[0,1]           
0             1.000000      7.875589e-04  6.6914252583559741e-01   -9.8634949961680374e-01  7.3669792864129180e-01   -9.9376473749930166e-02  5.3509861892408375e-02   -1.1412616644508380e-01  1.0003275016394033e+00   1.0002426307080752e+00   1.0001856800150384e+00   3.2503093055710642e-05   -6.0709517207828118e-05  -3.3565960884154065e-05  -3.2744682006784242e-04  -2.4260073251153194e-04  -1.8566159366719160e-04  -2.2977727439346197e-05  4.2916826667934153e-05   2.3727461494862556e-05 
```
* scan-2
```
# grain ID    completeness  chi^2         exp_map_c[0]             exp_map_c[1]             exp_map_c[2]             t_vec_c[0]               t_vec_c[1]               t_vec_c[2]               inv(V_s)[0,0]            inv(V_s)[1,1]            inv(V_s)[2,2]            inv(V_s)[1,2]*sqrt(2)    inv(V_s)[0,2]*sqrt(2)    inv(V_s)[0,1]*sqrt(2)    ln(V_s)[0,0]             ln(V_s)[1,1]             ln(V_s)[2,2]             ln(V_s)[1,2]             ln(V_s)[0,2]             ln(V_s)[0,1]           
0             1.000000      5.700335e-04  6.6923317418568085e-01   -9.8628532529506485e-01  7.3656054457034548e-01   -9.8829389029451306e-02  5.4403078072573365e-02   9.2512585852276466e-02   1.0003648030406429e+00   1.0002927916794677e+00   1.0001071514344204e+00   1.2716999636671139e-04   -6.6813263063992409e-05  5.3113003794949636e-05   -3.6473469593773379e-04  -2.9274407825577307e-04  -1.0714053675088156e-04  -8.9905675714734045e-05  4.7234653661670231e-05   -3.7546343953123594e-05
```
* scan-3
```
# grain ID    completeness  chi^2         exp_map_c[0]             exp_map_c[1]             exp_map_c[2]             t_vec_c[0]               t_vec_c[1]               t_vec_c[2]               inv(V_s)[0,0]            inv(V_s)[1,1]            inv(V_s)[2,2]            inv(V_s)[1,2]*sqrt(2)    inv(V_s)[0,2]*sqrt(2)    inv(V_s)[0,1]*sqrt(2)    ln(V_s)[0,0]             ln(V_s)[1,1]             ln(V_s)[2,2]             ln(V_s)[1,2]             ln(V_s)[0,2]             ln(V_s)[0,1]           
0             1.000000      6.662625e-04  6.6917576010999635e-01   -9.8645642732256478e-01  7.3666566889932539e-01   -1.4984745873113117e-01  -5.6108618866713325e-02  -1.4230715695701255e-02  1.0003382615384817e+00   1.0002900480875090e+00   1.0001269814979805e+00   -9.0991250056198306e-07  -8.9863554985639873e-05  -6.0239493693698678e-07  -3.3820232307154999e-04  -2.9000603139680501e-04  -1.2697141823819730e-04  6.4328469640772674e-07   6.3528351508751162e-05   4.2584420263178801e-07 
```
* scan-4
```
# grain ID    completeness  chi^2         exp_map_c[0]             exp_map_c[1]             exp_map_c[2]             t_vec_c[0]               t_vec_c[1]               t_vec_c[2]               inv(V_s)[0,0]            inv(V_s)[1,1]            inv(V_s)[2,2]            inv(V_s)[1,2]*sqrt(2)    inv(V_s)[0,2]*sqrt(2)    inv(V_s)[0,1]*sqrt(2)    ln(V_s)[0,0]             ln(V_s)[1,1]             ln(V_s)[2,2]             ln(V_s)[1,2]             ln(V_s)[0,2]             ln(V_s)[0,1]           
0             1.000000      5.844198e-04  6.6915988841027951e-01   -9.8641525984430722e-01  7.3667735390161893e-01   -4.7308270343868433e-02  1.6941665433002618e-02   -5.9001075011197848e-02  1.0003459570301811e+00   1.0002860791259363e+00   1.0001389008835206e+00   1.2921797649656267e-04   -5.4550028289598153e-05  4.6639622009984486e-05   -3.4589591379574435e-04  -2.8603349720467873e-04  -1.3888632123921523e-04  -9.1352132370723990e-05  3.8564852219445389e-05   -3.2970535702777823e-05
```
* scan-5
```
# grain ID    completeness  chi^2         exp_map_c[0]             exp_map_c[1]             exp_map_c[2]             t_vec_c[0]               t_vec_c[1]               t_vec_c[2]               inv(V_s)[0,0]            inv(V_s)[1,1]            inv(V_s)[2,2]            inv(V_s)[1,2]*sqrt(2)    inv(V_s)[0,2]*sqrt(2)    inv(V_s)[0,1]*sqrt(2)    ln(V_s)[0,0]             ln(V_s)[1,1]             ln(V_s)[2,2]             ln(V_s)[1,2]             ln(V_s)[0,2]             ln(V_s)[0,1]           
0             1.000000      3.497355e-04  6.6923777084134572e-01   -9.8608719616362295e-01  7.3655115513000724e-01   -1.8246314484987630e-02  1.0862773188577719e-02   -2.4311262947916856e-02  1.0002663454381968e+00   1.0002569877461407e+00   1.0003242767532357e+00   8.8010100637085409e-05   -2.6563917891180875e-05  4.5843807167736765e-05   -2.6630927307567351e-04  -2.5695226991741195e-04  -3.2422207528865030e-04  -6.2214761854348065e-05  1.8778989277539047e-05   -3.2408571036491000e-05
```