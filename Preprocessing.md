Preprocessing steps go here

## Importing the data

**Relevant code**: [bin/import_data.py](https://github.com/cjdd3b/fec-standardizer/blob/master/campfin/bin/import_data.py)

The first thing we have to do is import our test data -- a random 100,000-record slice of individual donors to federal campaigns from the 2011-2012 election cycle, [as cleaned and processed by CRP](http://data.influenceexplorer.com/bulk/). Not a lot special going on with the import itself. Just a couple things worth remembering:

First, I'm using Sunlight Labs' [name-cleaver project](https://github.com/sunlightlabs/name-cleaver) to parse contributor names into first, middle, last, suffix, etc. It's a great tool, but a huge chunk of our work going forward will also be based on its performance, so it should be tested thoroughly on any new input data before it is used for other applications. If it doesn't work properly, nothing in this entire workflow will.

And second, a quick optimization point. I'm using Django's ORM to handle the data loading, which means you should always be mindful of transaction management. In this case, I use the [bulk_insert method](https://docs.djangoproject.com/en/dev/releases/1.4/#model-objects-bulk-create-in-the-orm) to insert records 5,000 at a time, meaning the whole import takes only a couple minutes to complete. Later we'll use [manual transaction management](https://docs.djangoproject.com/en/dev/topics/db/transactions/?from=olddocs) for the same reason. Don't under any circumstances try to save each record one at a time as you import them. You will be waiting a very long time.

When this process is finished, you can think of our entire campaign contribution dataset as a universe that looks like this (ignore the axis labels):

![All campaign contributions](https://f.cloud.github.com/assets/947791/72274/5011d5a6-600b-11e2-8520-e0a879918d32.png)

## Breaking down the problem space

**Relevant code**: BLAH

Now at this point, if we had access to a massively powerful supercomputer, we could naively compare every contribution against every other contribution in true O(n^2) style in order to link the ones that seem to come from the same person. But even for our relatively small 100,000-record dataset, that would require 10 billion individual comparisons. We can be more efficient than that.

One way of dealing with the problem is to break down the entire universe of campaign contributions into groups that are likely to contain matching pairs. This can make a huge difference. For example, if we break down the entire dataset into 100 different subgroups, each with 1,000 contributions, the number of comparisons we'd have to run to find potential matches would drop from 10 billion to (1,000 ^ 2) * 100, or 100 million -- still an unnecessarily huge number, but a drop of two whole orders of magnitude.

So at this point, the question becomes how best to divide up the dataset into groups that are small enough to be computationally feasible but large enough that they are likely to contain every match in the dataset. We've got a couple options, each with their own pros and cons.

The first option is the most intuitive: Break up the records by last name. Compare all the Smiths and Joneses against each other to see which ones look the same. There are 35,369 unique last name groups in our dataset, each containing an average of about 2.8 records. That end up breaking down to about 1.8 million individual comparisons -- a whole lot fewer than the 10 billion we started with. The downside is that last names can be typoed or otherwise expressed in multiple ways. At least one "Smith" in our dataset appears as "Smtih."

Another technique, known as [locality-sensitive hashing](http://en.wikipedia.org/wiki/Locality-sensitive_hashing) can mitigate that problem. The details of the algorithm are beyond the scope of this little writeup (they can be found [here](http://infolab.stanford.edu/~ullman/mmds/book.pdf) if you're interested) but essentially LSH is a linear-time algorithm that can be used for clustering similar text strings -- in this case, names. Using the parameters assigned in the script, LSH ends up returning X clusters with an average membership of Y donor names. In practice, that also leads to about 1.8 million individual comparisons. Plus, "Smith" and "Smtih" appear in the same group.

<table>
  <tr>
    <th>Grouping process</th>
    <th>No. of groups</th>
    <th>Avg. group size</th>
    <th>Total pairwise comparisons</th>
    <th>Pros</th>
    <th>Cons</th>
  </tr>
  <tr>
    <th>Last names</th>
    <td>35,369</td>
    <td>2.8</td>
    <td>1,836,445</td>
    <td>Easy to understand and explain; fast; works pretty well</td>
    <td>Susceptible to typos and variations in last name text</td>
  </tr>
  <tr>
    <th>LSH</th>
    <td>23,771</td>
    <td>1.4</td>
    <td>1,836,439</td>
    <td>Fuzzy matching deals with simple typos</td>
    <td>Harder to explain and diagnose; slower (in our implementation)</td>
  </tr>
</table>

Again, owing to my bias to keep things simple, I'll use the last names approach for the rest of this example. Last names seem to be typoed infrequently enough to be dealt with as edge cases.

It's worth pointing out that we can actually reduce the potential universe of matches even further with just one more tweak -- namely throwing out potential pairs within a last name group that are so dissimilar could never in a million years be matches. Chances are pretty strong that Johann Smith who lives in Los Angeles is not the same as Steve Smith who lives in Rhode Island, even though their last names are the same.

This is determined by calculating the [Jaccard similarity](http://en.wikipedia.org/wiki/Jaccard_index) of the 2-shingles of the first name, city and state of each potential pair. If the two strings are less than 10 percent similar, chances are they'd never be a match. This approach also has the benefit of excluding any name that only appears in the dataset once (we'll assign IDs to those later), which pares down our universe of potential matches to less than 400,000.

We use the `INITIAL_LIKELIHOOD` parameter at the top of our script to establish this cutoff.

Once the script is done running, what we've effectively done to the data is described in the image below. Rather than dealing with one massive universe of all campaign contributions, we're now looking at a bunch of smaller subsets that we'll process one at a time.

![All contributions blocked](https://f.cloud.github.com/assets/947791/72308/a7e5c82c-600c-11e2-90ea-b1dd1019c3d4.png)

## Extracting features

**Relevant code**: BLAH

The next step is to go through each of our last name groups and start looking for contributions that might be from the same person. But in order to do that, we'll first need to translate our contributions into features that a machine learning algorithm can understand.

Remember that within each subset, we want to look at each pairs of donations and determine whether they came from the same person. That means we're asking our classifier to evaluate each possible pair and determine similarity based on how the two donors involved compare.

Step one is transforming each match into a feature vector that explains all the ways each donor could be similar or different. Do they have the same first name? Middle initial? How similar are their ZIP codes? Do they have similar occupations? And so on.

The format of our feature vector will be a one-dimensional array filled with numeric values -- either booleans (1 or 0) or continuous values between 0 and 1. Each of these values will be generated by a function, which you can find in `learn/features.py`. For sake of example, let's look at this one, which checks to see whether the two donors come from the same state:

```
def same_state(c1, c2):
    match = 0
    if clean_str(c1.state) == clean_str(c2.state):
        match = 1
    return match
```

As you can see, the function returns a boolean -- 1 or 0 -- depending on whether the two donors report coming from the same state. You can imagine this would be useful to a classifier trying to distinguish between Joe Smith in Arkansas and Joe Smith in Minnesota.

In all, this project contains [15 of these features](https://github.com/cjdd3b/fec-standardizer/blob/master/campfin/learn/features.py), which draw from the parsed and unparsed name fields, city, state, zip code, occupation and employer. CRP data also comes with street addresses, which would almost certainly improve the classifier's accuracy, but we're not including them for now. The ultimate goal is to generalize this classifier to any campaign finance dataset -- local, state or federal -- and outside of federal data, addresses are often hard to come by.

Feature vectors are created and assigned to matches automatically during the grouping step. If you look in the database, you'll see they look like this: `[1, 1, 1, 1.0, 0.7142857142857143, 1, 1, 0.09090909090909091, 1, 1, 1, 1.0, 1, 1.0, 1]`. The order of the specific features is a little hard to decipher, so it's printed out whenever you run `extract_features.py` for reference.

In the next section, you'll see how our classifier puts these features to use.