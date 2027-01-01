# Reading a piano passage by the shape of the run

In bars 16–17 of Bach’s Prelude in C, BWV 846, the pianist can read
**3**461 → **2**461. Keep the upper pattern F A C F and drop the bass
from E to D. The names Fmaj7/E and Dm7 describe the harmony. The aligned
digits show how little the hands have to change.

## Write the figure once

**Climb five notes. Replay the upper three. Do that twice per bar.**
Hold the low pair as the upper notes move. This instruction covers the
first 32 bars. The five keys change from bar to bar.

Keep 1 = C throughout. The opening progression reads **135 → 2461 → 5724 → 135**.
The bass goes **1 → 1 → 7 → 1**. A group lists the degrees in the harmony.
The keys give the order, register and doublings needed to play it.

| Bars | What to notice | What to play |
| --- | --- | --- |
| 8–9 | **7**135 → **6**135 | Repeat C E G C above the bass. Drop B to A. |
| 16–17 | **3**461 → **2**461 | Repeat F A C F above the bass. Drop E to D. |
| 23 | The harmony alone loses a passing note. | Keep the C in the upper B–C–D. |
| 24–31 | Eight bars over low G | Let the upper C fall to B in 26–27 and again in 30–31. |
| 33–34 | The short figure breaks. | Hold low C. Climb to F, descend to D, then leap up for the second run. |

## How close are 461 and 246?

IV and ii share F and A in C major. Writing **461** and **246** exposes
the common 4 and 6. Align them as **461 → 462** and C can rise to D
while F and A stay. Putting D below F and A changes the bass and the sound.

Bar 2 contains both groups. From the bottom up, C D A D F gives **246**
and **461** within **2461**. D minor over C is one reading. The very same
**2461** in bar 17 has D in the bass. A player needs both pieces of information.

In **361 → 461**, E rises to F. Both examples replace one digit, but one
move spans a semitone and the other a whole tone. Counting changed digits
answers a different question from measuring [musical distance](2009-three-conceptions-of-musical-distance.txt).

The register makes the distinction audible. Try these three changes in C.
Each pair shares two keys. The last two use the same chord members.

| Written groups | First voicing | Next voicing | One possible motion |
| --- | --- | --- | --- |
| 361 → 461 | E4 A4 C5 | F4 A4 C5 | E4 up one semitone to F4 |
| 461 → 462 | F4 A4 C5 | F4 A4 D5 | C5 up two semitones to D5 |
| 461 → 246 | F4 A4 C5 | D4 F4 A4 | With F4 and A4 fixed, C5 falls ten semitones to D4 |

In the last row the top voice crosses the other two. If the three
players keep their order instead, each moves down a third, by 3, 4
and 3 semitones respectively. **Both solutions total ten semitones.**
One keeps two keys still and asks for a leap of ten. The other moves
all three voices and the largest move is four. A display sorted by
pitch alone cannot say which motion the pianist wants.

## Which order matters?

Rotate both rows of **361 → 461** and the result is **613 → 614**.
The moving part changes columns. Each player can still read straight down.
Rotate the first row alone and the result is **613 → 461**. The chords
retain their members, but following a column now gives a different part.

This is a concrete instance of the distinction between `uniform` and
`individual` permutation in [OPTIC](OPTIC.idric) and the
[voice-leading spaces note](2008-generalized-voice-leading-spaces.txt).
An independent rearrangement can preserve each chord while losing the
correspondence between voices. Keep the chosen alignment alongside the
[written notes](written-note-contract.md), bass and sounding registers.
Chord membership alone cannot recover them.

## Try it at the keyboard

Use [Leipzig’s piano reader](https://github.com/isomorphisms/leipzig/blob/5dbcd4892c3ae48a018e2ac1e2e6c59d3aad5f1f/reader/README.md)
for the experiment in [issue 4](https://github.com/walnut-burgundy/tymoczko/issues/4).
At the piano, play bars 16–17 as two blocks, then restore the roll.
Compare the low notes in bars 2 and 17. The [notation comparison](notation-comparison.md)
explains the choice of colors and what a digit asks the player to do.

The pitches follow J. S. Bach, *The Well-Tempered Clavier*, Book I, Prelude 1,
[Franz Kroll’s 1866 edition, Bach-Gesellschaft XIV, pp. 3–4](https://s9.imslp.org/files/imglnks/usimg/9/96/IMSLP02206-BWV0846.pdf#page=3).
The chord readings and alignments are editorial.

[Finding a progression and the shape of a run](from-midi-to-harmony.md)
compares this reading with automatic inference from Leipzig’s MIDI files.
