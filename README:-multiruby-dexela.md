# Multiruby Dexelas

This example is about calibrating detector parameters using known a small number of crystals with known orientations.

The data set has three ruby crystals. 

## Images

A rotation series of 1,440 increments of 0.25 degrees was done using two Dexela 2923 detectors. 
The images were processed to remove background noise and saved a sparse matrices in frame-cache format.
There are two sets of images, one with an imageseries for each of the two detectors, 
and another treating each detector as four subpanels, giving a total of eight imageseries. 

## Configuration Files
The instrument files are:
* [dexelas_id3a_20200130.yml](https://github.com/donald-e-boyce/examples/blob/master/NIST_ruby/multiruby_dexelas/include/dexelas_id3a_20200130.yml): instrument config file for the _monolithic_ case, i.e. the case in which each detector is treated in its entirety
* [dexelas_id3a_20200130_distorted.yml](https://github.com/donald-e-boyce/examples/blob/master/NIST_ruby/multiruby_dexelas/include/dexelas_id3a_20200130_distorted.yml): also the monolithic case, but with distortion parameters specified
* [dexelas_id3a_20200130_comp.yml](https://github.com/donald-e-boyce/examples/blob/master/NIST_ruby/multiruby_dexelas/include/dexelas_id3a_20200130_comp.yml): config file for the _composite_ case, the case in which each detector is treated as four subpanels, making a total of eight detector panels

The other configuration files include parameters for materials, images, and inputs for _find-orientations_ and _fit-grains_.
## Running
### Command Line
We start by running `find-orientations`. For the monolithic case without distortion, run: 
```
hexrd find-orientations mruby_config_monolithic.yml
```
In the case above, we changed the analysis name to `mruby_monolithic`, and the selected material is `ruby`. This produces the following outputs:
* a log file: `find-orientations_mruby_monolithic_ruby.log`
* accepted orientations file: `accepted_orientations_mruby_monolithic_ruby.dat`
* scored orientations:  `scored_orientations_mruby_monolithic_ruby.npz`
* the eta-omega maps: `mruby_monolithic_ruby_eta-ome_maps.npz`
* a folder: `mruby_monolithic`, containing a single `grains.out` file with orientations for the accepted 

Run fit-grains followed by script calibrate_instrument_from_rotation_series.py
Start by running find-orientations and fit-grains using the current instrument. For example, with 

### GUI
## Results


