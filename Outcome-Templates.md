These templates use syntax that is compatible with both TWiki and GitHub Markdown, so you can paste them to both the meeting wiki and the Github for paper tracking:

```
   * Lists that start with 3 spaces and use `*` to start items are recognized by both TWiki and GitHub.
```

```
__Double underscores denote bold italics text in TWiki and bold text in GitHub Markdown.__
```

## Outcome Templates

#### Decline to Pursue

When this outcome is used the GitHub issue should be closed, and the "scheduled-for-library-evolution" label should be removed.

```
__OUTCOME:__ We will not pursue PNNNNRM (DESCRIPTION) or this problem space.

__OUTCOME:__ We will not pursue PNNNNRM (DESCRIPTION).
```

#### Needs Revision (Non-Binding Guidance)

Use this for weaker consensus or if the polls taken were direction polls, not decision polls.

When this outcome is used the GitHub issue(s) should be labeled "needs-revision", and the "scheduled-for-library-evolution" label should be removed.

```
__OUTCOME:__ Bring a revision of PNNNNRM (DESCRIPTION), with the guidance below, to Library Evolution for further direction review.

__OUTCOME:__ Bring a revision of PNNNNRM (DESCRIPTION), with the guidance below, to Library Evolution for further design review.
```

```
__OUTCOME:__ Bring a revision of PNNNNRM (DESCRIPTION), with the guidance below, to Library Incubator for further direction review.

__OUTCOME:__ Bring a revision of PNNNNRM (DESCRIPTION), with the guidance below, to Library Incubator for further design review.
```

#### Needs Revision (Stronger Direction)

Use this when consensus was very clear and the polls taken were decision polls, not direction polls.

When this outcome is used the GitHub issue(s) should be labeled "needs-revision", and the "scheduled-for-library-evolution" label should be removed.

```
__OUTCOME:__ Revise PNNNNRM (DESCRIPTION) as follows and return to Library Evolution for further direction review:

__OUTCOME:__ Revise PNNNNRM (DESCRIPTION) as follows and return to Library Evolution for further design review:
```

```
__OUTCOME:__ Revise PNNNNRM (DESCRIPTION) as follows and return to Library Incubator for further direction review:

__OUTCOME:__ Revise PNNNNRM (DESCRIPTION) as follows and return to Library Incubator for further design review:
```


#### Forward

When this outcome is used the GitHub issue(s) should have the "LEWG" or "LEWGI" label and the "scheduled-for-library-evolution" label removed, and the "GGG" label added.

```
__OUTCOME:__ Library Evolution sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP.

__OUTCOME:__ Library Evolution sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP, classified as a focus (P0592 bucket 1 item).

__OUTCOME:__ Library Evolution sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP, classified as an improvement of an existing feature (P0592 bucket 2 item).

__OUTCOME:__ Library Evolution sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP, classified as new work (P0592 bucket 3 item).
```

```
__OUTCOME:__ Library Incubator sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP.

__OUTCOME:__ Library Incubator sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP, classified as a focus (P0592 bucket 1 item).

__OUTCOME:__ Library Incubator sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP, classified as an improvement of an existing feature (P0592 bucket 2 item).

__OUTCOME:__ Library Incubator sends PNNNNRM (DESCRIPTION), with the guidance below, to GGG, for SHIP, classified as new work (P0592 bucket 3 item).
```