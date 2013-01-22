In the last section, we used a Random Forest classifier to run through every last-name subset of our campaign finance data in order to link contributions that looked like they came from the same person, like this:

IMAGE

In this step, we'll go through each of those clusters and identify their connected components -- which represent individual donors -- mark them with unique IDs and evaluate the results.

## Finding connected components