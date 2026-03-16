# Artist Translation

If a user asks for a song like a specific artist or band, do not place that name in the final Suno prompt. Translate the request into neutral musical descriptors instead.

## Translation Method

1. Identify the artist's core genre or genre blend.
2. Extract the most useful vocal, arrangement, and production cues.
3. Rewrite those cues as a compact style string without the artist name.

## Safe Conversion Pattern

```text
artist request -> genre + vocal traits + instruments + mood + production cues
```

Example:

```text
"Make it sound like Artist X"
```

becomes:

```text
dark alt-pop, close-mic breathy female vocal, sparse percussion, deep sub bass, intimate noir mood
```

## How To Use This List

- Keep the artist name as an internal translation step only.
- Copy the safe translation into the final prompt, not the artist name.
- If the user names two artists, merge the two safe translations and keep only the strongest overlapping cues.
- If the result gets too long, keep the genre, voice, one or two instrument cues, and one mood cue.

## Full Source-Derived Reference

This section expands the artist source into a full working list of safe prompt translations. Repeated artists from the source page have been deduplicated here.

| Artist reference | Safe prompt translation |
| --- | --- |
| Bruno Mars | funk-pop, confident male lead, bouncy bassline, bright brass accents, polished party energy |
| Fleetwood Mac | classic rock, warm mixed harmonies, melodic guitars, smooth live-band feel |
| Ed Sheeran | acoustic pop-folk, intimate male lead, fingerpicked guitar, conversational melody |
| Tim McGraw | country americana, grounded male lead, steel guitar touches, heartland storytelling |
| Elton John | piano-driven pop rock, theatrical male lead, classic songwriting lift, bright band arrangement |
| Dolly Parton | story-driven country, clear female lead, acoustic twang, bright classic arrangement |
| Red Hot Chili Peppers | funk-rock, elastic bass groove, punchy live drums, swaggering band energy |
| Coldplay | atmospheric alt-rock, wide piano and synth textures, emotional lift, clean male lead |
| Taylor Swift | modern pop with folk-country edges, emotionally direct female lead, crisp drums, hook-forward writing |
| Elvis Presley | 1950s rock and roll, charismatic male lead, snappy groove, vintage swagger |
| Adele | soul-pop ballad, powerful female lead, piano focus, soaring emotional crescendos |
| Ariana Grande | glossy dance-pop, agile high female lead, airy vocal stacks, sparkling modern production |
| Billie Eilish | minimal dark alt-pop, whispery close-mic female lead, sparse beat, eerie intimacy |
| The Weeknd | nocturnal synth-pop RnB, male falsetto layers, analog bass, cinematic tension |
| Beyonce | anthemic RnB-pop, commanding female lead, layered harmonies, dance-ready rhythm section |
| Kendrick Lamar | conscious hip hop, storytelling rap vocal, tense keys, sharp rhythmic detail |
| Lady Gaga | theatrical dance-pop, dramatic female lead, glossy synths, big chorus payoff |
| Jay-Z | authoritative hip hop, confident male rap lead, hard drums, luxurious swagger |
| Rihanna | sleek RnB-pop, cool female lead, bright hooks, club-friendly groove |
| Kanye West | progressive hip hop, eclectic sampling, bold drum programming, restless creative shifts |
| Justin Bieber | smooth pop with chillwave edges, soft male lead, glossy synths, relaxed groove |
| Katy Perry | candy-colored pop, big female hook, sparkling synths, festive chorus energy |
| Snoop Dogg | laid-back west-coast rap, relaxed male flow, funky groove, low-end pocket |
| Metallica | heavy metal, driving riffs, forceful drums, arena-scale power |
| AC/DC | hard rock, stomping riffs, straight-ahead drums, rowdy bar-band charge |
| Madonna | high-energy dance-pop, confident female lead, club pulse, glossy hooks |
| David Bowie | art-rock glam pop, theatrical male lead, eclectic arrangement, vintage adventurousness |
| Bob Dylan | folk storytelling, nasal male lead, acoustic strum, lyric-first delivery |
| Post Malone | melodic rap-pop, hazy male lead, ambient pads, hook-heavy melancholy |
| Maroon 5 | pop-rock, clean male lead, tight rhythm guitar, danceable radio polish |
| Shakira | latin pop, rhythmic percussion, animated female lead, festival-ready energy |
| Dua Lipa | disco-pop, sleek female lead, groovy bassline, crisp dancefloor sheen |
| Michael Jackson | 80s pop-funk, agile male lead, tight groove, dance-forward energy |
| Prince | funk-rock pop, elastic guitar and synths, magnetic male lead, glam edge |
| Miley Cyrus | pop-rock, bold female lead, crunchy guitars, rebellious party energy |
| Cardi B | hard-hitting rap, dominant female flow, huge drums, club-first bravado |
| Imagine Dragons | anthemic alt-rock, booming drums, chant-ready hooks, dramatic lift |
| Camila Cabello | latin-tinged pop, bright female lead, rhythmic bounce, playful heat |
| Harry Styles | groovy pop-rock, smooth male lead, live-band warmth, stylish hooks |
| Sam Smith | soul-pop ballad, expressive male lead, piano-led drama, lounge warmth |
| Lizzo | empowering funk-pop, bold female lead, thick bass groove, celebratory energy |
| Daft Punk | electro-disco, filtered synths, vocoder touches, futuristic dance momentum |
| Gorillaz | alternative pop-rock with electronic edges, detached vocal attitude, offbeat textures |
| The Beatles | 60s guitar pop-rock, melodic harmonies, classic songcraft, bright retro tone |
| Queen | theatrical rock, stacked operatic vocals, grand piano and guitars, arena-sized choruses |
| Led Zeppelin | epic blues rock, towering riffs, thunderous drums, mythic scale |
| Pink Floyd | progressive psychedelic rock, spacious guitars and synths, slow atmospheric build |
| The Rolling Stones | classic blues-rock, loose swagger, riff-led groove, gritty live feel |
| Bob Marley | roots reggae, offbeat guitar, warm bass, peaceful soulful vocal |
| Frank Sinatra | big-band lounge, smooth male croon, brass and upright bass, tuxedo-era elegance |
| Aretha Franklin | soul-gospel, powerhouse female lead, organ and horns, uplifting conviction |
| Whitney Houston | RnB-pop ballad, soaring female lead, dramatic build, polished emotional climax |
| Stevie Wonder | joyful soul-funk, warm keys, buoyant groove, radiant male lead |
| The Chainsmokers | festival EDM-pop, vocal hooks, bright synth drops, party-night pulse |
| Nicki Minaj | bold rap-pop, sharp female flow, playful switch-ups, club-ready impact |
| Green Day | punchy punk rock, youthful male lead, fast guitars, bratty urgency |
| Nirvana | raw grunge, dirty guitars, loud-soft dynamics, ragged male lead |
| Amy Winehouse | retro soul-jazz, smoky female lead, lounge horns, torch-song melancholy |
| Linkin Park | alt rock with nu-metal punch, emotional male lead, heavy guitars, dramatic transitions |
| Aerosmith | classic hard rock, bluesy riffs, swaggering male lead, big chorus energy |
| Bon Jovi | stadium rock, anthemic guitars, fist-pump chorus, glossy 80s lift |
| Billy Joel | piano pop-rock, storytelling male lead, classic band arrangement, heart-on-sleeve melody |
| Phil Collins | emotional pop-rock, big tom-driven drums, soundtrack-sized lift, earnest male lead |
| Genesis | artful progressive rock, detailed arrangements, melodic drama, classic British polish |
| The Eagles | country-rock, smooth harmonies, clean guitars, open-road warmth |
| The Doors | psychedelic rock, moody organ, mysterious male lead, nocturnal tension |
| Janis Joplin | blues-rock, raw female lead, rough-edged band feel, unfiltered emotion |
| Jimi Hendrix | psychedelic blues-rock, electric-guitar fireworks, freeform swagger, vintage fire |
| The Who | hard rock, theatrical build-ups, aggressive rhythm section, explosive choruses |
| Black Sabbath | doom-heavy metal, ominous riffs, slow crushing groove, dark weight |
| Iron Maiden | epic heavy metal, galloping rhythms, harmonized guitars, high-drama lift |
| Judas Priest | power metal, twin guitars, sharp attack, leather-clad intensity |
| Motorhead | speed-driven heavy rock, dirty bass, relentless drums, snarling aggression |
| Slayer | thrash metal, rapid-fire riffing, extreme drums, violent dark momentum |
| Ozzy Osbourne | dark theatrical metal, eerie hooks, heavy riffs, ominous lead presence |
| Skrillex | intense dubstep, chopped vocal effects, abrasive synth drops, kinetic chaos |
| Calvin Harris | mainstage EDM-pop, sunny synths, steady club beat, festival lift |
| Avicii | melodic EDM, euphoric chord lifts, folk-pop touches, emotional festival energy |
| Arctic Monkeys | garagey indie rock, cool male lead, tight riffing, smoky swagger |
| Tame Impala | dreamy psychedelic rock-pop, washed synths, silky grooves, hazy vocals |
| The Strokes | stripped indie rock, cool detached male lead, wiry guitars, downtown edge |
| Vampire Weekend | bright indie pop-rock, nimble guitars, worldly rhythmic touches, upbeat charm |
| Kings of Leon | emotional rock, gritty male lead, ringing guitars, open-air chorus lift |
| The Killers | anthemic rock with synth-pop sheen, earnest male lead, big nighttime choruses |
| System of a Down | eccentric heavy metal, abrupt shifts, political bite, manic energy |
| Radiohead | experimental alt-rock, anxious falsetto, moody electronics, atmospheric tension |
| Foo Fighters | energetic alternative rock, muscular guitars, punchy drums, direct choruses |
| Muse | theatrical progressive rock, dramatic falsetto, synth-rock tension, apocalyptic scale |
| Tool | dark progressive metal, hypnotic grooves, complex structure, cerebral intensity |
| Rage Against the Machine | rap metal, confrontational male lead, grinding riffs, political aggression |
| Pearl Jam | grunge rock, emotional male lead, organic live-band weight, earnest intensity |
| Soundgarden | heavy 90s grunge, dark riffs, dense drums, ominous vocal power |
| Alice in Chains | melodic dark grunge, haunting harmonies, sludgy guitars, bleak tension |
| Sigur Ros | ethereal post-rock, bowed textures, slow cinematic swells, glacial beauty |
| Bjork | experimental art-pop, unusual electronic textures, expressive female lead, avant-garde drama |
| Enya | new-age ambient pop, layered female vocal haze, soft pads, serene stillness |
| Deadmau5 | progressive house, patient builds, clean synth architecture, late-night drive |
| Marshmello | bright feel-good EDM, playful synth hooks, clean drops, upbeat cheer |
| Zedd | energetic EDM-pop, punchy synth leads, polished drops, radio-ready lift |
| The XX | minimal indie pop, intimate duet space, sparse guitar and bass, nocturnal restraint |
| Lana Del Rey | cinematic sad-pop, smoky female lead, slow strings and drums, doomed glamour |
| Kacey Musgraves | mellifluous country-pop, clear female lead, gentle twang, reflective warmth |
| St. Vincent | art-rock, angular guitars, clever textures, poised female lead, stylish eccentricity |
| Childish Gambino | thoughtful hip hop-funk, shape-shifting male lead, elastic grooves, artful tension |
| SZA | emotional neo-soul RnB, fluid female lead, airy layers, intimate late-night mood |
| Frank Ocean | introspective RnB, restrained male lead, sparse modern production, emotional nuance |
| Tyler, The Creator | eclectic hip hop, unusual chord colors, assertive male lead, left-field production |
| Solange | artful soul RnB, soft female lead, warm minimal groove, elegant mood |
| Brockhampton | alternative hip hop collective energy, switching voices, edgy drums, youthful experimentation |
| Janelle Monae | sci-fi funk RnB, confident female lead, retro-future grooves, sharp concept energy |
| Mac DeMarco | slacker indie pop-rock, lazy-warm male lead, woozy guitars, easygoing chill |
| Rufus Du Sol | atmospheric melodic house, emotional topline, deep synth pulse, widescreen build |
| Bon Iver | ethereal indie folk, fragile male lead, layered falsetto, intimate wintery mood |
| Florence + The Machine | dramatic indie rock, powerful female lead, big toms, stormy lift |
| Jack White | raw blues rock, urgent male lead, dirty guitar riffs, stripped intensity |
| Gary Clark Jr. | gritty blues-rock, soulful male lead, searing guitar tone, smoky swagger |
| Leon Bridges | retro soul RnB, smooth male lead, warm rhythm section, timeless charm |
| Brittany Howard | powerful rock-soul, commanding female lead, gritty groove, explosive expression |
| Alabama Shakes | soulful blues-rock, heavy groove, raw female-led emotion, rootsy grit |
| Glass Animals | eclectic psychedelic pop, rubbery grooves, unusual textures, sly cool |
| Portugal. The Man | catchy psychedelic alt-rock, bright falsetto, colorful arrangement, festival-ready hooks |
| FKA Twigs | avant RnB, delicate female lead, electronic art textures, intimate strangeness |
| The National | melancholy indie rock, deep male lead, patient build, introspective writing |
| MGMT | playful psychedelic pop, synth sparkle, surreal hooks, art-school weirdness |
| Empire of the Sun | theatrical electro-pop, glossy synths, wide-screen fantasy, bright lift |
| Grimes | experimental electronic art-pop, airy female lead, glittery synth chaos, futuristic sweetness |
| James Blake | minimal electronic soul, fragile male lead, sub-heavy piano space, haunted intimacy |
| The War on Drugs | heartland indie rock, motorik groove, expansive guitars, highway-night emotion |
| Sufjan Stevens | intimate indie folk with baroque pop detail, soft male lead, delicate orchestration |
| Bonobo | downtempo electronic, organic percussion, warm ambience, patient instrumental drift |
| Caribou | psychedelic electronic dance, looping groove, colorful textures, uplifting pulse |
| Four Tet | textural electronic, clipped percussion, ambient warmth, subtle rhythmic hypnosis |
| Jamie xx | minimal house-pop, lean beats, emotional samples, cool club understatement |
| Nicolas Jaar | experimental electronic, moody atmospheres, sparse groove, artful darkness |
| Flying Lotus | fusion-heavy experimental electronic hip hop, warped textures, cosmic rhythmic complexity |
| Thundercat | playful funk-jazz fusion, virtuosic bass, airy male lead, offbeat color |
| Kamasi Washington | epic spiritual jazz, large-horizon horns, cinematic swing, transcendent build |
| Massive Attack | dark trip hop, brooding beats, dub bass weight, shadowy atmosphere |
| Portishead | cinematic trip hop, haunted female-leaning mood, dusty beats, noir tension |
| Aphex Twin | IDM, strange synthetic textures, restless rhythm design, experimental edge |
| Boards of Canada | nostalgic downtempo IDM, analog haze, faded melodies, wistful memory tone |
| Burial | ghostly garage-dubstep ambience, muffled beats, rain-soaked urban melancholy |
| J Dilla | soulful off-grid hip hop, warm samples, swung drums, deep groove intelligence |
| MF DOOM | abstract lyrical hip hop, dusty loops, masked menace, witty internal-rhyme feel |
| Blink-182 | emo pop-punk, youthful male lead, fast guitars, bratty hooks |
| Phoebe Bridgers | bedroom indie folk with grunge haze, intimate female lead, tape-warm melancholy |
| Drake | moody hip hop RnB hybrid, half-time bounce, melodic male lead, late-night introspection |

## Extra Rules

- Never say `in the style of` in the final prompt.
- Keep only the musical traits, not the celebrity identity.
- If the user mixes two artists, translate both and merge the descriptors.
- If the artist is obscure, anchor the prompt with a broader parent genre first.

## Source Basis

- [Artist prompt list](https://howtopromptsuno.com/style-lyrics/prompt-list-famous-artists)
- [Genres for Suno music](https://howtopromptsuno.com/genres)
- [Custom style prompts](https://howtopromptsuno.com/making-music/custom-prompting)
- [README.md](../README.md): canonical repository instructions
