This project started with me wanting to scratch an itch.

Like most journalists who have covered politics, I've always had a love/hate relationship with campaign finance data. It's great because it's one of the best tools we've got for tracking the influence of money in politics. But it's also a huge headache: the data is dirty, unstandardized and often incomplete. Even answering a question as simple as "How much did Bob Perry give to Republicans in 2012?" could lead to days-long odysseys of data querying and cleaning.

At some point, organizations like the [Center for Responsive Politics](http://www.opensecrets.org), the [National Institute on Money in State Politics](http://www.followthemoney.org), the [Sunlight Foundation](http://www.sunlightfoundation.com) and others came on the scene, cleaned up the data, and made it a bit more user-friendly -- which was great. But their methods only apply to certain data at certain times. So I got to wondering: How hard would it be to start standardizing this data myself?

The big headache in campaign finance data cleanup is something that sounds pretty simple, but turns out to be a lot more complicated once you dig into it -- namely, finding and standardizing each of the canonical individual donors in the database. Joe Smith might be in the data as "Joe Smith," "Mr. Joseph Smith," and "Joseph I. Smith, Esq.," each with a different address and slightly different text describing their occupation and employer.

## Table of contents