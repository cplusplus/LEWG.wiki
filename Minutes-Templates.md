Please use these templates (Notice - templates are in Markdown format, so it's important to keep the specific formatting, including spaces):
* Template For [GitHub](https://github.com/cplusplus/LEWG/wiki/Minutes-Templates#github-issue-updates-page-template)
* Tepmlate For [TWiki](https://github.com/cplusplus/LEWG/wiki/Minutes-Templates#twiki-minutes-page-template)

Go over the [Formatting Highlights](https://github.com/cplusplus/LEWG/wiki/Minutes-Templates#formatting-highlights) section to get more info on the recommended format. 

## Github Issue Updates Page Template

* The GitHub summary should be shorter than the one in the minutes.
* Please make sure the GitHub summary doesn't include full minutes, as the GitHub is public.
* Keeping the summary short will allow attendees to get a brief history of the discussion prior to the meeting. 

```
## YYYY-MM-DD Library Evolution <Telecon/On-site meeting name>

LEWG discussed "[PNNNNRM](https://wg21.link/PNNNNRM): DESCRIPTION" on <telecon/meeting name> ([Full Minutes](https://wiki.edg.com/bin/view/Wg21teleconsYYYY/PXXXX#Library-Evolution-YYYY-MM-DD))

__Chair:__ 

__Champion:__ 

__Minute Taker:__


### Summary

@TODO by chair
(Please include important polls here in the following format)

__POLL:__

|SF|F|N|A|SA|
|-|-|-|-|-|
|0|0|0|0|0|

__Attendance:__ 

__# of Authors:__ 

__Author's Position:__ 

__Outcome:__ 

### Next Steps

@TODO by chair

```

## TWiki Minutes Page Template

The name of the page should be `PNNNN`.

For simultaneous discussion of multiple papers or subjects without a specific paper:
   * Include links for all relevant papers and their GitHub issues.
   * Either name the wiki page after one key paper or give it a descriptive name for the topic. 

```
---+ [[https://wg21.link/PNNNN][PNNNN]]: DESCRIPTION


<h2 id="Library-Evolution-YYYY-MM-DD">Library Evolution Telecon YYYY-MM-DD</h2>

*[[https://wg21.link/PNNNNRM][PNNNNRM]]: DESCRIPTION (notice: this should be the *specific* revision discussed)

*[[https://wg21.link/PNNNN/status][GitHub Issue]]*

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

(polls format)

__POLL:__

|SF|F|N|A|SA|
|0|0|0|0|0|

__Attendance:__ 

__# of Authors:__ 

__Author's Position:__ 

__Outcome:__ 

---+++ Zoom Chat / Mattermost

<verbatim>
TODO
</verbatim>

---+++ Chair Notes

---++++ Summary

(Please include important polls here)
@TODO by chair

---++++ Next Steps

@TODO by chair

```

## Formatting Highlights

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