At the end of the day, our process did a pretty decent job coming up with results that matched CRPs -- even sometimes finding things that the CRP data got wrong. But the question still remains: So what? What good does it do to work with campaign data at the donor level as opposed to the contribution level? Is it really worth all the trouble?

Of course it is! Here are a few examples of applications that might derive from this process at the local, state and federal levels.

## Potential applications

Recall that part of the motivation behind this project was to generalize the standardization of donor names across campaign finance datasets. The main fields in most campaign finance datasets -- local, state or federal -- look pretty much the same: donor name, recipient name, some location information, and often some info about occupation and employer. CRP does a great job cleaning up this data on the national level, and the [National Institute for Money in State Politics](http://www.followthemoney.org) does something similar for the states, but neither of them are going to be able to standardize your local city council's campaign finance records on demand. So there's one application right there.

But that still leaves a bigger question: What's the point of standardizing this stuff at all? Some of the most instructive and inspirational ideas I've heard along these lines came with a data mining contest we ran late last year. I was with the [Center for Investigative Reporting](http://www.cironline.org) at the time, and we teamed up with [IRE](http://www.ire.org) to co-host the contest with [Kaggle](http://www.kaggle.com). The point was for data scientists and other non-journalist experts to look at a set of federal campaign finance data and see what kinds of cool analyses might be performed that reporters might not think of. You can see most of the entries [here](http://www.kaggle.com/c/cir-prospect), but here are a few that stood out:

- The [winning entry](http://www.kaggle.com/c/cir-prospect/prospector#190), by Australia's own Nathaniel Ramm, proposed a tool called a behavior stability index for tracking whether and when a particular donor's giving patterns change over time.

- [Another entry](http://www.kaggle.com/c/cir-prospect/prospector#203) proposed linking donors with Wikipedia pages to enrich donor information with useful metadata. The entry also proposed looking at networks and communities of donors, which could reveal interesting patterns.

- Another proposed using statistical techniques to [detect donor coordination](http://www.kaggle.com/c/cir-prospect/prospector#196). Although the method was proposed to find illegal coordination between candidates and Super PACs, it could also be adapted to reveal donors who tend to work together, which could lead to new and interesting stories.

Common among all of those ideas is the seemingly obvious notion that political influence is accrued by individuals and institutions -- not contributions. Unless we have a clear picture of what people and groups are doing, how their behavior changes, and what they get in return, the tracking of money's relationship to politics loses a lot of its power.

Done right, looking at patterns and 

DONE RIGHT, ENABLE NEW ANALYSES, VISUALIZATIONS AND STORIES NEVER BEFORE POSSIBLE.

## Next steps

- Check bias vs. variance and recommend accordingly
- Better features, particularly ZIP code distance
- Review training data. Some CRP stuff is wrong.
- Name parser improvements: nicknames; Jrs and Srs are screwing up in some places
- Zero padding on ZIPs

That's all for now! Further work I do to generalize this method will be made available here on Github. In the mean time, if you have any thoughts or questions, I'm at chase.davis@gmail.com.