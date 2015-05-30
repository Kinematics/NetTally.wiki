####Release Notes for NetTally

1.1.0 (May 30, 2015)

* Add ability to parse votes that mark vote lines with tasks.  Tasks are text in brackets immediately following the initial vote marker.  For example: [x][Major action] Chosen major action
* Identified tasks will be grouped together in the final vote tally.
* Base plans may now optionally be followed by a colon for greater clarity.  For example: [x] Base Plan: Trade Plan
* Fixed issues with when certain buttons could be enabled, primarily for when there are no quests in the dropdown.
* Added the program's version number to the title of the main window.
* Added tooltips for all window controls.
* Disabled controls when validation errors are present.


1.0.9 (May 27, 2015)
* Add vote merging capabilities.
* Put custom plans at the top of the voter list, and highlight in bold to distinguish from normal voters.

1.0.8 (5/16/2015)
* Add a link to the Github wiki page.
* Base Plans are counted as entire blocks when partitioning a vote tally by block.
* Increase the maximum number of retries when trying to load a forum page, from 3 to 5.
* When searching for a threadmark to treat as the starting post, it now ignores any threadmarks that have a title starting with "omake" (case-insensitive).
* Fix bug where the tally would fail if there was a Base Plan in a post, but no vote.
* Fix bug where, if a threadmark was found as a starting point, it still used the explicit ending post as the end point, rather than reading to the end of the thread.

1.0.7 (5/14/2015)
* Set program license to GPL2
* Add the ability to designate a portion of a user's post as a named "Base Plan".  The named plan can be referenced in later votes just like a user's name.
* Add ability to provide a designated cookie when requesting a page.  This allows reading forum threads that require login credentials.
* Added a cookie for the Questionable Questing forums.
* Add adjustment to set the number of posts per page for a forum.  Currently still mainly hardcoded.
* Set number of posts per page to 30 for the Questionable Questing forums.
* Add a line to the tally results showing the total number of counted voters.
* Fix issue with handling https URLs.

1.0.6 (5/12/2015)
* Order the listing of votes by number of votes for each proposal.
* Fix parsing of posts so that `<span>` elements that contain non-color information still have the inner text captured.

1.0.5 (4/24/2015)
* Add a UI button for editing the thread name and URL, to provide better discovery than the `F2` key.
* Increase the timeout when loading pages from 2 seconds to 10 seconds.
* Add README file.

1.0.4 (3/17/2015)
* Retally the votes immediately (with no need for a reload) if the partition options are changed.
* Add a checkbox to put the list of voters in a `[spoiler]` block.
* Make sure the combobox listing of quests is sorted by the quest name.

1.0.3 (3/16/2015)
* Fix regex used to validate the thread name.
* Adjust how to get the last page of a thread.
* Allow implicit detection of XenForo forums.
* Implement handling of vBulletin v3/v4/v5 forums.
* Alphabetize the list of voters, aside from the first entry, who remains the initial creator of the vote.
* Lots of refactoring.

1.0.2 (3/15/2015)
* Fix issues with the configuration manager, to properly store and retrieve thread information, and upgrade between versions.
* Significant refactoring and rewriting, and unit test writing.

1.0.1 (3/12/2015)
* Significant refactoring and rewriting.

1.0.0 (3/12/2015)
* Initial non-beta release.