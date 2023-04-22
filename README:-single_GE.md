****The single_GE example. There are two examples in this folder. The first is a completeness study. It examines the effect on completeness of changing the selected HKLs in a systematic way The second is grain refinement. In the example, we conduct a sequence of grain refinements, each using the previous result as an initial guess.

These examples illustrate the following features of hexrd:
* **HKL selection**. considerations: full ring on panel, high structure factor (or powder intensity if appropriate), more rings take longer.
Choices based on `dmin`, sets the number of HKLs on instantiation of the materials. whereas other parameter set _exclusions_, i.e. HKLs are marked inactive. Also number of HKLs--more takes more time.
* **Multiple Config documents**.
This is a feature of the command line interface. If there are multiple documents in the config file, they are read in sequence, and each document is updates the previous one. In that way, all of the required parameters are in the first document, and for subsequent documents you only have to specify values that are different.

## Completeness Study
In the completeness study, we vary both the `dmin` (minimum lattice spacing) parameter and the `sfac` parameter (structure factor).
We vary the `dmin` parameter for values 0.75 (all HKLs), 0.8 (all rings that are entirely on the detector), 1.0, 1.5 and 1.6 (excluding all rings except the six used to find orientations.

The data is for a single ruby crystal. 

To run the completeness study:
```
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
## Grain Refinement
