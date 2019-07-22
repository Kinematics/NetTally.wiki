Proxy votes are vote lines that refer to another vote or vote segment, defined elsewhere in the thread.  When encountered, the entirety of the original referenced vote will be substituted into the user's vote.  For example, 
```
[x] Kinematics
```
refers to the vote made by Kinematics, and will copy the entirety of his vote into the user's vote.

A given user's vote can refer to any number of proxies, in any order, in order to construct their vote out of pieces of other people's votes or proposed plans.

## User Proxies

User proxies are proxy votes specifically tied to another user.  Common usage is to vote for `[x] Username` or `[x] Plan Username`, although the latter has additional meaning with respect to [[plans]].

User proxies will track the most recent version of the vote made by the proxy target.  If that person changes their vote later in the thread, that later vote will be the one imported into the user's vote.  To prevent using any vote other than the one that exists at the time the user posts, use pinned proxies (see below).

Disabling proxy votes in the [global options](https://github.com/Kinematics/NetTally/wiki/1a.-Options#disable-proxy-votes) **only** applies to user proxies.

## Pinned Proxies

User proxies by default always refer to the latest version of any vote by that user.  Pinned proxies enforce that when User2 votes for User1, they only vote for the version of User1's plan that existed at the time of User2's post, and not any updates beyond that.

Pinned proxies are indicated by using the circumflex/caret character (`^`) prior to the name of the proxy user.  For example:

    [x] ^Kinematics

will be a proxy vote for Kinematics that is pinned to the version that existed prior to that post.  The `^` character was chosen as a sort of visual aid for indicating the post by that user 'above' the vote post.

#### Special characters
In addition to the ASCII `^`, the Unicode up arrow (`↑`) is also recognized for designating a pinned proxy.


## Plan Proxies

A plan proxy is a vote for a named plan defined elsewhere in the thread.  Plans can only ever be defined once in the thread, so that one version will always be what gets copied into the user's vote, regardless of whether it was defined before or after their post.

Referring to a named plan can be done in the same way as user proxy votes (`[x] Name of Plan` or `[x] Plan Name of Plan`), as well as `[x] Plan: Name of Plan`.

Note that, because plans can only be defined once, if a "Proposed plan X" vote is encountered after the original [proposed plan](https://github.com/Kinematics/NetTally/wiki/Plans#proposed-plans) has been defined, it will be treated as a vote for "plan X" instead (which will substitute in the original proposed plan).

The line with the plan name will be preserved when using partition modes of `None` and `By Block`.  It will not be preserved when partitioning `By Line` or `(Plans) By Block`.

## Applying voting types across proxies
Whether making a direct vote, or voting by proxy, you can apply your specific preferences to a vote.  That is, you can score or rank a proxy reference, and it will be recorded as such in the final tally.

For example, if Kinematics made the vote:

    [X] My best idea
    -[X] With a guitar

Then a user who votes:
```
[80%] Kinematics
```
would effectively be voting for:

    [80%] My best idea
    -[X] With a guitar
