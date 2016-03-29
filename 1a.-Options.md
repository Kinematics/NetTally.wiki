##Program Options

There are times when the default behavior of the program doesn't quite work right.  There are a variety of options available to correct issues in parsing and output.  These are accessible via the `Global Options` and `Quest Options` buttons.

For all cases, after an option has been changed, the tally needs to be re-run in order for that new setting to take effect.

##Global Options

Global options change program behavior for all quests.  Hitting the `Reset All` button in this window will return all values to their defaults.

###General
####Allow Ranked Votes

`Allow Ranked Votes` is a flag for whether [ranked votes](https://github.com/Kinematics/NetTally/wiki/2.-Writing-Votes#ranked-votes) are allowed to be tallied.  They are allowed by default, but may be turned off if they somehow interfere with a tally.

###Formatting
####Allow Vote Label Plan Names
One of the methods of defining [plans](https://github.com/Kinematics/NetTally/wiki/2.-Writing-Votes#plans) is to label the very first line of the vote with a plan name.  For example:

```
[x] Plan squee
[x] Squeeeee
```

This form of naming plans can occasionally cause problems, because there's no explicit content for the plan (additional lines [indented](https://github.com/Kinematics/NetTally/wiki/2.-Writing-Votes#prefix) underneath the main plan naming line)

Turning this option off will mean that such plans will not be created, and the label line will be treated as just another line in the vote.

####Ignore Whitespace & Punctuation
By default, the program ignores whitespace and punctuation differences in a number of areas of the program.  For example, `[x] Yes.` and `[x]Yes` would be treated as the same vote.

However, sometimes the difference in punctuation matters.  For example, `[x] Smile politely` and `[x] Smile "politely"` imply two different things, and should not be merged together.

If you need to ensure that such punctuation differences are retained as separate, turn off this flag.

####Disable Proxy Votes

[Proxy votes](https://github.com/Kinematics/NetTally/wiki/2.-Writing-Votes#proxy-votes) allow a voter to reference another user by name, and import that user's vote into their own.  Essentially, they vote for whatever the other user voted for.

In some cases this can cause problems, most notably when there's another user who is voting whose name matches one of the things being voted for.  For example, `[x] Valor`, when there's another user in the thread named 'Valor'.

Disabling proxy votes means that anyone who voted `[x] Valor` does not have Valor's vote imported into their own.  However it also means that all the *other* proxy votes in the thread are not imported, either.  Manual merges will be necessary in the [[Manage Votes|3.-Managing-Votes]] window to clean things up.

####Ignore Spoilers
When tallying a thread, the program normally looks inside any spoiler blocks as part of collecting each post's text.  Sometimes votes are placed inside spoilers in order to save space.  However there are also times when information inside spoilers will interfere with a tally.

Turning this flag on will cause the program to ignore all spoilers when constructing the text of each post.

####Trim Extended Vote Descriptions

This option will cause vote lines that have a large portion of their content after a colon/hyphen/dash to drop the longer portion so that the initial segment is all that gets tallied.

For example:

```
[x] A treaty on ethics: Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

Will be reduced to just:

```
[x] A treaty on ethics
```

There are various rules to ensure an appropriate cutoff point is selected, such as ignoring any such separators inside parentheses, and that the separator cannot be more than 30% into the full text length.  It's somewhat experimental, but it should generally help keep such votes in a more readable state in the final tally.

###Output
####Always Use Full Spoilers
Among the possible output options under [display mode](https://github.com/Kinematics/NetTally/wiki/1.-Program-Usage#display-mode) is `Spoiler All`, which places spoilers around the entire contents of the tally output.  Sometimes, however, you want to use a different display mode, but still place the entire output inside spoilers.

Turning on this flag will cause spoilers to always be generated surrounding the full text of the entire output, regardless of display mode.

###Misc
####Debug Mode
Activating debug mode will only last until the next time the program is restarted.  It will always reset to false on startup.

When active, debug mode will store the author name with the post ID attached to it, for each post.  That is, the author of each post will be considered "username_12345" instead of just "username".  This ensures that the author of every single post is considered unique, even if it's the same author posting multiple times.  It also means that the restriction preventing anything posted by the thread author from being tallied is lifted.

Note that proxy votes will not properly link to an original post if they are written as "username".  They need to use the exact username + post ID to link to a specific other post.

##Quest Options

Quest options change program behavior only for the specific quest they are associated with.

###Posts per page

You may specify the number of posts that are listed on each page of a forum thread.  The program has default values that it uses, but some forums may use a different default.  Sufficient Velocity and SpaceBattles both use a default of 25 posts per page, and Quesionable Questing uses 30 posts per page.  All other XenForo-based forums default to 25, and all vBulletin-based forums default to 20.

Some forums also allow a user to set their own preferred number of posts per page, but that shouldn't be relevant unless you've modified the program to add a cookie to allow you to get into restricted forums.  Normally the program requests pages as an anonymous user, which means it should get the forum default values.

In any case, the program allows you to set a value for each quest for a number of posts per page between 5 and 50, in increments of 5.  Adjust the value as needed.

###Custom Threadmark Filters

XenForo forums have the option to use threadmarks for bookmarking posts within their threads.  These threadmarks are used to find the most recent update post, and start tallying after that point, if the option is checked. However not all threadmarks are actual updates, and these secondary threadmarks can cause the program to find the wrong post to start tallying from.

By default, the program ignores threadmarks with the word "omake" in the title.  An omake would be a user-created side-story, and wouldn't be the starting point for a vote tally.  Some authors also add additional non-story posts, such as for clarifying rules, providing revealed information, and various other miscellany. In order to ignore those threadmarks when searching for the starting point of the tally, you may specify a custom set of words that the program will use to flag a threadmark as 'ignored'.

The custom filter should be entered as a comma-separated list of terms that indicate a threadmark should be ignored.

For example, if the thread author creates threadmarks with "(info)" in their title to designate posts with story information that are not part of the update cycle, you could enter a custom threadmark filter of `omake, (info)` so that those "(info)" posts (as well as omake posts) are ignored during search.