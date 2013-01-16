In the last section, we explained how we preprocessed the data -- breaking down the problem space, extracting features, and setting things up to find similar donors using a graph-based approach. This section will talk about the next step: using a simple decision tree classifier to define the edges in our graph so we can cluster them later.

## Choosing a classifier

For this particular project, all of our machine learning muscle is coming from scikit-learn -- a great Python library that saves us from having to implement any significant machine learning algorithms ourselves. It comes with all sorts of [supervised learning algorithms](http://scikit-learn.org/stable/supervised_learning.html), which means our job is to figure out which one is best for the task.

Now that we've prepped our data, the classification task is pretty straightforward. Given a pair of contributions, we want our classifier to make a simple binary choice: Are they from the same person or not? They make this determination based on the feature vectors we created earlier, which contain 15 possible dimensions on which two contributors might match: they have similar names; they come from the same ZIP code; their occupations and/or employers are similar; etc.

To make that judgment, we're going to enlist the help of five common algorithms to see which one works best. Specifically, we'll be trying decision trees, logistic regression, Gaussian naive Bayes, random forests and support vector machines. And because our dataset has way more negative examples than positive ones, we'll be using precision, recall, and their combined measure, F1, as our accuracy metric. Here's how the results break down across the entire 100,000-record example set:

<table>
  <tr>
    <th>Classifier</th>
    <th>Precision</th>
    <th>Recall</th>
    <th>F1</th>
    <th>Notes</th>
  </tr>
  <tr>
    <th>Decision Tree</th>
    <td>0.96</td>
    <td>0.97</td>
    <td>0.97</td>
    <td></td>
  </tr>
  <tr>
    <th>Logistic Regression</th>
    <td>0.95</td>
    <td>0.97</td>
    <td>0.96</td>
    <td>Using L2 regularization</td>
  </tr>
  <tr>
    <th>Gaussian Naive Bayes</th>
    <td>0.94</td>
    <td>0.98</td>
    <td>0.96</td>
    <td></td>
  </tr>
  <tr>
    <th>Support Vector Machine</th>
    <td>0.95</td>
    <td>0.96</td>
    <td>0.95</td>
    <td>Only tested on a 20,000-record set because of scaling issues</td>
  </tr>
  <tr>
    <th>Random Forest</th>
    <td>0.97</td>
    <td>0.92</td>
    <td>0.94</td>
    <td></td>
  </tr>
</table>

Most of the classifiers did pretty well, which given the straightforwardness of this task isn't all that surprising. In situations like these, I have a bias toward the approach that is simplest and easiest to explain -- in this case, decision trees or logistic regression. Seeing as how decision trees just barely had higher performance, we'll go with that to start.

## Understanding our features

Now that we've chosen our classifier, we could, if we wanted to, go back and refine our process a little bit. In testing, we used all of the 15 features we developed to train and test our decision tree -- and it did pretty well. But some features are more useful than others.

Like most of scikit-learn's classifiers, our decision tree has a built-in ability to compute the importance of input features, which lets us make some judgments about which ones to leave in and which ones to take out. Here's how the features look in our existing model:

![Feature importances](https://f.cloud.github.com/assets/947791/70151/e94b3196-5f83-11e2-8f5e-c347ed7713c2.png)

Whoa. It's pretty clear features 9 and 11 are supplying the bulk of the predictive power to this model, while the  rest are just adding some value around the edges. In this case, because of the way features are fed into the vectors, the feature numbers correspond to the order in which the feature functions appear in learn/features.py. Number 9 is matching `same_first_name` and 11 is `same_gender`. Meanwhile, four features -- `same_zip_region`, `same_city`, `same_zip_sectionalcenter` and `same_zip_cityarea` -- probably because most of the geographic information they contain is implied by the `zip_sim` function, which is also a strong contributor to the model.

Zero-valued features can usually be removed, and doing so can be a good way to optimize your code -- particularly if those features are expensive to calculate. In this case, they aren't doing any harm, so we'll leave them in for simplicity's sake.

## A quick word about match probabilities