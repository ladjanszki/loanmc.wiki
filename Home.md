# The idea behind this 
This repository contains a Python code which is able to calculate the distribution of mortgage payments in case when the interest rate period is shorter than the mortgage payment period.

# How it works
* We have the information about the yield curves from the AKK website
* We fit the appropriate yield curve model
  * Diebold 2006 article has a good four parameter model for yield curves
* Now we have four parameters for every day from 1997 to 2019
  * Actually it is only three parameteres since Diebold fixes the lambda (maximum) parametere so it is not time varying
* Calculate multidimension histogram form this
  * `numpy.histogramdd()` can give me this three variable histogram
* Utilize reject sampling on the three dimensional histogram 
  * In this way MC simulation of different interest rate environments can be carried out

