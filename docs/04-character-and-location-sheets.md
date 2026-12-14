# 4. Character and location sheets

Consistency is the hardest part of AI series production. Faces drift, outfits change and rooms rearrange between shots. Reference sheets fix this.

## Characters

1. **Lock the face to the series look.** Generate the face reference with the series' lighting, color grade and film texture, so every later shot matches.
2. **Make separate references** for the outfit and for props or jewelry close-ups.
3. **Name files strictly,** for example:
   - `Name_face`
   - `Name_outfit`
   - `Name_before`
   - `Name_after`
4. **Build one master sheet** on a plain **gray** background (not white or black). Include full-body front, back and side views plus face close-ups. A common layout is six panels. Label sides as **viewer-left** and **viewer-right** to avoid confusion.
5. **Erase the face on the full-body front view,** so identity comes only from the face close-up. This stops the generator from blending two slightly different faces.
6. **Make story-state variants** (before and after: injured, older, changed clothes) by editing the master sheet, not by generating from scratch.
7. **Generate extras as one group image,** not individual sheets.

See [templates/character-sheet-checklist.md](../templates/character-sheet-checklist.md).

## Locations

1. **Generate one master set image** from a three-quarter angle that shows **every blocking zone** in one frame.
2. **Add detail views** of key zones, taken from the master set.
3. **For brief secondary locations,** pass the master set as a style reference and describe the new space, instead of building a new set. This keeps the world visually consistent.

## Realism

Ask for:

- Real skin with pores and slight asymmetry
- Worn, lived-in clothes and props
- Natural, imperfect lighting

Avoid glossy, perfect, plastic looks.

## Voice

1. **Describe accents by how the sounds are physically made,** never just a label like "French accent". For example, describe which sounds change and how.
2. **Keep one locked voice description per character** and paste it into every scene prompt.
3. **Where the tool accepts it, attach a 2 to 3 second audio reference** of the voice.
4. **Clone only voices you have permission to use.**
