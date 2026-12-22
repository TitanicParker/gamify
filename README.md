# Learning the 54 — The Living Collection

Part of the [shared reservoir of Fiche Ceathar and its associated works](https://github.com/TitanicParker/fiche-ceathar/blob/main/RESERVOIR.md).

## Project manuscript and development charter

**Repository:** [TitanicParker/gamify](https://github.com/TitanicParker/gamify)  
**Learning hub:** [Learning the 54](https://titanicparker.github.io/gamify/)  
**Parent project:** [Fiche Ceathar](https://github.com/TitanicParker/fiche-ceathar)

### The undertaking

Fiche Ceathar contains 54 invariant cells arranged in six transformations, three completion topologies and three persistence modes. The topology–persistence conjunction gives the nine recurring modes.

This project will make the characteristics increasingly recognisable across different forms of expression. Instead of asking a learner to memorise hundreds of unrelated examples, it will offer many ways of recognising the same 54 characteristics.

> Fifty-four characteristics, many expressions. Recognise the invariant through the variation.

The initial goal is to learn the nine modes and recover the same information as the two canonical reference tables without assistance. The deeper goal is to recognise and distinguish a characteristic when it appears in a previously unfamiliar form.

## 1. Authority and editorial boundaries

- The parent Fiche Ceathar repository remains the authority for canonical definitions and their development.
- The two reference tables in this repository preserve the cell numbers, coordinates, modes, canonical names, X–Y traversals and companion utterances.
- A creative expression is a **companion**, not an alternative definition. It does not rename, revise or supersede a cell.
- A poem, story or image may capture one aspect more strongly than another. An educational note should make this clear when necessary.
- Do not claim that a real-world object necessarily belongs to one unique cell. Identify the specific relationship or characteristic being examined.
- Any proposed correction to source material must be discussed separately with the creator. Never silently change the canon while editing a companion collection.

Existing source references:

- [The 54 invariant cells — transformation order](fiche-ceathar-54-cells.html)
- [The nine modes — mode order](fiche-ceathar-nine-modes.html)
- [Learning the Nine — interactive primer](fiche-ceathar-learning-the-nine.html)
- [The Fifty-Four in Five Lines — companion limericks](fiche-ceathar-54-limericks.html)

## 2. Planned collection

The initial target is one canonical reference entry and seven companion representations for each cell. The 432 figure counts cell-by-format entries, not distinct definitions, and does not include every separate canonical field.

| Representation | Planned count | Purpose | Status |
| --- | ---: | --- | --- |
| Canonical entry | 54 | Precision and structural identity | Available |
| Learning paragraph | 54 | Explain the characteristic and its coordinate | Draft available |
| Limerick | 54 | Humour, imagery and memorable recognition | Available; editorial review ongoing |
| Riddle | 54 | Recover the characteristic from clues | Draft available |
| Cartoon | 54 | Recognise a characteristic through a visual scene | Draft available |
| Microstory | 54 | Recognise a characteristic through a brief narrative | Draft available |
| Everyday example | 54 | Recognise the characteristic in ordinary life | Draft available |
| Philosophical illustration | 54 | Examine the characteristic through abstract reasoning | Draft available |
| **Initial target** | **432** | **54 characteristics through eight forms** | **In development** |

Dialogues, mathematical structures, diagrams, animations and additional scenarios are possible later extensions. A representation should be added only if it contributes a distinct way of understanding or testing a cell.

## 3. Shared manuscript format

Each new textual collection should contain exactly 54 numbered entries in canonical numerical order, with the six transformations identified as sections. Cartoons should have a caption and accessible alternative text; image files should be stored in a dedicated subfolder and referenced using relative paths.

Use this repeatable structure:

```markdown
## Cell NN — Exact canonical name

- Transformation–mode: exact pairing
- Coordinate: exact coordinate
- Canonical X–Y traversal: exact wording
- Canonical companion utterance: exact wording

### Companion expression

[The creative work: poem, riddle, story, visual scenario, or illustration.]

### Educational note

[Explain briefly what relation or characteristic the expression reveals.]

### Discrimination note

[Identify a plausible neighbouring cell and the decisive difference.]

### Editorial status

Draft / Reviewed / Approved by creator
```

For riddles, keep the clue separate from the answer and explanation so the clue can be used without giving the answer away. For visual or textual recognition exercises, the representation must be displayable without its cell number, title, mode, canonical traversal or answer.

## 4. Collection upload conventions

The following six Markdown manuscripts are now present in the repository root and linked directly from the learning hub. Keep the filenames unchanged when revising them. The landing page and recognition game open the in-site collection reader, which uses the expression registry and supports previous/next navigation, a 54-cell jump grid, transformation and mode order, and switching collections without losing the cell. The Markdown manuscripts remain the editable source files; regenerate the expression registry after revising them. All six are editorial drafts; the cartoon manuscript contains illustration briefs, captions and provisional alt text rather than finished artwork.

| Filename | Collection |
| --- | --- |
| `fiche-ceathar-54-learning-paragraphs.md` | Learning paragraphs |
| `fiche-ceathar-54-riddles.md` | Riddles |
| `fiche-ceathar-54-cartoons.md` | Cartoon captions and illustrations |
| `fiche-ceathar-54-microstories.md` | Microstories |
| `fiche-ceathar-54-everyday-examples.md` | Everyday examples |
| `fiche-ceathar-54-philosophical-illustrations.md` | Philosophical illustrations |

Use UTF-8. Existing limericks have their own interactive HTML page and should remain accessible from the home page. A manuscript link signifies that a file is available, not necessarily that every entry is approved.

## 5. Editorial and conceptual quality checks

Before a collection is considered complete:

1. Confirm all 54 cell numbers appear exactly once.
2. Check canonical names, coordinates, modes, traversals and utterances against the two source tables.
3. Identify the distinctive relation in each creative expression, not merely its general transformation.
4. Compare the expression with at least one easily confused neighbour.
5. Where the expression is underdetermined, add an explanation or refine it rather than forcing a unique interpretation.
6. Review both creative quality and conceptual accuracy. For limericks, consider humour, metre, rhyme and the characteristic; for cartoons, check that the visible relationship conveys the intended meaning.
7. Mark creator-approved material explicitly. Publication alone does not establish canonical or editorial approval.

### Example: Cell 41 — Mutual-support structure

Two books leant together can evoke Integration Nexus: each sustains the other's constraints. The image is useful when the emphasis is on reciprocal support, not simply two objects standing together. If the emphasis changes, a different characteristic may be more appropriate.

### Example: Cell 06 — Field separation

A chess king and pawn differ in rank within the rules of chess. Outside that domain they may both be pieces of clay. The meaningful feature is scope-dependent distinction, not the general fact that two objects have different names.

## 6. Recognition game: development specification

**Working title:** Recognise the 54

The game will present an expression, ask for the characteristic and reveal its canonical identity and explanation. Learners can initially answer with a selection, then progress to free recall and conceptual explanation.

### Challenge types

- **Discover:** read an expression alongside its source.
- **Missing piece:** recover a missing representation.
- **Recognise:** identify a characteristic from a concealed-title limerick, riddle, image or story.
- **Neighbour duel:** choose or explain the difference between closely related cells.
- **Axis shift:** change one coordinate while holding the others fixed and explain the resulting characteristic.
- **Find the common relation:** compare multiple expressions with the same underlying characteristic.
- **Novel example:** classify or explain an unfamiliar expression, allowing for ambiguity where warranted.
- **Reconstruct the table:** reproduce the canonical entries by transformation or mode.

### Mastery tracking

Track structural accuracy, semantic recognition, canonical recall and discrimination separately for each cell. A single correct multiple-choice answer is not mastery. Give feedback after attempts, use hints before revealing an answer and return difficult cells through spaced practice.

Future progress can be stored locally in the learner's browser; no login or external tracking is required for the proposed initial implementation.

### Data design

Use the canonical cell number (01–54) as the stable joining key. Keep canonical fields separate from companion expressions and review status. Store expression identifiers independently so that a learner can encounter a different expression of the same cell in subsequent sessions.

The final assessment should include unseen examples, delayed recall, and the ability to identify what extra information is needed when more than one cell plausibly fits.

## 7. Roadmap

- [x] Prepare the learning hub and two reference tables.
- [x] Publish the interactive nine-mode primer.
- [x] Publish all 54 companion limericks.
- [x] Document the undertaking and prepare the landing page for new manuscripts.
- [ ] Create and review the 54 learning paragraphs.
- [ ] Create and review the 54 riddles.
- [ ] Create and review the 54 everyday examples.
- [ ] Create and review the 54 microstories.
- [ ] Create and review the 54 philosophical illustrations.
- [ ] Create and review the 54 cartoons and their captions.
- [x] Convert the initial manuscript drafts into a shared, machine-readable expression registry (editorial review remains open).
- [x] Implement the initial cross-representation recognition game and browser-local progress.
- [ ] Test recognition, conceptual discrimination and transfer across all six transformations and nine modes.

All six manuscript drafts are available, and [Recognise the 54](https://titanicparker.github.io/gamify/recognise-the-54.html) is now implemented. The game uses a validated snapshot of 486 clues (nine clue forms per cell, including the canonical traversal and utterance separately) in [recognise-54-data.json](recognise-54-data.json). It supports multiple-choice, coordinate reconstruction and self-assessed recall. Guided rounds do not count toward mastery; user progress is browser-local. The registry must be regenerated when its source manuscripts are edited. Review draft expressions and produce the cartoon artwork as the next editorial steps.

## Guiding principle

The creative collections are not a second ontology to memorise. They are multiple routes to understanding the same invariant characteristics. The player's growing ability to recognise the characteristic across different expressions is the real measure of success.
