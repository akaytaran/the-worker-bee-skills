# Reference set

The goal is that any shot, in any episode, can be generated from named references and still show the same people in the same places.

## Character sheets
For each character make one sheet:
- plain neutral background (flat grey works well), even light,
- three views: full body from the front, full body from the back, face close-up,
- the signature outfit from the bible.

Then make sure there is **one** clear face in the reference. If the full-body view also shows a detailed face, blur or remove it there, so the close-up is the only face the model can copy.

Avoid faces that look washed out or generic; they drift more between shots.

Variations (hair down, without glasses, a second outfit) are edits of the approved sheet, not new generations from text.

## Details
Anything the plot depends on gets its own close-up reference: a ring, a scar, a letter, a car. A crowd or a family can be one group image.

## Locations
- Generate each recurring place from a three-quarter angle, not straight on. It gives the model depth to work with when the camera moves.
- For a place used once, pass the main location as a style reference so the look stays in the same world.

## Names
Give each reference a short, fixed name (for example `MiraFace`, `MiraOutfit`, `KitchenWide`) and use exactly that name in every prompt. Record them:

| Name | What it is | File |
|---|---|---|
| … | … | … |

## Approval
Show the complete set to the person before any video is generated. Changing a face after ten shots means paying for those ten shots again.
