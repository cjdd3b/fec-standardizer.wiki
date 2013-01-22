In the [last section](https://github.com/cjdd3b/fec-standardizer/wiki/Matching-donors), we used a Random Forest classifier to run through every last-name subset of our campaign finance data in order to link contributions that appeared to come from the same person. In this step, we'll go through each of those clusters and identify their connected components -- which represent individual donors -- mark them with unique IDs and evaluate the results.

Visually, the plan now is to take our connected contributions and turn them into donors, like this:

![Linked contributions](https://f.cloud.github.com/assets/947791/87531/8e179fba-64c6-11e2-951b-0a4513d7b2cf.png)

## Finding connected components