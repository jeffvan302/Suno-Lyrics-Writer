# Instruments And Instrumentals

Use the Style field for the permanent sound palette of the song. Use lyrics metatags for section-specific instrumental moments like solos, breaks, or transitions.

## Style Field vs Lyrics Field

Use the Style field for:

- core instruments
- recurring arrangement choices
- permanent tonal identity

Use lyrics metatags for:

- solos
- instrumental breaks
- section-specific timbre changes
- drops and buildups

## Useful Instrument Cues

### In the Style field

- distorted electric guitar
- fingerpicked acoustic guitar
- Rhodes piano
- upright bass
- pulsing synth bass
- orchestral strings
- heavy live drums
- taiko percussion

### In the lyrics field

- `[Haunting Piano Interlude]`
- `[Funky Saxophone Break]`
- `[Pulsing Synth Bass]`
- `[Tribal Drum Break]`
- `[Slap Bass Groove]`
- `[Soaring Electric Guitar Solo]`
- `[Orchestral Buildup]`
- `[Dubstep Bass Drop]`

## Instrument Tag Guidelines

- Use one main instrumental tag at a time.
- Make sure the instrument fits the genre or is clearly meant to contrast.
- If an instrument is unusual for the genre, mention it in the Style field too.
- Keep the lyric tag short and readable.

## Full Instrumental Workflow

For a song with no vocals:

1. Use Suno Custom Mode when available.
2. Turn on the Instrumental option if the interface provides it.
3. Still include `instrumental` in the Style field.
4. Optionally reinforce the intent with tags like `[Instrumental]`, `[Break]`, or section labels.
5. Keep tags sparse so the model still has room to compose.

Example:

```text
cinematic ambient, instrumental, soft piano, evolving pads, low strings, peaceful, 78 bpm
```

```text
[Verse]
[Melodic Instrumental]

[Bridge]
[Orchestral Buildup]

[End]
```

## Instrumental Sections Inside Vocal Songs

Short instrumental moments are often easier than full instrumentals.

Examples:

```text
[Break]
[Percussion Break]
```

```text
[Interlude]
[Soaring Electric Guitar Solo]
```

If you return to vocals after a long instrumental, keep the break reasonably short so the vocal identity does not drift too far.

## Experimental Tricks

Some creators use punctuation or onomatopoeic nonsense to force a more instrumental reading. This can work, but it is unreliable and should be treated as an experiment, not a default workflow.

## Source Basis

- [Instrumental tags](https://howtopromptsuno.com/making-music/instrumental-tags)
- [How to make an instrumental with Suno](https://howtopromptsuno.com/style-lyrics/how-do-i-make-instrumental)
- [README.md](../README.md): canonical repository instructions
