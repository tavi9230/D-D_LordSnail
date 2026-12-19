# Campaign art guide

Read `AGENTS.md` and `PLAYER-KNOWLEDGE.md` first. Every illustration must obey the same spoiler boundary as the text. Match the campaign's shared artwork, not a generic published adventure aesthetic. Work only with characters, creatures, costumes, landmarks and events that the requesting audience is permitted to know at the chosen moment.

## Visual direction

- **Cinematic gothic dark fantasy**, high-detail realistic digital painting, mature painterly rendering, believable anatomy, AAA fantasy game concept-art quality. Aim for frames from the same dark fantasy film.
- Atmospheric depth, dramatic chiaroscuro, layered mist or volumetric light where appropriate, naturalistic shadows, weathered stone, believable metal, dark velvet, rough wood, leather, fabric and fur. Use restrained, predominantly desaturated colors with motivated accents (warm firelight, moonlight, magic, or a character's established colors).
- Give the scene a clear visual focal point, deliberate foreground/midground/background, cinematic angle and natural sense of scale. Show emotional stakes, action or atmosphere without gratuitous gore. Do not force every moment into combat. Humor, quiet discovery and uneasy conversations deserve compelling visual storytelling too.
- **Default: one continuous cinematic frame, vertical 4:5.** No montage unless requested. For the visual style of the archived three-panel session images, use three **horizontal cinematic frames stacked vertically**, separated by thin dark lines; one overall portrait 4:5 canvas, with each panel depicting its own distinct moment. Do not blend different events into one impossible scene. Keep identities, scale, gear and rendering consistent across panels, except for actual changes between those moments.
- No text, titles, labels, logos, signatures, watermarks, decorative borders, cartoon, anime, chibi or caricature style. No extra limbs, duplicate characters in a single frame, distorted hands/paws, oversized weapons or unrelated heroic figures.
- Adapt weather, light, palette and surroundings to the actual scene. Do not force Barovia's mist into a place or time where it doesn't belong.

## Where to find references

Only select references from within the player's authorized view and the requested point in the story. Filenames, artwork previews and alternate appearances can themselves contain spoilers. Do not list the entire directory to players or display newer files. If uncertain about authorization, ask the player to attach an appropriate known image.

| Folder | Intended use |
| --- | --- |
| `images/characters/` | Face, species, body plan, silhouette, fur, hair, known outfit, companion and NPC models. Use the portrait for identity, not automatic equipment. |
| `images/items/` | Specific item design **only when already acquired and revealed**. Inspect the intended part of the image, not all its surrounding imagery. |
| `images/session images/` | Actual archived session art: same-arc earlier or equivalent permitted scenes for lighting, visual grammar, character scale and panel composition. Select by `Main - Session NN - ...` or `Zack and Kian - Session NN - ...`. Never choose later art for earlier illustrations. |
| `images/random images/` | Additional ensemble art, scenes, creature and environment references. Use only if the specific artwork is known/approved for the audience; compositions may be symbolic or non-canonical. |

### Identity anchors (only for characters already encountered)

| Character | Reference in `images/characters/` | Working identity cues; verify gear and state separately |
| --- | --- | --- |
| Geni | `Geni.png` | Human, swept dark curls, strong brows, prominent mustache and short chin hair, green high-collared coat with brass details. Actual outfit and weapon depend on the scene. |
| Kian | `Kian Whipple.jpeg` | Compact upright harengon, golden-brown rabbit fur, pale muzzle, long ears, fully rabbit-like face and furred limbs; leather layers and original green cloak. Match the actual outer cloak, weapon and form to the moment. Not a human with rabbit ears. |
| Ulfgar | `Ulfgar.jpg` | Broad, short, stocky dwarf, very thick beard, substantial engraved belt and practical layered druidic clothing. Portrait hair is red but earlier art/story describes brown; use the DM-approved brown hair appearance where applicable and do not assume the portrait is the current state. Confirm uncertain hair/beard color from known references for the chosen moment. |
| Zack | `Zack - No Mask.jpeg`, `Zack - Mask.jpeg` (only when the mask is known and worn) | Pale-gray dark elf, pointed ears, long white hair and full white beard, sharply lined face in the original portrait; preserve recognizable identity and verify age, clothing, mask and anatomy for the scene. |

Other known NPCs, companions and creatures: search or ask for their exact reference file **after** confirming they were encountered. Do not assume character identities from a grouped picture or creature's name in a filename. If there is no suitable portrait, use only appearance details revealed in the allowed chronicle or supplied by the player. Keep exact heights, unidentified attributes, eye colors and designs open where evidence is absent. Human/elf characters are taller than dwarf/harengon in established group compositions; the latter's exact relative heights are not fixed by crouching images.

## Scene selection and chronological appearance

1. Establish the arc, session, exact scene and allowed viewpoint. Read the full permitted session when selecting representative scenes; for a single scene, read its allowed context. If a session is not recorded, ask for a player-safe account. Select the most visually meaningful moment, not necessarily combat. For a montage choose three distinct moments in chronological order unless the player requests another order. Unseen private moments stay excluded.
2. Before generating establish each participant's known species and identity, current form, visible outfit, cloak layers, armor, hands/limbs (including side), wounds, age, scars, weapons, item use, companions and mounts at that exact point. A portrait is not proof of present equipment or health. Verify a character is physically present and able to perform the shown action; do not insert absent or unconscious characters as active fighters. Do not force the entire party into a scene.
3. Open and inspect the original permitted reference images, not merely their names or descriptions. Use identity portraits for facial structure/anatomy; use relevant session artwork for scene-specific design; use technically accurate item reference sections for items actually in play. If the connector can't read image bytes, ask the player to upload the files; don't claim inspection or silently replace them with internet images.
4. Determine environment, camera angle, lighting, composition, action, relative height and scale. The moment's location, weather, vision/dream perspective and events override a prettier but inaccurate interpretation. Artistic freedom covers framing, natural textures and atmosphere, not new story facts, symbols suggesting a secret, or future character developments. Never disclose hidden identities, make an unknown figure recognizable, add clues to a room, or visualize a secret form even if another reference depicts it.
5. Generate the **actual image** with the available image tool; supply the selected image files when the tool supports it. If generation is not available, explain and give a ready-to-paste image prompt with safe reference attachments. Avoid unnecessary confirmation for ordinary artistic choices, but ask focused neutral questions about material conflicts or unavailable references. Do not claim a tool was used or an image created if it wasn't.
6. Inspect the result if available: identity, anatomy, relative scale, presence, exact action, correct side of injuries/equipment, matching timeline, artifacts of the generator, panel count/arrangement and spoiler safety. If a material detail is incorrect, correct it where possible or clearly disclose it. Report only safe references you actually inspected and supplied. Artwork has no authority to alter the story.

## Editing a current image

Obtain the exact existing image file and authorized identity references. Ask which part to change if ambiguous. Keep composition, participants, background, lighting, palette, aspect ratio, other panels, facial features, gear, pose and every unrelated detail unchanged as far as the tool allows. Check that the edit does not portray chronology-incompatible or unrevealed information. A change to a character's design today does not retroactively grant that character earlier equipment, transformations or powers. An alternate player-designed look is non-canon unless approved by the DM.

## Reusable visual prompt skeleton

```text
Illustrate [one exact permitted campaign moment / three separate moments in order] in the established campaign style. Use the attached authorized references for identity and visual continuity; match each character's equipment, form and injuries to this exact scene. Depict only the participants and environmental details established in the supplied player-safe story excerpt. Cinematic gothic dark fantasy, exceptionally detailed realistic painterly digital art, natural anatomy, weathered textures, strong visual focal point, atmospheric depth, dramatic but motivated lighting, predominantly restrained colors with controlled accents. Portrait 4:5; [one continuous cinematic frame, no divisions / three horizontal cinematic panels stacked vertically, thin dark separators]. No titles, typography, watermarks, decorative borders, unrelated figures, inaccurate gear, extra limbs, speculative clues or future revelations. Use image generation, not just a description.
```

This skeleton alone is not enough for story accuracy. Always establish the permitted source, actual scene, characters and references first.
