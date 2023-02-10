These templates use syntax that is compatible with both TWiki and GitHub Markdown, so you can paste them to both the meeting wiki and the Github for paper tracking:

```
BAL: Each line of minutes must be separated by a blank line.

BC: Just like this!
```

```
Text within a single paragraph should all be on one line, because GitHub Markdown in issues preserves newlines.

We don't want paragraphs
to be too skinny, like
this one!
```

```
   * Lists that start with 3 spaces and use `*` to start items are recognized by both TWiki and GitHub.
```

```
__Double underscores denote bold italics text in TWiki and bold text in GitHub Markdown.__
```

## TWiki Minutes Page Template

The name of the page should be `PNNNN`.

For simultaneous discussion of multiple papers or subjects without a specific paper:
   * Include links for all relevant papers and their GitHub issues.
   * Either name the wiki page after one key paper or give it a descriptive name for the topic. 

```
---+ [[https://wg21.link/PNNNN][PNNNN]]: DESCRIPTION

<h2 id="Library-Evolution-YYYY-MM-DD">Library Evolution Telecon YYYY-MM-DD</h2>

*[[https://wg21.link/PNNNNRM][PNNNNRM]]: DESCRIPTION ([[https://wg21.link/PNNNN/status][GitHub Issue]])*

*Champion:*

*Chair:*

*Minute Taker:*

---+++ Attendees

---++++ Remote

   * TODO: Minute takers, please record this. Attendees, please help by adding yourselves.

---++++ In-Person

   * TODO: Minute takers, please record this. Attendees, please help by adding yourselves.

---+++ Minutes

TODO

---+++ Zoom Chat / Mattermost

<verbatim>
TODO
</verbatim>

---+++ Chair Notes

TODO

---+++ Summary

TODO

---+++ Next Steps

TODO
```