The single_GE example. There are two examples in this folder. The first is a completeness study. It examines the effect on completeness of changing the selected HKLs in a systematic way The second is grain refinement. In the example, we conduct a sequence of grain refinements, each using the previous result as an initial guess.

These examples illustrate the following features of hexrd:
* HKL selection
* Repeated grain fitting
* Multiple Config documents

## Completeness Study
To run the completeness study:
```
hexrd fit-grains cstudy.yml
```
## Grain Refinement