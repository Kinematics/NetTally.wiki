##Writing Votes

**Rules that define what are considered valid votes for the program to tally**

**Marker**

A vote line is a line of text that starts with a valid bracketed character.  Any bracketed marker that is otherwise inside a normal line of text is ignored.

Only square brackets `[]` are allowed, not parentheses, braces, angle brackets, corner brackets, or other variants  (eg: `() {} <> 「」`).

Valid bracketed characters for standard votes are:
* The character 'X' or 'x'
* The plus symbol (+)
* A checkmark (✓ or ✔)

Valid bracketed characters for ranked votes are:
* Any single digit (1-9), excluding '0'

**Prefix**

A hyphen `-` may be used before the brackets to indent a vote line, indicating that that line is a sub-element of the line above it (also called nesting).  This can be used for organizational purposes, and it also affects how votes are partitioned.

Any number of hyphen indents may be used, in any order.  For example:

    [x] The first line
    -[x] A qualifier to the first line
    --[x] A modifier to the qualifier
    [x] Another top-level line


**Task**

Following the bracketed marker, you may optionally include a 'task' contained in brackets.  For example:

    [x][Name] Rose

A task identifies a vote line that can be grouped and compared with other votes with the same task value when constructing the final tally output.

A task may be added to any line, however only the first line of a partitioned component will have its task used to identify the entire component.  

    [x][Name] Rose
    [x][Race] Hydrangea
    -[x][Element] Earth

In the above example, if the vote was not partitioned, the task would be `Name`.  If the vote was partitioned by block, you'd have `Name` and `Race` as the identified tasks, since the `Element` line would be part of the `Race` block.  If the vote was partitioned by line, all three tasks would be used for grouping.

Note that ranked votes are always partitioned by line, and that base plans are considered one entire block if the vote is partitioned by block, regardless of any other indented elements.

**Ranked Votes**

Ranked votes allow you to set a preference order for individual vote options.  These will be run through an Instant Runoff calculation using Coomb's method in order to determine the overall winning vote.

    [1] Sword
    [2] Spear

The above vote would indicate that your first preference for a weapon is a sword, but that if the sword option is eliminated, your second choice is the spear.

You may vote for multiple different rankings within the same post if you identify them by task.  For example, if you want to do rankings for both the character's weapon and their background at the same time, you might have:

    [1][Weapon] Sword
    [2][Weapon] Spear

    [1][Background] Squire
    [2][Background] Noble


####Constructions

**Valid Post formatting**

A vote is compiled line-by-line from the post.  Any line that does not qualify as a vote line is ignored, even if it occurs between other vote lines.

For example:

    Major action:
    [x] First vote line
    Minor action:
    [x] Second vote line

Will create this vote:

    [x] First vote line
    [x] Second vote line

In addition, a quote within the post will be ignored, even if it contains otherwise valid vote lines.  The tally program will include vote lines from within spoiler blocks, however.

Also, any text that has been struck through (~~like this~~) will be skipped.

**Reference Votes**

Reference votes are vote lines that refer to votes or plans that other people have made, referring to them by name (either user name or plan name, respectively). When encountered, the entirety of the original referenced vote will be substituted for the reference line.

Assuming that there is a user named Kinematics, this vote:

    [x] Kinematics

will refer to the vote that Kinematics made.  Another way of referring to that user's vote is:

    [x] Plan Kinematics

Note that these two formats behave differently.

The first version is considered a 'floating' or 'tracking' vote.  The user who voted for Kinematics will use the last vote that Kinematics entered, regardless of where that vote is in the selected post range.  While Kinematics must have submitted a vote prior to this vote, he is also free to change his mind and post new votes, and this particular reference vote will always use the latest version of any votes thus created.

The second version is considered a 'pinned' vote.  That reference is bound to the specific instance of Kinematics' vote that existed at the time this vote was posted.  If Kinematics creates a new vote later on, this one will still refer to the original.

Essentially, the first one votes for the person, and stays with whatever that person proposes.  The second version votes for the plan, and only ever refers to that specific plan.

If voting for a base plan, it works the same way, except that all references to it are effectively always pinned votes, because no new version of the base plan can be created in a later post.  Only the original ever exists.

Because of that, it also means that another person voting for

    [X] Base plan Plantations

after an original version of that base plan was already created, will simply be treated as voting for the base plan that already exists.

Multiple references can be made within the same vote.  For example:

    [x] Kinematics
    [x] Plan Plantations

will incorporate both Kinematics' vote, and the indicated base plan.

Note that those votes have to actually exist and been tallied in order for the substitution to occur.

**Base Plans**

A Base Plan is a portion of a user's post that defines a referenceable vote segment.  Its primary use is to allow different people to all vote for the same common portion of a proposal, but still apply their own specific modifications as part of a final design.

Base plans must be defined before any actual user votes, within a post. A base plan starts with `[x] Base Plan Y`, where `Y` is the name of the plan that can be used via vote referencing.  The Base Plan is comprised of all of the nested vote lines directly beneath it.

Example:

    [x] Base Plan Invade
    -[x] Setup
    -[x] Transport
    -[x] Fight

In the above, the indented lines of Setup/Transport/Fight are the actual plan, and will be used in any later votes that have a line of `[x] Plan Invade` or `[x] Invade`.  The substituted version will be promoted one nesting level, so in the above case, all lines are considered top-level `[x]` rather than `-[x]`.  It will effectively look like:

    [x] Setup
    [x] Transport
    [x] Fight

Any number of Base Plans may be created within a single post, however only up to the point where a non-Base Plan vote line is encountered (ie: a top-level vote line that does not start with `Base Plan`).  Anything beyond that is considered part of the poster's own vote.  Note that Base Plans within the post may be immediately referenced in that user's vote.

**Note:** A base plan is **not** automatically voted for by the user that proposes it.  The user must themselves actually vote for the base plan if they want to support it.  This is because the base plan will still exist even if the user that proposed the plan changes their vote at a later time.

Thus, proposing a base plan and using it within the same vote might look like:

    [x] Base Plan Invade
    -[x] Setup
    -[x] Transport
    -[x] Fight

    [x] Invade

There is no limit to the number of base plans proposed within a post, nor any requirement that the person proposing it must support it.

####Ordering

The program reads the post and processes it in a sequential order.  The order of items it looks for in a vote are:

* Base Plans.  Any number of base plans may be included in a post, but they must come before any regular voting.
* Standard votes.  Standard votes must come after base plans, and before any ranked votes.
* Ranked votes.  Ranked votes are the last item processed.

Once a standard vote is begun, the program will not accept any more base plans.  Likewise, once ranked votes have begun (assuming the checkbox to allow ranked votes is checked), the program will not accept any more standard votes.


**Markup**

Vote lines may have markup applied to them, such as bold, italics, underlines, colors, or URL links, and that markup will be preserved in the final vote.

**Special Note**

Posting vote tally results in a post will cause the program to ignore everything in that post, whether votes or base plans.  You can get around that, however, by placing the vote tally results in a `[quote]` block, as the [quote] block will be ignored before it tries to look for the vote tally marker (a line starting with #####).