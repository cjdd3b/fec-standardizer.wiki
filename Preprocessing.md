Preprocessing steps go here

## Importing the data

**Relevant code**: BLAH

Not a lot special going on here. Just a couple things worth remembering:

First, we're using Sunlight Labs' [name-cleaver project](https://github.com/sunlightlabs/name-cleaver) to parse contributor names into first, middle, last, suffix, etc. It's a great tool, but a huge chunk of our work going forward will also be based on its performance, so it should be tested thoroughly on any new input data before it is used for other applications. If it doesn't work properly, nothing in this entire workflow will.

And second, a quick optimization point. We're using Django's ORM to handle the data loading, which means you should always be mindful of transaction management. In this case, we use the [bulk_insert method](https://docs.djangoproject.com/en/dev/releases/1.4/#model-objects-bulk-create-in-the-orm) to insert records 5,000 at a time, meaning the whole import takes only a couple minutes to complete. Later we'll use [manual transaction management](https://docs.djangoproject.com/en/dev/topics/db/transactions/?from=olddocs) for the same reason. Don't under any circumstances try to save each record one at a time as you import them. You will be waiting a very long time.

When this process is finished, you can think of our entire campaign contribution dataset as a universe that looks like this (ignore the axis labels):

![All campaign contributions](https://f.cloud.github.com/assets/947791/72274/5011d5a6-600b-11e2-8520-e0a879918d32.png)

## Breaking down the problem space

**Relevant code**: BLAH

Now at this point, if we had access to a massively powerful supercomputer, we could naively compare every contribution against every other contribution in true O(n^2) style in order to link the ones that seem to come from the same person. But even for our relatively small 100,000-record dataset, that would require 10 billion individual comparisons. We can be more efficient than that.

![All contributions blocked](https://f.cloud.github.com/assets/947791/72308/a7e5c82c-600c-11e2-90ea-b1dd1019c3d4.png)