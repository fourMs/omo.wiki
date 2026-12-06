Every OMO instrument is a small, inspectable experiment in how action becomes sound. The collection follows the textbook [Sensing Sound and Music](https://fourms.github.io/sensingsoundandmusic/) (MUS2640, UiO), so the apps can be used both to play together and to *feel* the concepts from the book. The [App catalog](App-Catalog) lists what each instrument teaches.

## Four levels of description

The book's organising framework holds that any claim about sound belongs to one of four levels: the physical signal (pressure waves in air), the digital representation (numbers, filters, synthesis), perception (what the ear makes of it), and interpretation (what it means to a listener). Every OMO app spans all four, and a useful question while playing any of them is: *which level am I hearing right now?*

Take [Shepard Glide](https://fourms.github.io/omo/apps/shepard-glide/). At the digital level it is a handful of sine partials wrapping in log-frequency space, at the physical level nothing rises forever, and at the perceptual level the pitch climbs without end. The illusion *is* the gap between levels. In [Just Equal](https://fourms.github.io/omo/apps/just-equal/), the digital difference between just and equal temperament is a few cents in oscillator tuning, while the perceptual difference is beating and roughness that can be heard directly.

## Movement, motion, action

The book distinguishes movement (the subjective, experiential side, what a gesture feels and looks like) from motion (the measurable, physical quantity a sensor records). We *experience movement*, but we *analyse motion*. A phone's accelerometer knows nothing about the performer's intentions; it reports metres per second squared. Every OMO instrument is a translation from one to the other.

Performer actions come in four kinds, on a continuum of connection to the sound:

- Sound-producing: actions that directly generate sound: *selection* (choosing a pitch on [Piano](https://fourms.github.io/omo/apps/piano/)), *excitation* (plucking [KS String](https://fourms.github.io/omo/apps/ks-string/), tapping [Drumkit](https://fourms.github.io/omo/apps/drumkit/)), *modification* (tilting to damp the string after the pluck).
- Sound-facilitating: support movements that do not sound themselves, such as the grip on the phone and the arm that carries the gesture.
- Sound-accompanying: moving *to* sound without producing it, as in swaying with the ensemble or air-playing.
- Communicative: cueing, conducting ([Conductor](https://fourms.github.io/omo/apps/conductor/) turns this into an app).

A group playing together shows all four at once. [Standstill](https://fourms.github.io/omo/apps/standstill/) breaks the scheme on purpose, since there the sound-producing "action" is the *suppression* of action.

## Coupling versus mapping

On an acoustic instrument, the link between action and sound is an action–sound coupling: lawful, mechanical, bundled with the physics. Hitting harder makes the sound louder, and nobody designed that link. On an electronic instrument the link is an action–sound mapping, a design decision that could always have been otherwise and can be reprogrammed at any time.

Two apps make this distinction playable:

- [Mapping Roulette](https://fourms.github.io/omo/apps/mapping-roulette/) re-deals the mapping during play. After practising a phrase, pressing *Scramble* gives the practised gesture a different meaning, which no acoustic instrument can do to a performer.
- [Motion Filter](https://fourms.github.io/omo/apps/motion-filter/) holds the synth constant (one saw, one filter) and swaps among four sensor mappings. The same sound engine becomes four different *instruments*.

A closer look: does a better instrument need a simpler mapping?
*Claim:* one-to-one mappings (one control per parameter, like a mixing desk) are not necessarily best for musical instruments. *Evidence:* Hunt & Wanderley had participants control pitch, loudness, and timbre through interfaces that were either one-to-one or cross-coupled, where a single movement affects several parameters at once, more like a violin bow. The cross-coupled mappings were harder, yet more engaging, and with practice they supported better performance on the demanding tasks. *Method:* small lab study, short sessions, simple sounds. *Limits:* around a dozen participants, engagement partly self-reported. *Try it:* [Pinch Bass](https://fourms.github.io/omo/apps/pinch-bass/) is cross-coupled by design, with finger spread driving level *and* resonance together, so opening the hand makes the sound "grow" as well as get louder. The *Cross-couple* button in Mapping Roulette deals a random bow.

## A synthesis map

The Electroacoustics chapter builds synthesis from blocks: oscillator → filter → envelope. The apps make each block and technique audible in isolation:

| Technique | Hear it in | Notes |
|-----------|-----------|-------|
| Subtractive (osc → filter) | [Motion Filter](https://fourms.github.io/omo/apps/motion-filter/), [Pinch Bass](https://fourms.github.io/omo/apps/pinch-bass/) | cutoff and resonance under gesture control |
| Additive (sum of sines) | [Additive Bells](https://fourms.github.io/omo/apps/additive-bells/), [Spectral Freeze](https://fourms.github.io/omo/apps/spectral-freeze/) | timbre = which partials are loud |
| FM | [FM Touch](https://fourms.github.io/omo/apps/fm-touch/), [Synth Tour → FM](https://fourms.github.io/omo/apps/synth-tour/?engine=fm) | sidebands from frequency wobble; try the routing matrix |
| AM / ring modulation | [Synth Tour → AM / Ring](https://fourms.github.io/omo/apps/synth-tour/) | sum and difference tones; AM keeps the carrier, ring removes it |
| Wavetable | [Synth Tour → Wavetable](https://fourms.github.io/omo/apps/synth-tour/?engine=wavetable) | morphing between stored single cycles |
| Sampling | [Sampler](https://fourms.github.io/omo/apps/sampler/), [Scrub Tape](https://fourms.github.io/omo/apps/scrub-tape/) | recording as instrument; scrubbing couples time and pitch |
| Granular | [Granular Tilt](https://fourms.github.io/omo/apps/granular-tilt/), [Spectral Freeze](https://fourms.github.io/omo/apps/spectral-freeze/) | tens-of-milliseconds grains; time shredded and reassembled |
| Physical modelling | [KS String](https://fourms.github.io/omo/apps/ks-string/), [Bowed Waveguide](https://fourms.github.io/omo/apps/bowed-waveguide/), [Pluck Bowl](https://fourms.github.io/omo/apps/pluck-bowl/) | a delay loop *behaves like* a string, a topic the book only touches, explored here in code |

[Synth Tour](https://fourms.github.io/omo/apps/synth-tour/) is built for comparison. X is always pitch, so any audible difference between engines comes from the synthesis technique itself.

## Playing together: entrainment

Entrainment is the synchronisation of one rhythmic system with another. Physically it is the behaviour of coupled oscillators: two systems that influence each other, however weakly, tend to fall into a stable phase relationship and stop drifting. In an ensemble, the oscillators are people.

[Firefly](https://fourms.github.io/omo/apps/firefly/) is the live demo. Each phone listens for onsets from its neighbours and nudges its own pulse, and the Tempo, Lock % and Offset readouts show a group clock emerging without any conductor. In [Conductor](https://fourms.github.io/omo/apps/conductor/), by contrast, the clock is imposed. Which feels more musical? Which is tighter? Expect a spread of ~50–100 ms either way, a number to connect to the perceptual thresholds in the Time and rhythm chapter.

## Machine listening and learning

The Machine listening chapter distinguishes rule-based systems (peak picking, thresholds: compact, interpretable, fast) from learning-based systems (trained on examples: more accurate, needing data, harder to interpret). OMO contains both:

- Rule-based: [Clap Architect](https://fourms.github.io/omo/apps/clap-architect/) and [Firefly](https://fourms.github.io/omo/apps/firefly/) detect onsets with thresholds, and [Mic Theremin](https://fourms.github.io/omo/apps/mic-theremin/) tracks pitch.
- Learning-based: [Train & Shake](https://fourms.github.io/omo/apps/train-shake/) classifies motion from recorded examples, [Hum Clap](https://fourms.github.io/omo/apps/hum-clap/) does the same for audio, and [Gesture Regression](https://fourms.github.io/omo/apps/gesture-regression/) maps tilt to timbre by nearest neighbour.

The book asks for a critical reading of model output. When Train & Shake labels a sway as a shake, *why*? The phone, the body and the training set can all confuse it.

## Exercises

1. Pick any instrument and describe it at all four levels of description: what is the signal, what is the code doing, what is perceived, and what does it mean in the ensemble?
2. Play a 30-second phrase on [Mapping Roulette](https://fourms.github.io/omo/apps/mapping-roulette/) in Natural mode, then Scramble and play the same phrase. Time how long it takes before the new mapping stops feeling wrong. Scramble again. Does re-learning get faster?
3. On [Motion Filter](https://fourms.github.io/omo/apps/motion-filter/), play each of the four mappings for one minute. Which is an *instrument* and which is a *demo*? Argue for the answer using the coupling/mapping distinction.
4. With three people on [Firefly](https://fourms.github.io/omo/apps/firefly/), start at different tempos and stay silent. How long until Lock % exceeds 80? Then try to *resist* entrainment. Is it possible?
5. In [Synth Tour](https://fourms.github.io/omo/apps/synth-tour/), find the pad position where FM and Ring mod sound most alike, and most different. What does that say about their spectra?

## Explore further

- [Micromotion & Sonification](Micromotion-and-Sonification): the standstill workshop and inverse mappings.
- [Workshop guide](Workshop-Guide): facilitator scripts.
- [Sensing Sound and Music](https://fourms.github.io/sensingsoundandmusic/): the textbook these pages lean on.
