These templates use syntax that is compatible with both TWiki and GitHub Markdown, so you can paste them to both the meeting wiki and the Github for paper tracking:

```
   * Lists that start with 3 spaces and use `*` to start items are recognized by both TWiki and GitHub.
```

```
__Double underscores denote bold italics text in TWiki and bold text in GitHub Markdown.__
```

## Chair Notes Template

Usage with GitHub issues and the TWiki minutes template:
   * Copy everything below the line `## PNNNNRM: DESCRIPTION` into GitHub issues.
   * Copy everything below the line `__Chair:__` into the "Chair Notes" section of the TWiki minutes template.

For simultaneous discussion of multiple papers or subjects without a specific paper:
   * Include links for all relevant papers and their GitHub issues.
   * Either name the wiki page after one key paper or give it a descriptive name for the topic.

`__SUMMARY:__` should be a few sentences summarizing the discussion.

`__OUTCOME:__` should be a summary of the consensus of the room: decisions, guidance, feedback, etc. See templates below.

```
# ISO C++ Library Evolution Telecon

*Date:* YYYY-MM-DD

*Attendance:*
   * 

## Agenda

   * Find minute taker.
   * Code of Conduct reminder.
   * Patent and IP policy reminder.
   * Meeting recording reminder.
   * Electronic polling reminder.
   * Mailing list review reminder.
   * Upcoming meeting reminder.

## PNNNNRM: DESCRIPTION

[PNNNNRM](https://wg21.link/PNNNNRM): DESCRIPTION

[2020-MM-DD Library Evolution Telecon Minutes](http://wiki.edg.com/bin/view/Wg21summer2020/PNNNN#Library-Evolution-YYYY-MM-DD)

__Chair:__ 

__Champion:__ 

__Minute Taker:__

__Start:__ YYYY-MM-DD HH:MM TIMEZONE

Does this proposal have:
   * Examples?
   * Implementation experience?
   * Usage experience?
   * Deployment experience?
   * Discussion of prior art?
   * Wording?

Pros:

Cons:

__End:__ HH:MM

__SUMMARY:__ 

__OUTCOME:__
```

## Outcome Templates

### Decline to Pursue

When this outcome is used the GitHub issue should be closed.

```
__OUTCOME: We will not pursue PNNNNRM (<FEATURE>).__
```

#### Needs Revision

When this outcome is used the GitHub issue(s) should be tagged "needs-revision".

```
__OUTCOME: Bring a revision of PNNNNRM (<FEATURE>), with the guidance below, to Library Evolution for further review.__
```

#### Forward

When this outcome is used the GitHub issue(s) should have the "LEWG" tag removed and the "GGG" tag added.

```
__OUTCOME: Library Evolution sends PNNNNRM (<FEATURE>), with the guidance below, to GGG, for SHIP.__
```