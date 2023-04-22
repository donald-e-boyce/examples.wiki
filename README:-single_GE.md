****The single_GE example. There are two examples in this folder. The first is a completeness study. It examines the effect on completeness of changing the selected HKLs in a systematic way The second is grain refinement. In the example, we conduct a sequence of grain refinements, each using the previous result as an initial guess.

These examples illustrate the following features of hexrd:
* **HKL selection**. considerations: full ring on panel, high structure factor (or powder intensity if appropriate), more rings take longer.
Choices based on `dmin`, sets the number of HKLs on instantiation of the materials. whereas other parameter set _exclusions_, i.e. HKLs are marked inactive.
* **Multiple Config documents**.
This is a feature of the command line interface. If there are multiple documents in the config file, they are read in sequence, and each document is updates the previous one. In that way, all of the required parameters are in the first document, and for subsequent documents you only have to specify values that are different.

## Completeness Study
To run the completeness study:
```
hexrd fit-grains cstudy.yml
```
```
  |       |    d=1.6 |   d=1.50 |    d=1.0 |    d=0.8 |   d=0.75 |
  |-------+----------+----------+----------+----------+----------|
  | f=0%  | 0.906250 | 1.000000 | 0.971429 | 0.959893 | 0.946759 |
  | f=1%  | 0.906250 | 1.000000 | 1.000000 | 0.996032 | 0.996552 |
  | f=5%  | 0.296296 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
  | f=10% | 0.296296 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
  |       |          |          |          |          |          |
```
## Grain Refinement
