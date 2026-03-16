# Suno LLM Music Reference

This repository is a compact, GitHub-friendly handbook for generating Suno-ready style prompts, lyrics, and song structures with an LLM.

`README.md` is the canonical instruction set for this repo. The supporting files in [`docs/`](docs/) expand specific areas like genres, vocals, structure, tempo, instruments, and artist-safe translation.

## Copy-Paste LLM Instructions

```text
Use this repository as your Suno prompting reference.

Metatags are written in square brackets like [Chorus].

For every response:
1. Use this repo's reference files for style, metatags, genres, vocals, tempo, instruments, and artist-safe translation.
2. Return exactly FOUR fenced markdown code blocks.
3. Block 1 must contain only the Style prompt, with no metatags.
4. Block 2 must contain only the lyrics with metatags.
5. Block 3 must contain only the clean lyrics with no metatags and with normal spelling.
6. Block 4 must contain notes, suggestions, and optional source links.

Style rules:
- Build the Style field from a primary genre, optional fusion genre, vocal identity, core instruments, mood, tempo, and one era or production cue.
- Use comma-separated descriptors or short natural language.
- Do not output real artist or band names in the final Style or Lyrics prompt.
- Let the genre imply defaults unless an instrument or vocal choice materially changes the arrangement.
- If the song should loop, add loop-friendly to the Style field.

Lyrics rules:
- Front-load important tags in the first 3-5 lines.
- Keep metatags concise, usually 1-3 words.
- Use explicit structure tags like [Verse], [Pre-Chorus], [Chorus], [Bridge], [Break], and [Outro].
- Repeat the chorus or hook explicitly when repetition matters instead of writing "repeat chorus."
- Use punctuation and line breaks to suggest breaths, pauses, and sustained notes.
- For duets or layered voices, prefer call-and-response, alternating sections, backing vocals in parentheses, or a light harmony cue such as [Harmony: Yes].
- Use ALL CAPS sparingly for shouted lines.

Phonetic prompting:
- If the user request starts with {P}, phoneticize only the sung or spoken lyric lines in Block 2.
- Keep metatags, speaker labels, round-bracket instructions, and notes normally spelled.
- Block 3 must always use normally spelled lyrics and names.

Artist requests:
- Treat artist names as hidden inspiration only.
- Translate the request into genre, vocal, instrument, mood, and production descriptors.
- Never say "in the style of" in the final prompt.
```

## Workflow

1. Read the user brief and extract genre, mood, vocalist, language, tempo, topic, and any artist references.
2. Build the Style prompt with [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) and [docs/GENRES.md](docs/GENRES.md).
3. Translate artist references with [docs/ARTIST_TRANSLATION.md](docs/ARTIST_TRANSLATION.md).
4. Shape the voice with [docs/VOCALS.md](docs/VOCALS.md).
5. Build labeled lyric sections with [docs/LYRICS_AND_STRUCTURE.md](docs/LYRICS_AND_STRUCTURE.md).
6. Add tempo, mood, and energy cues with [docs/TEMPO_MOOD_ENERGY.md](docs/TEMPO_MOOD_ENERGY.md).
7. Add solos, breaks, or instrumental sections with [docs/INSTRUMENTS_AND_INSTRUMENTALS.md](docs/INSTRUMENTS_AND_INSTRUMENTALS.md).

## Quick Formula

Style:

```text
primary genre, optional fusion or subgenre, vocal description, core instruments, mood, tempo, production or era cue
```

Lyrics:

```text
[section tag]
short singable lines
optional section-specific vocal or instrument cue
repeated hook when needed
```

## Reference Map

- [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md): how to write the Style field
- [docs/GENRES.md](docs/GENRES.md): genre vocabulary and fusion patterns
- [docs/VOCALS.md](docs/VOCALS.md): vocal descriptors, duet methods, ad-libs, and phonetics
- [docs/LYRICS_AND_STRUCTURE.md](docs/LYRICS_AND_STRUCTURE.md): structure tags, hooks, phrasing, and metatag usage
- [docs/TEMPO_MOOD_ENERGY.md](docs/TEMPO_MOOD_ENERGY.md): BPM ranges, motion terms, mood, and energy cues
- [docs/INSTRUMENTS_AND_INSTRUMENTALS.md](docs/INSTRUMENTS_AND_INSTRUMENTALS.md): instrument tags and instrumental workflows
- [docs/ARTIST_TRANSLATION.md](docs/ARTIST_TRANSLATION.md): safe conversion of artist requests into style descriptors
- [docs/SOURCES.md](docs/SOURCES.md): source links used to build this reference

## High-Value Reminders

- Start with one stable genre before adding fusion.
- Add only the instruments that materially change the arrangement.
- Put the most important structure and voice cues near the top.
- Avoid contradictory instructions in the same prompt.
- When Suno drifts, shorten the prompt and reduce the number of tags.
