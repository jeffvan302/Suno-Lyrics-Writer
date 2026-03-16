# Lyrics And Structure

Good Suno lyrics are structured more like production notes than poetry pasted into a text box. Clear sections, short lines, and a few targeted metatags usually work better than dense lyrical formatting.

## Core Rules

- Front-load the most important tags in the first few lines.
- Keep metatags short and concrete.
- Use explicit section labels.
- Keep lines singable and easy to phrase.
- Repeat hooks exactly when repetition matters.
- Use punctuation and line breaks to indicate breaths and pauses.
- Use only a few high-signal metatags per section.

## Reliable Section Tags

- `[Verse]`
- `[Pre-Chorus]`
- `[Chorus]`
- `[Post-Chorus]`
- `[Bridge]`
- `[Hook]`
- `[Break]`
- `[Interlude]`
- `[Outro]`
- `[Fade Out]`
- `[End]`

## Practical Reliability Notes

- `[Intro]` can be inconsistent. `[Short Instrumental Intro]` is often clearer.
- A hook works best when a short line is repeated `2-4` times.
- `[Break]` or `[Percussion Break]` can create space before a new section.
- `[Interlude]` is useful for short instrumental detours.
- `[Outro]`, `[Refrain]`, or `[Big Finish]` can help signal the ending.
- `[End]` or `[Fade Out]` works best when the ending is clearly isolated.

## Recommended Section Length

For stronger control, keep sections compact:

- verse: `2-6` lines
- pre-chorus: `2-4` lines
- chorus: `2-6` lines
- bridge: `2-4` lines

If the song is long, generate in passes instead of dumping every lyric idea at once.

## Phrasing Control

Use the text itself to hint at performance:

- line breaks for breaths
- commas for short pauses
- dashes for interruptions
- ellipses for trailing phrases
- hyphenation or stretched vowels for sustained notes

Examples:

```text
I ran - then stopped
When the city called my name
```

```text
lo-ove, stay a little lo-onger
```

## Exact-Lyric Control

When lyric fidelity matters:

- tell the model to sing exactly as written
- avoid overly decorative punctuation
- paste the full chorus each time instead of saying `repeat chorus`

Example control note:

```text
(Sing exactly as written)
```

## Useful Non-Section Metatags

These are best used selectively, not in bulk:

- `[Build-up dynamics]`
- `[Atmospheric shift]`
- `[Textural contrast]`
- `[Emotional climax]`
- `[Narrative build-up]`
- `[Whispered lyrics]`
- `[Vocal expansion]`
- `[Sudden shift]`
- `[Yielding resolution]`
- `[Guitar Solo]`
- `[Percussion Break]`

## Songwriting Patterns That Translate Well

### Verse to chorus lift

```text
[Verse]
plainer language, lower intensity

[Pre-Chorus]
shorter lines, tension rising

[Chorus]
largest emotional statement, repeated hook
```

### Quiet bridge then final chorus

```text
[Bridge]
sparser words, softer delivery

[Chorus]
same hook, larger vocal stack
```

### Instrumental moment inside a vocal song

```text
[Break]
[Melodic Interlude]
```

## Simplicity Wins

The strongest prompts usually do not try to control every bar. Structure guides behavior, but the model still needs room to compose. If the result becomes chaotic, shorten the lyrics and reduce the number of tags.

## Source Basis

- [Song structure tags](https://howtopromptsuno.com/making-music/song-structure-tags)
- [Voice tags and structural cues](https://howtopromptsuno.com/making-music/voice-tags)
- [How to instruct Suno v5 with lyrics](https://www.cometapi.com/how-to-instruct-suno-v5-with-lyrics/)
- [README.md](../README.md): canonical repository instructions
