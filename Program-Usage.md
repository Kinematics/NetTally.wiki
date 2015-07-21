##Program Usage

####Overview

The program is designed to tally votes within a post range of a specified thread, and then compile them either piecemeal or as a whole, providing a count for each vote.

####Selecting a forum thread

The main drop-down control provides a list of forum threads that you can tally.  You can add a new thread to the list by hitting the `New` button and pasting the URL into the text box provided.  The program will clean up the URL if it contains page numbers or post anchors.  Hit `Enter` to complete the entry.

Hitting the `F2` key, or the `Edit Name` button will allow you to edit the displayed name for the specific quest thread.  The displayed name can be whatever you want, though duplicate entries can cause problems.

Hitting `F2` again, or the (now renamed) `Edit URL` button, will change the edit box to one that allows you to edit the URL of the thread directly, if needed, such as if the automatic cleanup didn't work quite right.

And finally, hitting `F2`, `Enter`, or the (now renamed again) `Finish Edit` button will end the edit process.

The `Del` button deletes the current entry in the drop-down list.

####Selecting the range of posts

Once a thread has been selected, you can set the range of post numbers to include in the tally.  

The first box is the starting post number, and must be at least 1.  

The second box is the ending post number.  If the ending post number is 0, the tally will continue to the end of the thread.

In addition, there's a checkbox for `Try Last Threadmark`.  XenForo forums have a feature known as Threadmarks that can be used to mark specific posts in a thread, as designated by the thread author.  Generally these are the 'update' posts, and any votes to be tallied will necessarily occur after that point by other users.

If the `Try Last Threadmark` checkbox is checked, NetTally will try to find the last threadmark of the thread that does not include the word "omake", and use that as the starting point for conducting the tally, running from there to the end of the thread.

If no threadmark is found, or the forum does not support threadmarks, the tally will use the numbers provided in the start and ending post text boxes, as a fallback.

####Tallying methods

Partitioning votes is a means of breaking votes up into smaller chunks, each of which is tallied separately.  There are several methods of partitioning votes: `By Line`, `By Block`, `By Task`, and `By Task/Block`.

**Partition by Line**

Partitioning by line means that every individual line in each vote is treated as its own vote entry.

Partitioning by line with also break up base plan votes into their component lines.

This is most often useful for votes where you have several choices, and the top three (for example) that are voted for will be used.  It's also useful when combined with the `Streamlined` text output for creating lines that are each marked with the number of votes for that particular line, which can then be rearranged into a more aesthetic output.

**Partition by Block**

Partitioning by block means that every top-level vote line is treated as an individual vote, and that includes all secondary lines attached to it.

Example:

    [x] Top-level line
    -[x] secondary line

The above would be considered a single vote block.

In addition, all Base Plans are always considered a single vote block, regardless of their construction.

**Partition by Task**

If votes include tasks in their formatting (eg: `[x][Task] Vote line`), partitioning by task will break votes up at the points that new tasks are defined within each vote.

**Partition by Task/Block**

Similar to partitioning by task, this will also attempt to retain certain block structure elements from within the vote.

**Allow Ranked Votes**

The `Allow Ranked Votes` checkbox flags whether you want to allow the program to tally vote lines that are marked using a number, in addition to one of one of the normally allowed values (`xX+✓✔`).

    [1] Top choice
    [2] Second choice

If so, any ranked votes will be processed in an 'instant runoff election' (using Coombs' method) in order to generate a winning entry and the top two runners-up (if any).  See the [[Writing Votes]] section for restrictions on vote formatting.


####Customizing output

**Manage Votes**

Click the `Manage Votes...` button to open the Manage Votes window once you have run a tally.

The window provides two sets of lists. Each of the top list boxes is a list of the currently tallied votes, and the list boxes below them provide the list of voters for the vote that is currently selected in list box above it.

When you close the Merge Votes window, the main window will update with the revisions.

Anything that causes a re-tally, including changing vote partitioning, will erase any choices made in the `Merge Votes` window.  Changing the display mode will not affect the merged votes, however.


Within this window you can perform a number of 'housecleaning' tasks in order to make the final tally output more meaningful.

If the vote contained ranked votes (via the `Allow Ranked Votes` option), you may switch between ranked votes and normal votes, since they are recorded and treated separately.

**Merging Votes**

Select a vote from the `From` and `To` list boxes.  As long as they are not the same vote, you may then click the arrow button between the two list boxes to merge the voters that voted for the vote on the left side into the vote selected on the right.  The merged vote will then disappear.

For ranked votes, only votes that have both the same rank and the same task are allowed to be merged.

**Merging Voters**

Select a vote from the `From` and `To` list boxes.  At the bottom of the window, where you see the voters supporting each vote, you may select a voter on the righthand side (the `To` column) and hit the arrow between the list boxes to perform a voter merge.

A voter merge applies to all voters in the lefthand box.  They are adjusted such that, rather than all the votes they previously supported, they now support all votes that are supported by the voter that was selected on the right.

This is primarily for managing partitioned votes, where the support on the lefthand side (such as using a pseudonym for a particular player) needs to be broken up into all the partitioned elements of a specific target voter.

**Deleting Votes**

If you select the same vote on both the left and righthand column, you may delete that vote from the tally entirely.  This can be used to clean up joke votes, or votes for things that don't belong in the current tally (such as a spurious vote that ended up within the selected post range).


**Display Mode**

Below the Merge Votes button is a combo box for selecting a Display Mode.

A Display Mode provides a set of rules for formatting the final displayed output.  At present, there are five display modes:

* `Normal`: The basic, original output format without modifications.
* `Spoiler Voters`: This adds a `[spoiler]` block around the voters listed in each section.  This is useful if the list of voters is relatively long, or if you want people to focus on the votes first, rather than the voters (since they'll have to manually open the spoiler to see who the voters are).
* `Spoiler All`: In addition to using spoilers around voters, this also adds a `[spoiler]` block around the entire tally.
* `Compact`: This condenses the voting results down to one-line entries, with the voters listed after the vote line in a comma-delimited list.  The number of votes for each proposal is placed in the bracket block at the start of each line.
* `Streamlined`: This condenses the voting results in the same manner as the `Compact` mode, but doesn't include any voter listing.


####Running a tally

To run a tally, simply hit the `Tally` button.

All pages loaded from the website are cached for up to 30 minutes.  When running a tally, the first and last pages will be reloaded regardless, but if a previous tally attempt has been made, all pages that were successfully loaded (even if the tally itself was not successfully completed, such as if it was cancelled) will be pulled from cache rather than reloaded from the internet.

If, for some reason, you need to ensure that fresh copies of all pages were downloaded, use the `Clear Cache` button before running the tally.

The `Cancel` button can be used to stop an in-progress tally.

The `Copy to Clipboard` button copies the contents of the tally results text box to the clipboard, for pasting into other programs, such as making a forum post with the tally summary.


####Notes on the output

The tally output includes a line in invisible text that starts with `#####`, and includes the program name and version number.  The `#####` indicates that this is a tally post, and the program will skip the post entirely if it's encountered while running the tally.

If for some reason you need to include the tally in a post that also includes actual votes or base plans, place the tally inside of a `[quote]` block, as quotes are skipped when processing each post.

Each vote includes the total number of voters that support it, just before the listing of the voters' posts.  This number does not include any Base Plan names.  A Base Plan vote by itself will list 0 supporters, but will still be shown.

The list of supporters for each vote starts with the poster who first proposed the plan, but all voters after that are listed in alphabetical order.

The total number of voters for the entire tally is listed at the bottom of the tally output.

####Debug Mode

If a file named "debug.txt" is present in the program directory at the time the program is launched, it will enable a couple debugmode options in the program.

First, it will disable the check for the thread author.  That is, the thread author's votes will be counted along with normal users'.

Second, it will save the 'author' of each vote as "username_postID", rather than just "username".  Because of that, each user's individual votes will always be considered unique, so one user can post multiple times, and the program will count each of those votes separately.  This can be useful for testing.

Note that because of the change in the author field, reference votes referring to another username will fail.