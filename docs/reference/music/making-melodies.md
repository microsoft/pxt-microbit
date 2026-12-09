# Making melodies

Composing some sound, or maybe some music, is done by putting tones to together, one after another. A _melody_ is a sequence of these tones each played, for some short amount of time, one after the other until all notes have played.

## Musical notes

A _note_ is a tone that is recognized as part of music. A note has a name like '**C**'. A note is played for an amount of time called its _duration_. 

On your @boardname@, a note is played on the speaker by sending a signal to it with a certain _frequency_ called [Hertz](http://wikipedia.org/wiki/Hertz). Frequency is how fast something vibrates during one second. If you ring a bell that was made to play an '**A**' note, the bell will vibrate at 440 Hertz (440 times per second). So, notes are just certain frequencies that have special names.

### ~ tip

#### Common musical notes

Here's a table of common musical notes in the audible range and their frequencies:

| Note | Octave | Frequency (hz)| Note | Octave | Frequency (Hz)| Note | Octave | Frequency (Hz) |
| - | - | - |  - | - | - |  - | - | - |
| C | 3 | 130.81 | **C** | 4 | **261.63** | C | 5 | 523.25 |
| C# / Db | 3 | 138.59 | C# / Db | 4 | 277.18 | D | 5 | 587.33 |
| D | 3 | 146.83 | D | 4 | 293.66 |  D | 5 | 587.33 |
| D# / Eb | 3 | 155.56 | D# / Eb | 4 | 311.13 | D# / Eb | 5 | 622.25 |
| E | 3 | 164.81 | E | 4 | 329.63 | E | 5 | 659.26 |
| F | 3 | 174.61 | F | 4 | 349.23 | F | 5 | 698.46 
| F# / Gb | 3 | 185.00 | F# / Gb | 4 | 369.99 | F# / Gb | 5 | 739.99 |
| G | 3 | 196.00 | G | 4 | 392.00 | G | 5 | 783.99 |
| G# / Ab | 3 | 207.65 | G# / Ab | 4 | 415.30 | G# / Ab | 5 | 830.61 |
| A | 3 | 220.00 | **A** | 4 | **440.00** | A | 5 | 880.00 |
| A# / Bb | 3 | 233.08 | A# / Bb | 4 | 466.16 | A# / Bb | 5 | 932.33 |
| B | 3 | 246.94 | B | 4 | 493.88 | B | 5 | 987.77 |

### ~

### ~ hint

#### Listen to music with headphones

Watch this video to see how speakers and headphones make sound when connected to your @boardname@.

https://www.youtube.com/watch?v=cxfPNc4Wefo

### ~

In history, music came from tones that seemed nice to hear. The tones were played on wood, strings, metal, and skins. These tones were given names and they became what we know today as musical notes. Notes were named so we could write them down and remember how to play them again later.

## How are notes named?

Basic notes have names that use one of the first nine letters of the alphabet. They are:

**A**, **B**, **C**, **D**, **E**, **F**, **G**

The note progression repeats and each progression is called an _octave_. The octaves start with note **C** instead of  **A** though:

**C**, **D**, **E**, **F**, **G** **A**, **B**

For each octave, the note may have its octave number written with it:

**C4**, **D4**, **E4**, **F4**, **G4** **A4**, **B4**

Two very common notes are:

* **C4**: known as _middle C_ because it's the middle key on the piano keyboard
* **A4**: known as _A440_ and is a common tuning reference frequency

There are other notes named like the basic notes but have extra parts to the name called _sharp_ and _flat_. These other notes are just a bit different from the basic notes and have frequencies a little higher or lower than the basic note. This makes music a little more complicated but much more interesting!

Some of these other notes look like:

**C#**, **Eb**

When a small amount music or even a song is written down it is called [sheet music](https://wikipedia.org/wiki/Sheet_music).

### ~ hint

#### Note names in different languages

Many languages other than English use different names for some or all of the musical notes. MakeCode uses English for names in code.

### ~

## Sounds and music in code

Of course, we can't use written music in our code. We can make music another way. The way to do it is to put names of notes in [strings](/types/string). We make our notes using letters, symbols, and numbers. The notes of a melody are put together in an array like:

```block
let melody = ['E3:3', 'R:1', 'D#:3', 'R:1', 'D:4', 'R:1', 'C#:8']
```

In JavaScript code, it looks like this:

```typescript
let melody = ['E3:3', 'R:1', 'D#:3', 'R:1', 'D:4', 'R:1', 'C#:8']
```

What you see here is not some alien language but a bunch of notes with their duration. The form of a single note is **note : duration** or ``'C:2'``. This means play the '**C**' note for **2** beats of time. The notes are placed one after the other, in an array, with a comma between them, like ``'B:2', 'C#:6'``. If you want a note to play for **4** beats, you don't need to use any duration number (a note with 4 beats is called a _whole_ note). Just say something like ``'E'`` with no colon (leave out the ``':'``) and no duration number.

You might notice that the sound string has an ``'R:1'`` in it. The '**R**` means _rest_ and to rest for one beat. A rest is a pause, or a time of silence, in the sound.


### ~ hint

#### Duration

The amount of time a note is played (duration) is measured as _beats_. The standard number _beats per minute_ (bpm) in music is 120 bpm which is one-half of a second of time. A _whole_ note lasts for 4 beats and a _quarter_ note takes just one beat.

### ~

## Example

Compose the first few notes of Beethoven's 5th symphony.

```blocks
let beet5 = ['G:1', 'G:1', 'G:1', 'Eb', 'F:1', 'F:1', 'F:1', 'D']
```

## See also

[begin melody](/reference/music/begin-melody)

[Tempo](https://wikipedia.org/wiki/Tempo)
