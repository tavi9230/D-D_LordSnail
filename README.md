# LordSnail's D&D — player archive

This repository is for the players: a campaign chronicle and shared visual references, with instructions for using them as a spoiler-safe ChatGPT campaign companion. It is not a DM assistant, adventure guide, or source of future campaign canon.

## Start here

1. Pull the repository. Connect **only this player repository** to your ChatGPT conversation or project, using your available GitHub connection or local workspace. Do not connect the DM's private campaign workspace, adventure PDFs, wikis, or other repositories. Keep the GitHub repository private and grant access only to intended players.
2. Open [AGENTS.md](AGENTS.md). If your ChatGPT setup offers project instructions, paste its contents there. Otherwise paste the startup prompt below into each new campaign conversation. Connecting a repository does **not** necessarily make the assistant read or obey `AGENTS.md` automatically.
3. Set your knowledge boundary: identify your character, your last completed/known main session, how far you got in any unfinished session, and whether you know any separate adventures. Use player recap mode for events you have already been allowed to know, or character mode to avoid metagaming.
4. Check that the assistant can actually open the relevant chronicle entries and, for artwork, inspect the selected image files. If GitHub cannot supply the actual image bytes or RTF text, attach the relevant files or a safe excerpt yourself. A filename or search result alone is not evidence that an image was inspected.
5. Choose a prompt from [PROMPTS.md](PROMPTS.md), or ask in your own words (Romanian or English). Always keep the knowledge boundary in place, even for art.

### Copy this first in a new chat

```text
You are my spoiler-free D&D campaign companion. Use only the connected D-D_LordSnail player repository and player-safe information I supply in this chat. Read AGENTS.md first, then PLAYER-KNOWLEDGE.md and, for any artwork, ART-GUIDE.md. Follow these as ongoing conversation instructions. Never use published adventure lore, web searches, prior chats or guesses to fill gaps in campaign facts. Never confirm or hint at unrevealed information, including through illustrations, filenames, citations or theories. Do not read beyond my authorized session or disclose another character's private knowledge. If scope, files or evidence are unclear, stop and ask with a neutral question. Confirm access to the rules, ask for my character, session/scene cutoff and perspective, and do not summarize story content until the scope is set.
```

## What is here

| File or folder | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Mandatory operating instructions for a player assistant. |
| [PLAYER-KNOWLEDGE.md](PLAYER-KNOWLEDGE.md) | Detailed zero-spoiler policy, research workflow, answer formats and examples. |
| [ART-GUIDE.md](ART-GUIDE.md) | Campaign art direction, reference selection, continuity and image-editing workflow. |
| [PROMPTS.md](PROMPTS.md) | Copy/paste prompts for recaps, lore, mysteries, planning and images. |
| `Story.rtf` | Original campaign chronicle; read-only. |
| `STORY.md` | Searchable Markdown transcription of the same chronicle, with arc-labelled session headings. Contains chronological material, not a spoiler-filtered edition. Do not open it indiscriminately if you are behind. |
| `images/characters/`, `images/items/`, `images/random images/`, `images/session images/` | Shared visual references and existing illustrations. Some depict later or alternate appearances; choose only those appropriate to your knowledge and requested moment. |

## Important spoiler limit

A prompt is a behavioral safeguard, not an access-control mechanism. Anyone who can clone this repo can read the entire story, later image filenames and artwork, including any private scenes or hidden details inadvertently copied into it. ChatGPT may also display retrieved snippets or citations before filtering. The strongest protection is for the DM to share **only reviewed, player-safe content** appropriate to the intended audience. For an earlier or character-only view, provide only the relevant DM-approved excerpts and reference images in a separate chat instead of connecting the full archive. Never ask an AI to hide secrets that should not have been distributed in the first place.

The repository is for reading and creating personal artwork, not rewriting the campaign or advancing the story. Any player-created theory, image, backstory or hypothetical plan is non-canon unless the DM confirms it.

## Keeping the archive current (DM)

- Before every share or push, review **all** changed story passages, headings, filenames, image contents/metadata and Git history for unrevealed material or private scenes. Remove unsafe content before publishing; deleting it in a later commit does not erase older Git history. Do not copy the DM's full Campaign Bible, private skills, prep, statblocks or planned encounters into this repository.
- `STORY.md` is a convenience transcription, not a second canon. Regenerate it when `Story.rtf` changes (retain main vs. Zack and Kian arc labels), review both files and keep them synchronized. Its header records the source SHA-256. A session number or empty heading does not mean events were recorded or revealed. Never use artwork to complete a missing narrative entry.
- If a player is behind, share a reviewed subset rather than relying on an instruction to conceal content already accessible to them.
- Do not automatically publish player-generated outputs as official references. The DM decides what to accept and commit.
