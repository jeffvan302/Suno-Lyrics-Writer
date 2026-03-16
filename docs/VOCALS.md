# Vocals

Vocals are one of the strongest steering signals in a Suno prompt. The most reliable approach is to define the singer with a few concrete traits instead of a long stack of tags.

## Voice Prompt Formula

```text
role + range + tone + delivery + optional effect + harmony behavior
```

Examples:

- `female mid-range, breathy, intimate, close-mic, soft harmonies`
- `male tenor, clear diction, confident, slight rasp`
- `deep baritone, gritty, spoken-to-sung delivery, reverbed tail`

## High-Value Vocal Descriptors

### Role and arrangement

- female vocal
- male vocal
- duet
- choir
- harmonies
- spoken word
- whisper

### Tone

- airy
- breathy
- crisp
- deep
- gritty
- smooth
- vulnerable

### Range

- low-pitched
- mid-range
- high-pitched
- falsetto
- baritone
- tenor

### Effects

- auto-tuned
- distorted
- reverbed
- doubled
- close-mic

### Style or regional color

- British rock vocal
- Southern gospel
- ornamental singing
- torch-style vocal
- lounge singer

## Practical Rules

- Lead with the main vocal identity early in the prompt.
- Pick one primary vocal trait and one secondary trait.
- Avoid piling up competing instructions.
- Use regional or stylistic cues only when they are musically important.
- Match the vocal language to the genre. A whispery minimalist vocal fits dark alt-pop better than stadium rock.

## Duets and Multiple Voices

Suno can be inconsistent with true duets, so the safest methods are:

- call-and-response lines
- alternating sections for each singer
- backing vocals in parentheses
- a light harmony cue such as `[Harmony: Yes]`
- simple harmony requests instead of complex theatrical staging

Examples:

```text
[Verse]
I call your name
(you call me back)
```

```text
[Chorus]
Hold the line
(hold the line)
```

If two singers must feel distinct, give each one a different section or delivery style rather than stacking many speaker instructions on the same line.

## Ad-Libs and Emphasis

- Put ad-libs and background responses in parentheses: `(oh yeah)` `(hey!)`
- Use `ALL CAPS` sparingly for shouted phrases.
- Use punctuation to create breaths and staggered delivery.
- For soft or secretive delivery, try `[Whisper]` or a close-mic descriptor.

## Specific Vocal Style Patterns

- `airy female vocal, intimate, close harmonies`
- `gritty male vocal, raw, garage-rock edge`
- `deep masculine vocal, cinematic, slow phrasing`
- `light feminine vocal, bright pop delivery, clean diction`
- `smooth r&b vocal, layered harmonies, late-night tone`
- `southern gospel lead, choir support, rising intensity`

## Phonetic Prompting

If the request begins with `{P}`:

- phoneticize only the sung or spoken lyric lines
- keep metatags normally spelled
- keep note sections normally spelled
- keep speaker labels normally spelled

This helps preserve readability and control while still shaping rhyme and cadence.

## Source Basis

- [Voice tags](https://howtopromptsuno.com/making-music/voice-tags)
- [Suno voice tags example](https://howtopromptsuno.com/suno-voice-tags)
- [Specific vocal styles](https://howtopromptsuno.com/making-music/specific-vocal-styles)
- [README.md](../README.md): canonical repository instructions
