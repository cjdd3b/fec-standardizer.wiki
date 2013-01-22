In the [last section](https://github.com/cjdd3b/fec-standardizer/wiki/Matching-donors), we used a Random Forest classifier to run through every last-name subset of our campaign finance data in order to link contributions that appeared to come from the same person. In this step, we'll go through each of those clusters and identify their connected components -- which represent individual donors -- mark them with unique IDs and evaluate the results.

Visually, we're now taking our connected contributions and turning them into donors, like this:

IMAGE

## Finding connected components