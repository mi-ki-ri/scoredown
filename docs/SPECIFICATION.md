# ScoreDown Notation Specification

[日本語版はこちら (Read this in Japanese)](SPECIFICATION.ja.md)

## File Naming Convention

It is recommended that ScoreDown files use the `.scd` or `.scoredown` extension in the future. Currently, they are commonly saved as Markdown files with a `.md` extension.

## Front Matter

A ScoreDown file must begin with YAML front matter to define its metadata. The `key` and `time_signature` fields are mandatory.

- `title`: The title of the song.
- `key`: The key of the song (e.g., C, D♭, F#m). (Required)
- `time_signature`: The time signature (e.g., 4/4, 3/4). (Required)
- `tags`: An array of tags related to the song (e.g., pop, piano).
- `capo`: The fret position for a capo (e.g., 2, 4).
- `notation`: The notation system for solfege (e.g., ja, en, zh, ko). Defaults to `ja`.

## Comments

Any line beginning with `//` is treated as a comment and will be ignored by parsers and players.

## Section Markers

Sections are denoted using square brackets `[]`. The section name is arbitrary, but standard names like `[Verse]` or `[Chorus]` are recommended for clarity.

A key change (transposition) can be indicated by appending a key signature to the section name.

**Example:**

```ScoreDown
[Chorus E]
```

If no key is specified for a section, it inherits the key from the preceding section.

## Measure Bars

Measures (or bars) are delineated using the pipe symbol `|`. The content within a pair of pipes is assumed to represent the number of beats defined by the `time_signature`.

## Pitch and Duration

### Pitch

Pitch is expressed using movable-do solfege. Notes are interpreted relative to the key defined either in the front matter or in the current section marker.

### Sharps and Flats

Accidentals are indicated by appending `＃` (sharp) or `ｂ` (flat) to a note name. The ASCII characters `#` and `b` are also valid.

### Note Duration

Rhythmic value is determined by the number of note events within a single beat (a block of text separated by spaces). For example, in 4/4 time, `Do` represents one quarter note, while `ReMi` represents two eighth notes.

## Melodic Contour

By default, the melodic interval between two notes resolves to the closest available pitch. To explicitly define the direction for wider intervals, prefix a note name with `^` for ascending or `v` for descending.

- `DoLa`: The interval descends from Do to the nearest La below.
- `Do^La`: The interval ascends from Do to the La above.
- `DoMi`: The interval ascends from Do to the nearest Mi above.
- `DovMi`: The interval descends from Do to the Mi below.

## Rests and Ties/Slurs

A rest indicates a beat of silence. A tie or slur extends the duration of the preceding note.

The default representation for a single beat is a single character or solfege syllable. Therefore, to represent a half note, a note must be followed by a tie/slur in the next beat.

**Example:**

```ScoreDown
|Do - Re -|
```

## Text Blocks

For lyrics or other blocks of text, use Markdown-style code blocks indicated by ```. This allows you to write lyrics and other notes separately from the musical score.

```Lyrics
Twinkle, twinkle, little star,
How I wonder what you are.
```

## Internationalization

### English (`notation: en`)

The English notation uses capitalized solfege syllables (`Do, Re, Mi, Fa, So, La, Ti`). Each syllable must start with a capital letter to be parsed as a distinct note event.

- **Example Tones**: `Do Re Mi`
- **Ties/Slurs**: Use `--` (two hyphens).
- **Rests**: Use `n n` or `r r`.

**Example:**

```ScoreDown
|G     D     |C     G
|Do Do So So |La La So --

|C     G    |D     G
|Fa Fa Mi Mi|Re Re Do --
```

### Chinese (`notation: zh`)

Uses the `哆来咪发索拉梯` characters for pitches. The syntax is otherwise identical to the Japanese version.

- **Example Tones**: `哆 来 咪`
- **Ties/Slurs**: Use `--`.
- **Rests**: Use `休`.

### Korean (`notation: ko`)

Uses the `도레미파솔라시` characters for pitches. The syntax is otherwise identical to the Japanese version.

- **Example Tones**: `도 레 미`
- **Ties/Slurs**: Use `--`.
- **Rests**: Use `쉼`.
