Like most journalists who have covered politics, I've always had a love/hate relationship with campaign finance data. It's great because it's one of the best tools we've got for tracking the influence of money in politics. But it's also a huge headache: the data is dirty, unstandardized and often incomplete. Even answering a question as simple as "How much did Bob Perry give to Republicans in 2012?" can lead to days-long odysseys of data querying and cleaning.

That's because almost every database of campaign contributions under the sun is organized in the least helpful way possible: by contribution, rather than donor. If you want to look up all of Bob Perry's contributions, you need to know all the ways his name might be spelled (or typoed); you need to know all the addresses he might have filed contributions from; you need to know that Bob Perry the homebuilder from Texas is different from Bob Perry the finance executive from New York. The data would be so much better, so much more useful, if Bob Perry was a canonical figure, whose donations were grouped together and could be tracked over time.

That's what this experiment is trying to do.

For years now, organizations like the [Center for Responsive Politics](http://www.opensecrets.org), the [National Institute on Money in State Politics](http://www.followthemoney.org), the [Sunlight Foundation](http://www.sunlightfoundation.com) have been standardizing donor names using a combination of automated analysis and human review. It's been an amazing service, and one I've used many times, but it's also made me wonder: Could machine learning accurately make the same judgments? Could we model the intuition of these expert standardizers and generalize it to any campaign finance dataset -- federal, state or local?

The short answer is yes. And this writeup will show you how it's done.

## Project overview

## Table of contents