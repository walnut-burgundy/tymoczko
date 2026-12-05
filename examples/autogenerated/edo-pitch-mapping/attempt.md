# Exact 24- and 31-EDO pitch mapping

Host pitch mapping `PASS`

## Purpose and types

Give the MIDI retuner its pure pitch mapping. An admitted `midi_note` contains
one of the 128 ordinary MIDI note numbers. A `written_pitch` carries the letter,
signed accidental count and signed scientific octave when a spelling is known.
The outputs `pitch_twenty_four` and `pitch_thirty_one` are distinct. Either can
expose its exact signed step distance from C4 to a later encoder.

`mechanical_24` accepts a MIDI note and selects every second 24-EDO step.
`mechanical_31_sharps` accepts a MIDI note and uses the fixed sharp spellings.
`harmonic_31` accepts written identity and places a sharp two 31-EDO steps above
its natural note, or a flat two below. No function infers a spelling or uses
floating-point frequencies. MIDI event parsing, polyphonic channel allocation,
and emission are the following stage.

## Laws and checks

One input octave adds exactly 24 or 31 output steps. C4 is step zero. Test
every admitted MIDI note against an independently listed 31-EDO spelling table.
Use both written C♯4 and D♭4 to demonstrate the sounding difference, including
the displacement downwards across C for accidentals and octaves. Reject MIDI
values above 127 at admission.

## Effects and runtime

The tuning operations are pure. The host fixture reads no files and exits with
a failure if a pitch differs from its expected step. It requires the Idriç
frontend and a host runner. It requires no MIDI device or synthesizer.

## Result

With Idriç `2bce7677f513d711875e978bd6f5ad28b9e54d58`, the host package build
checked both `OPTIC.idric` and `Tuning.idric`. Build the package with
`idris2 --build tymoczko.ipkg` from the repository directory. From the fixture
directory, include the package's `build/ttc` directory in `IDRIS2_PATH` and
compile with `idris2 --cg chez -o tuning-acceptance TuningAcceptance.idric`.
Run the generated `build/exec/tuning-acceptance` to observe its exit status.

The executable exited 0 after checking all 128 ordinary MIDI notes for both
mechanical policies, three rejected MIDI values, and 12 written pitches. Three
separate source mutations compiled and exited 1 with the expected diagnostic.
They used a 17-step fifth, collapsed D♭4 into C♯4, and admitted MIDI number 128.

The compiler rejected digits in `choice` names and mathematical minus `−`
in executable expressions. This version spells out the pitch type names and
uses the existing subtraction operator. A frontend test can verify that `−`
and that operator elaborate to the same signed arithmetic in `.idric` files.
The code and fixture use Idriç throughout.

This evidence covers pitch mapping with the host runner. Playback, MIDI-file
round trips and independent pitch bends for simultaneous notes remain to be
tested when event parsing and emission are implemented.
