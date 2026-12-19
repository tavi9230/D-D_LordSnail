# Player prompt collection

Use after the startup prompt in [README.md](README.md) or after applying [AGENTS.md](AGENTS.md) as project instructions. Replace bracketed placeholders. The assistant must follow the spoiler policy even if a shorter prompt does not repeat it. Do not include guesses sourced from a published adventure.

## 1. Set or advance my knowledge boundary

```text
I play [character]. I have played or been authorized to know Main Sessions [range], through [last session and precise scene if unfinished]. For Zack and Kian's separate sessions and other prelude material I know [ranges/none]. My character has been told [specific additional facts, if any]. Use [player recap / strictly in-character] perspective. Maintain this boundary until I explicitly update it with what we actually learn; no spoilers even if I ask a leading question. Confirm the scope without summarizing the story yet.
```

## 2. Recap one session

```text
Recap [Main / Zack and Kian] Session [number] in [Romanian / English]. Only describe events through that session which I am allowed to know. Organize it chronologically, include the important conversations, discoveries, decisions and outcomes, and end at the actual session endpoint. Cite the session. Do not include information from later sessions, private scenes or external D&D lore, even to explain earlier events.
```

## 3. Catch up across sessions

```text
Give me a [brief / detailed] catch-up from [arc and first session] through [authorized last session or scene]. Include the main events, known NPC interactions, items acquired, changes in the party's circumstances, and obligations or unresolved questions we actually know about. Separate facts, NPC claims and our suspicions. Include safe arc/session references; do not reveal material outside my established knowledge.
```

## 4. What do we know about someone or something?

```text
What do we know about [NPC / faction / location / item / creature / event] as of [arc, session and scene]? Tell me where and when we encountered it, what we personally observed, what it or others told us, and the last confirmed state we know about. Cite permitted sessions. Do not fill missing facts from adventure lore or reveal undisclosed connections or motives. If not confirmed, say so neutrally.
```

## 5. Find a forgotten scene or quote

```text
Help me remember when [describe the event or conversation I remember] happened. Search only the chronicle entries within my authorized range. Return the arc/session, short surrounding context and what was explicitly said or done. Quote dialogue only if recorded verbatim; otherwise summarize it. Don't list later related events.
```

## 6. Open quests, promises and inventory

```text
As of my knowledge cutoff, make a usable tracker of the party's known active quests, outstanding promises/debts, known items and resources, and confirmed progress. For each, cite the most recent allowed session, distinguish completed from pending, and flag uncertainty without speculating about hidden objectives or rewards. Don't include private activities or tasks we do not know about.
```

## 7. Investigate an unresolved mystery

```text
Help me think through [mystery] as [character / authorized party]. List only clues we have actually discovered and that my selected perspective knows, with session numbers. Distinguish eyewitness evidence from rumors, visions, and speculation. If I ask about a possible explanation, evaluate its evidence and alternatives without confirming or denying secrets or using future knowledge. Suggest reasonable questions or investigations we could undertake without giving away any solution.
```

## 8. Plan our next move without metagaming

```text
Based only on our revealed circumstances through [session/scene], help us consider options for [goal]. For each, explain known advantages, observable risks, resources already established, and uncertainties. Give several viable approaches without deciding for us, revealing unknown locations or weaknesses, predicting canonical outcomes, or drawing on published adventure knowledge.
```

## 9. Timeline or relationship map

```text
Make a timeline / relationship table of [subject] using only evidence I know through [cutoff]. Mark uncertain dates, separate visions or historical events from when we learned of them, and use only already-established relationships. Cite arc/session references without hidden labels. Don't invent links to make the map look complete.
```

## 10. Generate a single cinematic frame

```text
Generate an actual single-frame illustration from [Main / Zack and Kian] Session [number], showing [exact moment / choose the strongest permitted moment]. Read the relevant Story entry and ART-GUIDE.md, identify who was actually there and check their appearance at that moment. Open and use the exact permitted character/item references and earlier session art. Keep the visual style of our archive: 4:5 portrait, one uninterrupted cinematic scene, realistic painterly gothic dark fantasy, dramatic motivated light, desaturated colors with accents, layered atmospheric depth, detailed skin/fur/metal/wood/leather, natural believable anatomy and strong focal point. No text, titles, watermarks or panels. No new events, hidden information, later gear, absent participants or unrelated characters. If you cannot inspect references, ask me to attach them before claiming a faithful result.
```

## 11. Generate a three-panel session illustration

```text
Generate an actual illustration for [arc] Session [number] in the same three-frame visual language as the campaign gallery. Use [my three moments in chronological order / choose three representative moments from the permitted session]. Three horizontal cinematic scenes stacked vertically on a portrait 4:5 canvas, thin dark separators, unified realistic gothic dark fantasy palette, dramatic lighting, natural anatomy, detailed materials and distinct visual storytelling in each panel. Use ART-GUIDE.md and inspect relevant authorized reference files. Preserve correct characters, gear, injuries, forms and location for EACH moment. No text, captions, logos, duplicates within a panel, merged events, or spoilers. If any moment is ambiguous, ask a neutral question before generating.
```

## 12. Generate a character portrait

```text
Create a [head-and-shoulders / full-body] portrait of [known PC/NPC/companion] as they appeared in [arc and exact session/scene]. Use their permitted original portrait for face, species, proportions and identity; check the chronicle for relevant visible clothing, gear, age, condition and form. Match our campaign's realistic painterly cinematic dark fantasy art direction, portrait 4:5, controlled lighting and simple scene-appropriate background, no text or watermark. Do not add hidden traits, alternate identities, future equipment or speculative magic. Generate the actual image; ask for missing reference files if needed.
```

## 13. Edit an existing campaign image

```text
Edit the attached image [filename] to change ONLY [specific correction]. Use the permitted reference files for [subject] and the exact story moment [arc/session/scene]. Keep every unrelated character, pose, face, outfit, expression, composition, lighting, setting, other panels, colors and aspect ratio unchanged as far as possible. No spoiler-bearing changes or later equipment. Perform the actual image edit and check the result against the request.
```

## 14. Draw a non-canon concept or character design

```text
Make a clearly non-canon visual concept of [player-specified idea] inspired by our campaign art style. Use only character details and world information I am allowed to know. Do not invent a canonical event or depict a future outcome, a secret form, new powers as actually acquired, or unrevealed people and places. Don't use the official adventure as inspiration for plot details. Mark the result as a fan concept outside the image, not a new official reference.
```

## 15. Standalone image generator (without repository access)

Attach a DM-approved scene excerpt, the appropriate portraits and a permitted session image as style reference. Then use:

```text
Treat the attached excerpt as the only source of narrative facts and the attached artwork as identity/style references. The scene is [describe the exact known moment, participants, visible gear and location]. Generate one cinematic frame (portrait 4:5), in the same dark fantasy film aesthetic as the references: realistic detailed digital painting, nuanced expressive faces, natural anatomy, atmospheric depth, dramatic shadows and volumetric light where appropriate, restrained palette and controlled accents, believable textures of armor, fabric, leather, stone and fur. Do not copy the reference's pose or background unless appropriate. No labels, titles, signatures or watermarks, cartoon/anime style, split frames, extra figures, extra limbs or speculative lore. Show only the provided facts. Do not research or use external adventure knowledge. If a character detail is missing, ask instead of inventing significant facts.
```
