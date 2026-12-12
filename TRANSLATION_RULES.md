# Rules for the English translation of the thesis

Use these rules every time the German thesis (`thesis/*.tex`) is translated into English.
Target folder: `thesis/thesis_en_literal/`. Work through the checklists **in order**: before, during, after.

---

## 1. Before translating – source checks

1. **Use the newest source.** Translate the German `.tex` files on the current working branch (check `git branch` and the file dates). Never translate from an older `thesis_en*` folder or from the PDF.
2. **Check consistency of numbers in the German source first.** Every parameter must have the same value everywhere in the thesis *and* match the code (`code/src/processor.py`, `code/src/state_machine.py`, `code/src/crop.py`). Fix it in the German source first, then translate. Check at least:
   - time window / `history_length` (currently **30** frames = 3.75 s at 8 FPS)
   - threshold (currently **0.3**)
   - `max_missed_frames` (currently **30**)
   - unlock waiting time (currently **5 s**), grace period (**3 s**), auto-close timer (**30 s**)
   - crop padding (sides **56 %**, bottom **106 %**, top **−47 %**)
   - FPS (**≈ 8**), uncertain-image range (**0.3–0.6**)
   - all values in Kurzfassung/Abstract/Zusammenfassung must match the result tables in `analysen.tex`.
3. **Note the hard-to-read German sentences** (see section 4) so they can be fixed in German too, if wanted.

## 2. Document structure

1. **File names, `\label`s, `\ref`s, `\cite`s stay identical** to the German version (e.g. `einleitung.tex`, `sec:analysen`), so cross-references keep working.
2. **Main file `bachelor-thesis.tex`:**
   - `language=english,titlelanguage=english`, `% !TeX spellcheck = en_US`
   - translated title
   - front matter order: `ki-dokumentation` → `\tableofcontents` → **`abstract` → `kurzfassung`**
3. **Abstract** (`front/abstract.tex`): English text, chapter title `Abstract`, **no** `\begin{english}` wrapper (English is now the main language).
4. **Kurzfassung** (`front/kurzfassung.tex`): **stays German.** Copy the German text unchanged (German decimal commas, German wording), chapter title `Kurzfassung`, wrapped in `\begin{german} … \end{german}`.
5. **`front/ki-dokumentation.tex`**: translate the `\aiusedforother{…}` texts; the `\aiusedfor{…}` keys stay as they are.
6. Copy along: all `*.cls`, `*.sty`, `hgbtheme-*.pdf`, `literatur.bib`, `images/` from `thesis/`.

## 3. Language and wording

### 3.1 Sentence structure
- **One German sentence = one English sentence**, same order of information, same content. Nothing added, nothing left out.
- **But use English word order and grammar.** No German verb-final clauses, no fronted objects ("Chosen is the threshold 0.3" → "The threshold 0.3 is chosen").
- **Comma splices** (two main clauses joined only by a comma, very common in the German source) → split with a semicolon, colon or full stop.
- **Incomplete constructions** in German ("auf der einen Seite" without "auf der anderen Seite") → do not copy the fragment; write a complete sentence.
- When a German sentence is wrong (wrong word, wrong reference), translate what is **meant** and list it in the report (see section 5), e.g. "Modell" where "Mechanismus" is meant.

### 3.2 Forbidden calques → use instead

| German | Do **not** write | Write |
|---|---|---|
| dadurch, dabei (as filler) | Thereby | This means … / As a result … / or drop it |
| anschließend | Subsequently (every time) | Then / Next / Afterwards |
| kommt zum Einsatz | comes into use | is used / is applied |
| befindet sich | is located (for everything) | is / appears / lies |
| liefert | delivers | returns / produces / gives |
| besitzt | possesses | has / contains |
| Dadurch, dass … | Due to the fact that … | Since … / Because … |
| Damit … (purpose) | So that … (sentence start) | To … |
| sowohl … als auch | both … as also | both … and |
| z. B. / d. h. / ca. | e.g / i.e / ca. | `e.g.\ ` / `i.e.\ ` / `approx.\ ` |
| wie wahrscheinlich | how probably | how likely it is that |
| Beutetier | prey animal (every time) | prey |
| einzelbildbasiert | single-image-based | frame-by-frame |
| reine Objekterkennung | pure object detection | object detection alone |
| Endgerät | end device | edge device / local device |
| Achtung! | Attention! | Note that … |
| mehrschichtiges Lernen | multi-layered learning | deep learning |
| okkludiert (for cut-off prey) | occluded | cut off |
| Ableitung (Klasse) | derivation | subclass |

### 3.3 Fixed terminology (always the same English word)

| German | English |
|---|---|
| Einzelbild / Videoeinzelbild | frame / video frame |
| Bildausschnitt / Ausschnitt | crop |
| Begrenzungsrahmen | bounding box |
| Verarbeitungskette | processing pipeline |
| Zustandsautomat | state machine |
| Objekterkennung / Objektdetektor | object detection / object detector |
| Objektverfolgung | object tracking |
| Bildsegmentierung | image segmentation |
| Konfidenzwert / Konfidenzschwellenwert | confidence value / confidence threshold |
| Schwellenwert | threshold |
| Zeitfenster | time window |
| gleitender Durchschnitt | moving average |
| Präzision / Trefferquote / F1-Maß | precision / recall / F1 score |
| Wahrheitsmatrix / Konfusionsmatrix | confusion matrix |
| Präzision-Trefferquote-Kurve | precision-recall curve |
| Sicherheitsfehler / Komfortfehler | safety error / comfort error |
| Karenzzeit | grace period |
| Randregel | border rule |
| Entscheidungszeit | decision time |
| Durchgelassene Beute | passed prey |
| Übersehene Katzen | missed cats |
| saubere Katze | clean cat |
| sperren / freigeben (Klappe) | lock / unlock |
| Feinabstimmung / Transferlernen | fine-tuning / transfer learning |
| Überanpassung | overfitting |
| Datenvervielfältigung / Augmentation | data augmentation |
| Ablationsstudie | ablation study |
| Einplatinencomputer | single-board computer |
| Graustufenbild | grayscale image |
| Nachtsicht | night vision |
| Ungarische Methode | Hungarian method |

- Spelling: **British English** (optimise, colour, grayscale is the accepted exception in CV literature) – choose one variant and use it everywhere.
- `(\emph{engl. X})` in the German text → in English write the English term in the text and drop the bracket, or give `(\emph{Ger. Y})` only if the German term is useful.
- Persons whose gender is not stated (e.g. other authors/developers): use **"they/their"** or "the developer".

### 3.4 Numbers and typography
- Decimal point instead of comma: `0,3` → `0.3`, `12,6\,\%` → `12.6\,\%`, in math `0{,}3` → `0.3`. Applies to text, tables, TikZ labels and captions.
- Thousands separator: `1.676` → `1,676`; `23.000` → `23,000`.
- Quotes: `\glqq … \grqq` and „…" → ``` ``…'' ```.
- Units/spacing stay: `\,\%`, `~Sekunden` → `~seconds`.
- Do **not** translate: code listings, `\texttt{…}` identifiers, file names, model names (YOLO26n, ByteTrack), citation keys, table column alignment.

## 4. Readability check (do this after translating every chapter)

A sentence must be rewritten if it has any of these:
- more than ~35 words or more than two commas joining main clauses
- starts with "Thereby", "Subsequently", "Due to the fact that", "So that"
- a fronted verb or object ("Locked is …", "Chosen is …")
- "on the one hand" without "on the other hand"
- "is located" for something that is not a place
- a pronoun ("it", "this", "these") whose reference is unclear
- a noun chain that only works in German ("the single-frame-based object detection on the test data")

Read every paragraph aloud once. If you have to read a sentence twice, rewrite it.

## 5. After translating – checks

1. Compile: `pdflatex` → `biber` → `pdflatex` → `pdflatex` (latexmk needs Perl, which is not installed).
2. The log must contain **no** `undefined` references and **no** `!` errors.
3. Search the English `.tex` files for leftovers:
   - German words: `der |die |das | und | mit | wird |ä|ö|ü|ß` (except in `kurzfassung.tex`)
   - decimal commas: `[0-9],[0-9]` (except in `kurzfassung.tex`)
   - `\glqq`, `z.B`, `z.b`, `d.h`, `ca.`
   - forbidden calques from section 3.2
4. Compare all numbers in Abstract, Results tables and Summary once more against the German version.
5. Report to the author:
   - which German sentences were wrong or unclear (with file and the fix you would suggest in German)
   - any inconsistency found between thesis and code.
