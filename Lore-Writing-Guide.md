# Lore Writing Guide

> Status of this document: PROPOSED (Phase 0). Edit freely; this is the rulebook for every lore page.

## 1. Canon status tags

Every claim or page carries one of these tags.

| Tag         | Meaning                                                                             |
|-------------|-------------------------------------------------------------------------------------|
| ✅ CANON    | Already published on the wiki or implemented in the game. Change only deliberately. |
| 🟡 PROPOSED | Suggested in Phase 0, waiting for your approval.                                    |
| ⬜ TBD      | Deliberately undecided. Do not write around it as if it were settled.               |
| 🔒 MYSTERY  | Intentionally never answered publicly (see `03_Mystery-Register.md`).               |

## 2. Source voices

The lore is told by in-world narrators, not by an omniscient author. Every lore page starts with a header block:

```
> Narrator: <who is speaking> | Reliability: <how far to trust it> | Written: <epoch / year> | Status: <tag>
```

| Faction            | Voice                                                      | Reliability                        |
|--------------------|------------------------------------------------------------|------------------------------------|
| **Nullwarden**     | Main chronicle. Dry, legal, burden-focused, wary of magic. | Honest but biased; blind to magic. |
| **Melee**          | Marshals' and soldiers' accounts. Practical.               | Little interest in causes.         |
| **Magic**          | Scholars' records and tower archives.                      | Detailed, self-serving.            |
| **Pure-Magic**     | Fragments, oaths, passwords.                               | Cryptic by design.                 |
| **Driven**         | No voice. Only what others have observed.                  | Unknown.                           |
| **Common telling** | Folk myth (the current `History` page).                    | Poetic, unreliable.                |

Rules:

1. A narrator never states what it cannot know. A Nullwarden cannot explain how mana works.
2. Contradictions between narrators are allowed and encouraged, as long as both are marked.
3. The Driven are described only from outside: "it is said", "witnesses report".
4. Mysteries are never confirmed in any voice. Hints may disagree.

## 3. Tone

Grim, mythic, restrained. Patterns already used on the wiki:

- Triplets and parallels ("Their banners are carried by soldiers who believe...").
- Short closing lines that land hard ("They do not rule, they persist.").
- Personification of the land ("Orrivane remembers").
- Avoid modern idiom, jokes, and explicit game terms (mana *cost*, *level*, *slot*) inside lore text. Mechanics belong
  on gameplay pages.

## 4. Naming rules

Derived from `heroNameGeneration.ts`.

- **Human:** given name plus compound surname (Cedric Brightshield, Lysandra Ravenfell).
- **Elf:** flowing given name plus nature compound (Thalara Moonveil, Aelir Silverbranch).
- **Dwarf:** short hard given name plus craft/stone compound (Balric Stonebeard).
- **Orc/Ogr:** harsh monosyllables plus violent compound (Thrak Bonebreaker).
- **Raised dead:** a single harsh name, echo-like (Zerath, Nymora). Reserved for heroes converted by Raise Dead Hero.
- Spelling: always **Orrivane**. Use one spelling per term (see glossary).

## 5. Canon rules

1. Gameplay pages link to lore pages, not the other way around for rules. Lore pages may mention mechanics only as
   links.
2. New lore must fit the timeline in `02_Timeline.md`. Update the timeline first, then write the page.
3. Anything that explains a mystery goes only into the private Hidden Canon, never the wiki.
4. Each new term goes into the glossary the same day.
5. Page titles: singular, plain English, matching the glossary (e.g. `Nullwarden`, not `The Nullwardens`).

## 6. Proposed wiki layout

```
Lore
 ├─ World            (cosmology, magic, geography)
 ├─ Timeline
 ├─ Peoples
 ├─ Alignments
 ├─ Doctrines
 ├─ Institutions
 ├─ Characters
 ├─ Places
 ├─ Treasures
 ├─ Creation Beliefs
 ├─ Glossary
 └─ Writing Guide
```