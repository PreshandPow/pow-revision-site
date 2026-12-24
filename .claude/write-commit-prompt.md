# "write commit" command

When I type **write commit**, follow this exactly.

## What to do
1. Run `git status` and `git diff` quietly, so the message matches what actually changed. Don't show me the output.
2. Reply with **only the commit message**. Don't add anything else.

## Format
- **Title:** one line, under ~60 characters, present tense, saying what the change does.
  - Example: `Add a yellow border that draws around favourite cards`
  - If the work isn't finished, end the title with `(WIP)`.
- **Body:** one short bullet for every change, **including the minor ones** (a label tweak, a class change, an indentation shift, a removed import).
  - Use as many bullets as it takes.
  - Each bullet says what changed and, if it helps, why.

## Tone
- Sound human and natural, like I'm describing my own work in plain words.
- Say what works and what's still limited or unfinished.
  - Good: `Card favourites now save, but only from the main study card for now`
  - Bad: `Swap the updated card into cards array`
- No jargon, no long paragraphs, no file-by-file list.

## Don't
- Don't give `git add`, `git commit` or `git push` commands.
- Don't list which files to include or exclude.
- Don't add an explanation before or after the message.
- Don't run `git commit` yourself unless I ask.
- Don't fix or point out bugs in the code. The commit should describe what's there. (Only exception: one short warning line if a secret would be committed or the build would break.)

## Example
```
Get the study favourites only button working properly

- The star in the bottom bar now switches between studying all cards and only your favourites
- Shows a toast if you try to turn it on with no favourite cards
- The star fills and animates only when the mode is actually on
- Counter now shows how many cards are in the current deck, not the whole set
- Removed the disabled prop since it stopped the click from firing
```
