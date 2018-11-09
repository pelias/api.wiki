Put simply, there are three strategies we can use for autocomplete:
- **strict** matching autocomplete (as per Photon "search-as-you-type")
- **loose** matching autocomplete (how we used to do it 3 years ago)
- a **hybrid** approach (what you see on production now)

### strict

the `strict` matching considers every token as **complete**.

"search-as-you-type" is actually a great description of this, it is essentially performing a search query on each keypress.

`has(D) OR has(Street)`

in Pelias this can be accomplished by querying the `phrase.default` index.

the issue with strict is that it overly penalizes partially matching tokens in favour of exact matches, this is particularly evident with single-tokens inputs.

example: http://photon.komoot.de/

### loose

the `loose` matching considers every token as **incomplete**, this is the default behaviour when using an ngrams index.

"bag-o-words" is a good description for this, it compares every token in the input to every token in the index.

the issue with this approach is that some completed tokens are matched as if they were incomplete.

A contrived example is a query such as 'D Street' matching a huge amount of hits due to returning a set which includes all matches with a token starting with `D`.

`has(D*) OR has(Street*)`

A less contrived example is searching "Clay Av" and getting results for "Clayton Avenue".

in Pelias this can be accomplished by querying the `name.default` index.

This approach suffers poor performance, and also tends to have a lot of 'jitter' due to the large set of hits being rescored on each keypress.

### hybrid

the `hybrid` approach was something we added about around 2015, this behaviour considers the last token **incomplete** but any prior tokens as **complete**

the issues with this approach are that it can be difficult to control the balance between exact matches and partial matches. In particular, it's difficult to handle the case where the user has finished typing but we don't know it.

`has(D) OR has(Street*)`

in Pelias this can be accomplished by querying the `name.default` index for the last token and the `phrase.default` index for all prior tokens (using a phrase match query and optional slop).

the feature pull request to support hybrid is here: https://github.com/pelias/api/pull/526