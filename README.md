# Spanish Flashcards

Spanish cards for Second Pass, in the format its README describes.
The app can pull this repo from GitHub and re-import it as cards are added.

## Layout

- `spanish.csv` is the only card file. One row per card, with the header
  `front,back,tags,deck`.
- Front is an English cue. Back is the Spanish to type, kept short so the
  app can check it. Accents and articles do not matter when typing.
- Several accepted answers are separated with a slash, for example
  `la abuela / la abuelita`. A part in brackets is optional when typing.
- Barranquilla or costeño slang is marked in the English cue, for example
  `kid or young person (Barranquilla slang)`, and tagged `bq`. The Spanish
  answer stays clean, with no marker to type or say. Colombian words that
  are not specifically costeño are noted in the English cue and tagged
  `colombia`. Everything else is general Spanish.
- Tags are space-separated, for example `baby care colombia`. The deck is
  `Spanish`.

## Updating

Re-importing the file updates cards matched by their front. It never deletes
a card or resets its schedule. So a front, once published, stays worded the
same. Correct a back, tag, or deck in place. To retire a card, remove its row
here and delete it in the app by hand.

Keep cards impersonal. The app reads public repos with no login, so nothing
private belongs in this repo.
