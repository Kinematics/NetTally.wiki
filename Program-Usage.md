##Program Usage

####Overview

The program is designed to tally votes within a post range of a specified thread, and then compile them either piecemeal or as a whole, providing a count for each vote.

####Selecting a forum thread

The main drop-down control provides a list of forum threads that you can tally.  You can add a new thread to the list by hitting the `New` button and pasting the URL into the text box provided.  The program will clean up the URL if it contains page numbers or post anchors.  Hit `Enter` to complete the entry.

Hitting the `F2` key, or the `Edit Name` button will allow you to edit the displayed name for the specific quest thread.  The displayed name can be whatever you want, though duplicate entries can cause problems.

Hitting `F2` or the (now renamed) `Edit URL` button will change the edit box to one that allows you to edit the URL of the thread directly, if needed.

And finally, hitting `F2`, `Enter`, or the (now renamed again) `Finish Edit` button will end the edit process.

The `Del` button deletes the current entry in the drop-down list.

####Selecting the range of posts

Once a thread has been selected, you can set the range of post numbers to include in the tally.  

The first box is the starting post number, and must be at least 1.  

The second box is the ending post number.  If the ending post number is 0, the tally will continue to the end of the thread.

In addition, there's a checkbox for `Try Last Threadmark`.  XenForo forums have a feature known as a threadmark that can be used to mark specific posts in a thread, as designated by the thread author.  Generally there are the 'update' posts, and any votes to be tallied will necessarily occur after that point by other users.

If the `Try Last Threadmark` checkbox is checked, NetTally will try to find the last threadmark of the thread that does not start with the word "omake", and use that as the starting point for conducting the tally, running from there to the end of the thread.

If no threadmark is found, or the forum does not support threadmarks, the tally will use the numbers provided in the start and ending post text boxes, as a fallback.

####Tallying methods

Partitioning votes is a means of breaking votes up into smaller chunks, each of which is tallied separately.  There are two methods of partitioning votes: By Line, and By Block.

Partitioning by line means that every individual line in each vote is treated as its own vote entry.  This is most often useful for votes where you have several choices, and the top three (for example) that are voted for will be used.

Partitioning by block means that every top-level vote line is treated as an individual vote, and that vote includes all secondary lines attached to it.

Example:

    [x] Top-level line
    -[x] secondary line

The above would be considered a single vote block.

In addition, all Base Plans are always considered a single vote block, regardless of their construction.



If you check the `Use Spoiler for Voters` checkbox, the tally output will place the list of all voters in a `[spoiler]` block, so that when posted on a forum the name list is not directly visible.  This is useful if the list of voters is relatively long, or if you want people to focus on the votes first, rather than the voters (since they'll have to manually open the spoiler to see who the voters are).

####Running a tally

To run a tally, simply hit the `Tally` button.

All pages loaded from the website are cached for up to 30 minutes.  When running a tally, the first and last pages will be reloaded regardless, but if a previous tally attempt has been made, all pages that were successfully loaded (even if the tally itself was not successfully completed, such as if it was cancelled) will be pulled from cache rather than reloaded from the internet.

If, for some reason, you need to ensure that fresh copies of all pages were downloaded, use the `Clear Cache` button before running the tally.

The `Cancel` button can be used to stop a tally mid-run.

The `Copy to Clipboard` button copies the contents of the tally results text box to the clipboard, for pasting into other programs, such as making a forum post with the tally summary.


####Modifying the tally (Merging votes)

Click the `Merge Votes` button to open the Merge Votes window once you have run a tally.

The window provides two sets of lists. Each of the top list boxes is a list of the currently tallied votes, and the list boxes below them provide the list of voters for the vote that is currently selected in the top list box.

The voter list boxes are purely informative, and are solely there as an aid for choosing votes.

Select a vote from the `From` and `To` list boxes.  As long as they are not the same vote, you may then click the arrow button between the two list boxes to merge the voters that voted for the vote on the left side into the vote selected on the right side.  The merged vote will then disappear.

Do this as often as necessary to merge together votes that should be treated as 'the same'.  When you close the Merge Votes window, the main window will update with the revisions.

Rerunning the tally, or changing the partitioning method, will reset any merging that was done, and you will need to redo any merges.  Changing the option of whether to spoiler the list of voters, however, will leave the merged versions of the votes in place.


####Notes on the output

The tally output includes a line in invisible text that starts with `#####`, and includes the program name and version number.  The `#####` indicates that this is a tally post, and the program will skip the post entirely if it's encountered while running the tally.

If for some reason you need to include the tally in a post that also includes actual votes or base plans, place the tally inside of a `[quote]` block, as quotes are skipped when processing each post.

Each vote includes the total number of voters that support it, just before the listing of the voters' posts.  This number does not include any Base Plan names.  A Base Plan vote by itself will list 0 supporters, but will still be shown.

The list of supporters for each vote starts with the poster who first proposed the plan, but all voters after that are listed in alphabetical order.

The total number of voters for the entire tally is listed at the bottom of the tally output.