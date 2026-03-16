# Style Guide

The Suno `Style` field is where you define the musical identity of the track. In practice, it works best when it is compact, descriptive, and built from a few high-signal elements.

## What the Style Field Should Contain

Use this order when possible:

```text
primary genre, optional fusion or subgenre, vocal identity, core instruments, mood, tempo, era or production cue
```

Examples:

```text
modern pop, clear female vocals, bright acoustic guitar, crisp drums, bittersweet, 128 bpm, radio-clean mix
```

```text
nocturnal synthpop r&b, airy male falsetto, analog bass, gated drums, cinematic, 92 bpm, neon haze
```

```text
indie folk, intimate male vocal, fingerpicked steel-string guitar, brushed percussion, nostalgic, warm tape texture
```

## Core Rules

- Start with the primary genre first.
- Add one fusion or subgenre only if it truly changes the result.
- Specify vocals when the genre alone is not enough.
- Specify instruments when they are unusual for the genre or central to the arrangement.
- Add mood because it often changes the arrangement as much as the lyrics do.
- Add BPM when groove or pacing matters.
- Add one era, region, or production cue if it sharpens the sound.
- Use natural language or comma-separated descriptors; both are valid.

## What Usually Works Best

- `4-8` descriptors is a strong default.
- Keep one stable musical anchor while iterating.
- Change one variable at a time when refining results.
- Let the genre imply defaults like drums and bass unless you want to override them.
- Use vivid but musical descriptors: `dusty Rhodes`, `pulsing analog bass`, `close-mic breath vocal`.

## What To Avoid

- Artist or band names in the final prompt.
- Long prose paragraphs in the Style field.
- Contradictory descriptors in the same clause.
- Filler language that does not steer the music.
- Ambiguous band-signaling words when a clearer musical term exists.

## Useful Building Blocks

### Genre anchors

- pop
- rock
- hip hop
- r&b
- soul
- country
- folk
- house
- techno
- drum and bass
- jazz
- cinematic
- ambient
- classical

### Vocal anchors

- clear female vocals
- airy male falsetto
- deep baritone
- gritty lead vocal
- smooth harmonies
- spoken word
- choir vocals

### Instrument anchors

- acoustic guitar
- distorted electric guitar
- fingerpicked steel-string
- Rhodes piano
- upright bass
- analog synths
- orchestral strings
- taiko drums
- slap bass
- saxophone

### Mood and production anchors

- intimate
- dark
- dreamy
- nostalgic
- uplifting
- aggressive
- minimal
- cinematic
- lo-fi room feel
- radio-clean mix
- tape-saturated warmth

## Good Pattern Examples

### Pop

```text
modern pop, female vocal, bright synth bass, crisp kick and claps, hopeful, 110 bpm, clean commercial mix
```

### Hip hop

```text
jazz-rap, introspective male vocal, dusty Rhodes, upright bass, swung drums, tense but thoughtful, 92 bpm
```

### Rock

```text
alt-rock, raspy male vocal, dirty tube guitars, punchy live drums, loud-soft dynamics, 140 bpm, raw room sound
```

### EDM

```text
future bass, chopped vocal textures, metallic plucks, rubbery sub drops, bittersweet, 150 bpm, tight sidechain
```

### Orchestral

```text
cinematic hybrid orchestral, low brass, pulsing cellos, taiko hits, tense heroic rise, 110 bpm, huge reverb
```

## Better Rewrites

Weak:

```text
cool emotional song with good vocals and nice instruments
```

Better:

```text
indie pop, breathy female vocal, warm synth pads, muted guitar, wistful, 98 bpm, intimate night-drive mix
```

Weak:

```text
make it like a famous singer
```

Better:

```text
soul-pop, powerful female lead, piano-led arrangement, layered harmonies, emotional crescendos, polished modern mix
```

Weak:

```text
rock with everything
```

Better:

```text
stadium rock, strong male lead, crunchy guitars, tom-heavy drums, anthemic chorus, 128 bpm, wide live-band feel
```

## Loop Prompting

If the track is meant to loop, add `loop-friendly` to the Style field and keep the ending simple so it can be cropped or faded smoothly later.

## Source Basis

- [Custom style prompts for Suno](https://howtopromptsuno.com/making-music/custom-prompting)
- [Music genres list](https://howtopromptsuno.com/genre-list)
- [Genres for Suno music](https://howtopromptsuno.com/genres)
- [README.md](../README.md): canonical repository instructions
