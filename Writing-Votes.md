##Writing Votes

**Rules that define what are considered valid votes for the program to tally**

**Marker**

A vote line is a line of text that starts with a valid bracketed character.  Any bracketed marker that is otherwise inside a normal line of text is ignored.

Only square brackets `[]` are allowed, not parentheses, braces, angle brackets, corner brackets, or other variants  (eg: `() {} <> 「」`).

Valid bracketed characters for standard votes are:
* The character 'X' or 'x'
* The plus symbol (+)
* A checkmark (✓ or ✔)

Valid bracketed characters for ranked votes as:
* Any single digit (1-9), excluding '0'

**Prefix**

A hyphen `-` may be used before the brackets to indent a vote line, indicating that that line is a sub-element of the line above it (also called nesting).  This can be used for organizational purposes, and it also has an effect of partitioning a vote by block.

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

Also, if a vote line has been struck through (~~like this~~), then it will be skipped.

**Reference Votes**

Reference votes are vote lines that refer to votes made prior in the thread (within the range of the tally's search).  They are made by voting for the name of the vote (with an optional prefix of the word 'plan'), where the name is either the vote author (if it's a normal vote), or the name of a plan, if it's a Base Plan vote.

When encountered, the entirety of the original referenced vote will be substituted for the reference line.  Because of this, even if the referenced vote is later changed (eg: the user who posted the initial vote posts a different vote later in the thread), the referenced lines remains intact in the vote that used them.  However if the voter whose vote was referenced deletes or strikes out their vote, the reference will fail.

Examples:

    [x] Kinematics
    [x] Plan Invade

Note that those votes have to actually exist and been tallied in order for the substitution to occur.

**Base Plans**

A Base Plan is a portion of a post's vote that starts with `[x] Base Plan Y`, where `Y` is the name of the plan that can be used via vote referencing.  The Base Plan is comprised of all of the nested vote lines directly beneath it.

Example:

    [x] Base Plan Invade
    -[x] Setup
    -[x] Transport
    -[x] Fight

In the above, the thread lines of Setup/Transport/Fight are the actual plan, and will be used in any later votes that have a line of `[x] Plan Invade` or `[x] Invade`.  The substituted version will be promoted one nesting level, so in the above case, all lines are considered top-level `[x]` rather than `-[x]`.

Any number of Base Plans may be created within a single post, however only up to the point where a non-Base Plan vote line is encountered (ie: a top-level vote line that does not start with `Base Plan`).  Anything beyond that is considered part of the poster's own vote.  Note that Base Plans within the post may be immediately referenced in that user's vote.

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