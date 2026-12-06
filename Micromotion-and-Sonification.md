Two OMO instruments, [Standstill](https://fourms.github.io/omo/apps/standstill/) and [Micromotion](https://fourms.github.io/omo/apps/micromotion/), invert the usual logic of a musical instrument and form the basis of the standstill workshop. Sound appears when the performer stops moving, and what is then heard is the motion that cannot be suppressed.

## Still is never still

Micromotion is the tiny involuntary movement, at millimetre scale, that remains when a person tries to stand completely still: balance corrections, breathing, heartbeat. Music-related movement is hard to study directly, because people stop moving as soon as they notice they are being watched. The standstill paradigm inverts the task by asking people to stand *as still as they possibly can* and measuring what is left.

The Norwegian Championship of Standstill (run at UiO since 2012) does exactly this. Participants stand still for six minutes while motion capture records a head marker, and the competitive framing removes any suspicion that people move because they cannot be bothered to stay still. The results are consistent: nobody manages to be still. In one study of 91 participants, average head speed was around 6.5 mm/s, and slightly but reliably *higher* with music playing than in silence. Two findings stand out. One is the scale, millimetres per second, which is invisible in a video. The other is the direction, since music moves people even when they are instructed not to move.

The two apps put this finding in the performer's hands. With the phone held against the chest and the body still, the sound that blooms is steered by motion that can be neither seen nor stopped.

## Sonification: letting data sound

Sonification is the use of non-speech sound to convey information, the auditory sibling of visualisation. Interactive sonification closes the loop, since the data being sounded is the performer's *own*, live, so perception and action chase each other in real time (the book's action–perception loop, running through a loudspeaker).

The apps follow the sonification design of the Oslo Standstill Database front end, which rests on four principles:

| what the body does | what is heard | why |
|---|---|---|
| overall quantity of motion | the gate: stillness opens it, movement closes it | the *inverse* mapping, the workshop's premise |
| residual micromotion | brightness (a filter opening, 300–1200 Hz) | graded and perceptually smooth |
| slow sway direction | stereo position | direct crossmodal correspondence |
| sustained stillness | new voices join (a bloom) | rewards what the task asks for |

The design makes two deliberate refusals:

- Pitch is never used for motion amount. Pitch is the strongest perceptual dimension we have, and mapping millimetres per second onto it would make small differences sound enormous. That would misrepresent the central finding, that still bodies are *nearly alike*, so brightness carries the data.
- Steps are never audible. Every parameter moves by ramps, on a log scale, so equal *ratios* of motion give equal perceptual steps. A sonification that clicks and staircases sonifies its own sample rate and not the body.

Quantity of motion (QoM), a single summary number for how much movement occurs, is the main measure here, as in the research. The apps compute it from the accelerometer and show it inverted as the *Still %* readout.

## What a phone can and cannot measure

A motion-capture system measures position, while a phone measures acceleration and (with a gyroscope) rotation rate. A wander path cannot be recovered from acceleration alone, and a head- or chest-worn accelerometer also picks up *orientation*. When devices are compared on the same body, accelerometer-based QoM reads roughly 2.5× higher than an optical marker, with tilt alone inflating it about 2.3×. The apps therefore never claim millimetres per second and show a normalised stillness score.

A closer look: the markers that would not stand still. In the standstill research, reflective markers placed on *stands* appeared to "respond" to music, until the explanation turned out to be the measurement chain's own noise floor plus floor vibration from the loudspeakers. The human results survive because they sit well above that floor, while the marker "results" do not. Before trusting a small effect, measure something dead alongside something living. For the same reason both apps begin with a 2-second calibration, which learns the phone's noise floor while the performer holds still, so that sensor noise is not mistaken for the body. Recalibrate after changing grip, since phones differ a lot.

The [Micromotion](https://fourms.github.io/omo/apps/micromotion/) app adds the decomposition. Postural sway lives below ~1 Hz and tremor and heartbeat-range jitter around 2–8 Hz, while rotation comes from the gyroscope, estimated from tilt on phones without one. The readout shows which source is being heard. With three bands in three voices, a performer can *listen* their way around their own nervous system.

## The inverse gate is asymmetric

Movement silences the sound almost instantly (~0.1 s), but stillness returns it slowly (~1.5 s), and the bloom voices need sustained stillness (10–50 s) to join. The asymmetry is the pedagogy: a flick can *break* the sound, but the whole body must *earn* it back. It also mirrors how the measurement works, since one jerk proves movement while only time proves stillness.

## Workshop script: the standstill session (30–40 min)

Before the session, set phones on max volume with silent mode off, and open [standstill](https://fourms.github.io/omo/apps/standstill/) via QR. The app works on every phone with an accelerometer and needs no microphone or camera.

1. Frame it (3 min). "This instrument is played by not playing it." Explain the inverse mapping and the ~6.5 mm/s finding. Nobody will reach silence-proof stillness, and that is the point.
2. Calibrate (2 min). Everyone taps once, holds the phone against the chest, and stands still through the calibration ring. Discuss why the app needs to learn each phone first.
3. Solo standstill (5 min). Stand apart, eyes soft. The room fills as people settle, and the ensemble sound *is* the group's collective stillness. Anyone who moves drops out audibly, so listen for it.
4. Championship (10 min). Run the built-in 3-minute Championship, in one or two heats. Compare scores, and ask the winners what they did with their breathing, their knees and their gaze. The research suggests soft knees, a distant gaze and slow breath.
5. Micromotion listening (10 min). Switch to [micromotion](https://fourms.github.io/omo/apps/micromotion/). Explore the three lanes: slow deliberate breathing (watch sway), holding breath (does tremor change?), turning the head only (rotation). Phones without a gyroscope show "tilt estimate", which opens a discussion of what accelerometers cannot measure.
6. Discuss (5 min). Where was the music? Is standing still a *sound-producing action*? How did the inverse mapping change the participants' attention to their own bodies?

Variation for larger groups: half the room plays Standstill, half listens with eyes closed and points to where movement happens. Swap.

## Exercises

1. Hold a phone as still as possible on a table, then in the hand, then against the chest. Rank the three Still % readings and explain the differences (noise floor, arm tremor, breathing, heartbeat).
2. In Micromotion, make the *sway* lane rise without the *tremor* lane rising. Then the reverse. Which was harder, and why?
3. The apps refuse to map motion to pitch. Sketch what the Championship would sound like if they did, and argue whether a 4% difference in stillness should be *audible as* a 4% difference.
4. A friend claims their phone proves they moved 3 mm during a standstill. Using the accelerometer-vs-position argument above, explain what the phone actually measured.
5. Compare Standstill with Flat gate in [Motion Filter](https://fourms.github.io/omo/apps/motion-filter/?mode=flat): both reward not-moving, but one gates on *pose* and one on *motion*. Shake a phone lying flat to demonstrate the difference.

## Further reading

- *The body* chapter of [Sensing Sound and Music](https://fourms.github.io/sensingsoundandmusic/): micromotion, standstill paradigm, motion capture.
- The [Oslo Standstill Database](https://www.uio.no/ritmo/english/research/labs/fourms/) and its public front end: the sonification design (log-scaled QoM → brightness, ramps not steps) that these instruments reimplement live.
- [Learning with OMO](Learning-with-OMO): coupling vs mapping, and the rest of the collection.
